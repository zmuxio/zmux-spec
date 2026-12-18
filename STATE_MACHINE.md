# zmux State Machines

Status: normative summary. The rules are defined in SPEC.md, MULTIPATH.md,
RESUME.md and EXTENSIONS.md; this document collects them as state machines.
The referenced sections prevail.

---

## 1. Notation

States are written in capitals. "On X" is an input event (a frame, an API
action, a timer, a carrier event). "Do Y" is an action. Stream states use the
names of RFC 9000 Section 3 unchanged.

---

## 2. Streams

### 2.1 Base machines

The sending-part and receiving-part machines of RFC 9000 Sections 3.1 and 3.2
apply, with the bidirectional composition of RFC 9000 Section 3.4 and the
solicited transitions of RFC 9000 Section 3.5:

```text
sending part:   Ready -> Send -> Data Sent -> Data Recvd
                  |       |         |
                  +-------+---------+--> Reset Sent -> Reset Recvd

receiving part: Recv -> Size Known -> Data Recvd -> Data Read
                  |         |             |
                  +---------+-------------+--> Reset Recvd -> Reset Read
```

### 2.2 zmux deltas

| Rule | Delta | Defined in |
|---|---|---|
| Acknowledgement | "Acknowledged" means "passed to the carrier" outside multipath, and "covered by PIPE_ACK" in multipath sessions. Outside multipath, Data Sent -> Data Recvd and Reset Sent -> Reset Recvd therefore happen as soon as the FIN or reset has been written. | SPEC 7.4 |
| Reliable reset | RESET_STREAM_AT moves the sending part to Data Sent (not Reset Sent) and the receiving part to Size Known, as reliable-stream-reset-11 Section 5.3 defines; Data Recvd is reached once all data below the smallest Reliable Size is acknowledged / received. | SPEC 7.5 |
| Pre-offer phase | When the stream preamble is in use, a peer-initiated stream has a pre-offer phase: it exists and counts against credit, but is not offered to the application until its preamble is complete. | EXTENSIONS 4.4 |
| Release | After both parts are terminal, the stream waits for the application's release before its state is discarded and its credit returns. | SPEC 7.6, 8.5 |
| Answer to STOP_SENDING | Once a sending part has received STOP_SENDING, it sends no new data and no FIN; it answers with RESET_STREAM or RESET_STREAM_AT. | SPEC 4.3 |
| PRIORITY_UPDATE in any state | PRIORITY_UPDATE is permitted in every state of a part the receiver sends on and opens peer-initiated bidirectional streams. | EXTENSIONS 5.4 |
| Rejection | A peer stream at or above a GOAWAY watermark the endpoint sent is rejected by the stack and never offered; a stream the application rejects was offered, but none of its data was read. Either way the endpoint sends RESET_STREAM(ZMUX_REJECTED) on its sending part (bidirectional streams), which moves that part to Reset Sent, and STOP_SENDING(ZMUX_REJECTED) on its receiving part, which then waits for the peer's reset or FIN. | EXTENSIONS 3.4, 7.2 |
| Duplicates and reordering | In multipath sessions, every frame may be duplicated or reordered. A frame that does not advance a state is ignored. | MULTIPATH 7.6 |

### 2.3 Life cycle of a stream record

```text
   (no state)
       |  first frame sent (local) / first opening frame received or implied (peer)
       v
   OPEN ----------------------------------------------+
       |  preamble complete (peer streams, preamble in use)
       v                                              |
   OFFERED (peer streams) / OWNED (local streams)     |  rejected (GOAWAY, application)
       |  both parts terminal                         v
       v                                          REJECTED (parts terminal, never offered)
   TERMINAL                                           |
       |  application released the stream             |  session closing or immediately
       v                                              v
   DISCARDED: state freed; MAX_STREAMS may grow by one for peer streams
```

- Local streams have no OFFERED step: the application owns them from the
  first API call. Their identifier is allocated at the first emitted frame
  (SPEC 7.2).
- A peer stream that becomes TERMINAL before it is offered is still offered
  (with its preamble, data and final status) and must be released by the
  application before it is discarded (SPEC 8.5).
- A stream rejected by the stack (REJECTED above) is discarded as soon as
  both parts are terminal, without an application release (SPEC 7.6). A stream the application rejects is an ordinary
  OFFERED stream and is discarded when it is released.

### 2.4 Frames by state

RFC 9000 Section 3.3 lists the frames permitted in each state. In addition:

| Frame | Sending part states | Receiving part states |
|---|---|---|
| RESET_STREAM_AT | sent from Send or Data Sent | received in any state; transitions as the reliable reset rule (Section 2.2) |
| PRIORITY_UPDATE | received in any state (applies to the sending part) | sent in any state (requests a priority for the peer's sending part) |
| DATAGRAM with a flow prefix | n/a | associated with a stream that is not discarded; otherwise dropped (EXTENSIONS 6.4) |

Frames for a DISCARDED stream are ignored (SPEC 7.6).

### 2.5 Application-visible outcomes

These outcomes are normative for traces (TRACES.md) and for the errors an
implementation reports to its application. "Remote" means the peer caused it.

| Situation | Read returns | Write returns |
|---|---|---|
| peer sent FIN, all data read | end of stream | (unaffected) |
| peer RESET_STREAM(c) / RESET_STREAM_AT(c) after reliable data read | stream reset, code c, remote, even if all data and a FIN arrived, unless the end of stream was already read (SPEC 7.5) | (unaffected) |
| peer STOP_SENDING(c) | (unaffected) | stream stopped, code c, remote; for every write, including one already in progress |
| local stop(c) (CancelRead) | closed by local stop, code c | (unaffected) |
| local reset(c) (CancelWrite) | (unaffected) | closed by local reset, code c |
| ZMUX_REJECTED from peer | stream rejected (retryable) | stream rejected (retryable) |
| stream index at or above a received GOAWAY watermark | stream rejected (retryable) | stream rejected (retryable) |
| stream opened locally, neither emitted nor pinned, when a GOAWAY arrives, and every open call after it (EXTENSIONS 3.5 rule 2) | going away (retryable) | going away (retryable) |
| session closed by peer CONNECTION_CLOSE | the data received before it, for as long as the read drain lasts (SPEC 6.5), then session error with the peer's code | session error with the peer's code at once |
| session closed locally or by timeout | session error with the local reason | same |

A stream-level outcome affects only its stream (SPEC 9.3). When several
apply, the first one that happened wins, except that a session error replaces
an in-progress blocking wait of any kind: a blocked writer or reader is woken
with the session error as soon as the session ends. The one exception is a
reader after the peer's CONNECTION_CLOSE: it keeps getting the data received
before the close until it is read or the linger timeout of the read drain
expires (SPEC 6.5), and only then the session error.

---

## 3. Pipes

### 3.1 Outbound pipe (the local endpoint writes)

```text
                     Hello sent
   (none) ---------------------------------> JOINING ---------------------------+
                                               |                                 | carrier error, failed Reply,
              Reply verified, decision accept  |                                 | no Reply within the
                                               v                                 v join timeout
   session established (pipe 0) ---------> ACTIVE <------------> SUSPECT ----------> FAILED
   acceptor Confirmed a down/bidi join ------^   stall > T_suspect /  |  T_fail with an  ^  ^
                                                 ack advances and     |  ACTIVE alterna- |  |
                                                 writes resume        |  tive, T_dead as |  |
                                   graceful     |                     |  last pipe,      |  |
                                   removal      v    graceful removal |  error, abrupt   |  |
                                             DRAINING <---------------+  removal --------+  |
                                                |  \ drain not complete after T_fail,       |
                                                |   +- carrier error, abrupt removal -------+
                                                |  PIPE_ABANDON exchange complete and
                                                |  all stream data sent on it acknowledged
                                                v
                                             CLOSED (write side shut down)

   FAILED or CLOSED, after own PIPE_ABANDON acknowledged, and either the
   peer's PIPE_ABANDON received or unilateral retirement, and inbound side
   ended -> RETIRED; FAILED -> RETIRED also by local retirement at the cap
   while suspended (MULTIPATH 5.4 step 9)
```

"Stall" is an ack stall or a write stall (MULTIPATH 7.1). T_dead is the
stall limit of the last pipe of a direction (MULTIPATH 7.1). All durations follow the boundary convention of SPEC 1.3 (a stall
"longer than T" means one that has lasted T). A stall of T_suspect on a
DRAINING pipe marks it suspect, which moves it to the end of the pipe choice
of MULTIPATH 6.5 and reinjects its unacknowledged information; the pipe stays
DRAINING. A JOINING pipe has no stall clock: it fails only
on a carrier error, a failed Reply or the join timeout (MULTIPATH 5.7, Join
deadline), and t_ref starts when it becomes ACTIVE.

| From | Event | To | Actions |
|---|---|---|---|
| (none) | session established: pipe 0 (both bootstrap carriers) | ACTIVE | t_ref starts at establishment; its RTT state starts from the initial values or the test hook |
| (none) | joiner allocates pipe ID and writes the Hello | JOINING | no record on it; not usable; stream data only in the first batch, while no outbound pipe is usable (MULTIPATH 5.2, 5.7, 11.1 rule S1) |
| (none) | acceptor's join with a down or bidi direction becomes Confirmed | ACTIVE | acceptor writes a record carrying a complete PIPE_ACK snapshot (when it has an entry), PIPE_PING and its PIPE_STATUS request, if any, within max_ack_delay (MULTIPATH 5.4 step 8) |
| JOINING | Reply verified with decision 0 | ACTIVE | writes the confirmation, then the first record (MULTIPATH 5.2, 5.7 step 4); stall clocks start |
| JOINING | Reply verified with decision 1 | RETIRED | close carrier; no PIPE_ABANDON; refusal backoff (MULTIPATH 5.7 step 1) |
| JOINING | carrier error, failed Reply, anything else read before the Reply, no Reply within the join timeout (MULTIPATH 5.7, Join deadline), or removal (local, or PIPE_ABANDON received) | FAILED | reinject the first batch; PIPE_ABANDON(ZMUX_PIPE_FAILED) on another pipe; never a session error |
| ACTIVE | ack stall or write stall longer than T_suspect (ack stalls only while the endpoint has a live inbound pipe) | SUSPECT | stop new stream data; reinject; take back frames not yet handed to the adapter; PIPE_PING |
| ACTIVE | another attachment of the same joiner and non-zero fate group failed abruptly, that attachment's graceful removal had not started (no PIPE_ABANDON(NO_ERROR) sent or received for it) and it was not abandoned with ZMUX_PIPE_RESOURCE_LIMIT (MULTIPATH 7.1), and this pipe has unacknowledged ack-eliciting bytes | SUSPECT | as above (an idle pipe is probed instead) |
| SUSPECT | the cumulative acknowledged position has advanced since this pipe entered SUSPECT, and the carrier accepts writes (a write completes or the carrier becomes writable again; an explicit refusal is not acceptance). The two conditions may become true in either order: the sender re-evaluates on acknowledgement progress, on write completion and on restored writability. Progress is reset on each entry to SUSPECT, so a repeated old acknowledgement does not count | ACTIVE | drop reinjections now acknowledged |
| SUSPECT (confirmed) | stall longer than T_fail while another outbound pipe is ACTIVE and not held; stall longer than T_dead while none is; in both cases ack stalls count only while the endpoint has a live inbound pipe | FAILED | close carrier; PIPE_ABANDON(ZMUX_PIPE_FAILED) |
| SUSPECT | carrier error, abrupt removal, PIPE_ABANDON(error) received | FAILED | close carrier; PIPE_ABANDON(ZMUX_PIPE_FAILED) if not yet sent |
| ACTIVE | carrier error, abrupt removal, PIPE_ABANDON(error) received | FAILED | reinject; close carrier; PIPE_ABANDON(ZMUX_PIPE_FAILED), or ZMUX_PIPE_RESOURCE_LIMIT for a removal for a local resource limit or a loop (MULTIPATH 8.3) |
| ACTIVE, SUSPECT | graceful removal (local) or PIPE_ABANDON(NO_ERROR) received | DRAINING | stop new stream data; PIPE_ABANDON(NO_ERROR) if not yet sent |
| DRAINING | stall of T_suspect | DRAINING (marked suspect) | last choice for control frames; reinject the unacknowledged information, stream data included, once |
| DRAINING | PIPE_ABANDON exchange complete (own sent, peer's received) and all stream data sent on the pipe acknowledged, checked when the own PIPE_ABANDON is sent, the peer's arrives or an acknowledgement arrives (MULTIPATH 8.2) | CLOSED | graceful write shutdown; reinject the information of unacknowledged control frames |
| DRAINING | drain not complete T_fail after entering DRAINING; carrier error; abrupt removal; PIPE_ABANDON(error) received | FAILED | reinject what was not yet reinjected; close carrier; no second PIPE_ABANDON |
| FAILED, CLOSED | own PIPE_ABANDON acknowledged, peer's PIPE_ABANDON received or unilateral retirement (max(2 s, 3 x PTO) after that acknowledgement), inbound side ended; at the first moment all hold, including the moment the failure or the drain itself completes them (MULTIPATH 8.4) | RETIRED | free state; for an attachment the peer joined, its pipe ID's bit stays set in the replay window until it slides out (MULTIPATH 4.3, 8.4) |
| FAILED | the endpoint is SUSPENDED, at its cap of unretired attachments, a rejoin needs the room, and this is the oldest failed attachment whose own PIPE_ABANDON is unacknowledged (MULTIPATH 5.4 step 9) | RETIRED | free state, including the pending PIPE_ABANDON |
| JOINING, ACTIVE, SUSPECT, DRAINING | the endpoint is SUSPENDED, at its cap of unretired attachments with none failed, a join that provides a direction it lacks needs the room, and this attachment has the oldest last progress (MULTIPATH 5.4 step 9) | RETIRED | reinject; close carrier; free state; no PIPE_ABANDON |

Modifiers: the effective **priority** and **standby** flag of the outbound
direction (local setting, else the peer's PIPE_STATUS request, else priority 0
and available), the **held** mark of the attachment (held by either endpoint)
and the **suspect mark** of a DRAINING pipe restrict
scheduling (MULTIPATH 6.5, 8.2, 9, 9.1) without being states; so may local
scheduler state. A held pipe in any state carries only what MULTIPATH 11 rule
S1a allows.

New stream data may be scheduled only in ACTIVE, and in a JOINING pipe's first
batch, reinjected information first, while no outbound pipe is usable; control frames may use SUSPECT and DRAINING
pipes as a last resort (MULTIPATH 11.1 rule S1).
An outbound pipe is **live** in JOINING, ACTIVE, SUSPECT and DRAINING, and
**serving** when it is live and not held (MULTIPATH 8.5).
The last pipe of a direction (no other outbound pipe ACTIVE and not held) fails from a
stall only after T_dead (MULTIPATH 7.1).

### 3.2 Inbound pipe (the local endpoint reads)

| From | Event | To | Actions |
|---|---|---|---|
| (none) | bootstrap, or acceptor's join (up or bidi) becomes Confirmed | OPEN | count positions; acknowledge |
| (none) | joiner wrote a Hello with direction down or bidi | JOINING | nothing read reaches the session; not listed in PIPE_ACK yet; one QX_TRANSPORT_PARAMETERS record before the Reply is consumed (MULTIPATH 5.7 step 3) |
| JOINING | Reply verified with decision 0 | OPEN | the attachment becomes ACTIVE (MULTIPATH 5.7 step 4) |
| JOINING | Reply verified with decision 1 | RETIRED | as for the outbound pipe |
| JOINING | carrier error, failed Reply, or no Reply within the join timeout (MULTIPATH 5.7, Join deadline) | ENDED (failed) | as for OPEN below |
| OPEN | graceful end at a record boundary after PIPE_ABANDON or CONNECTION_CLOSE was received, or after the endpoint sent PIPE_ABANDON(NO_ERROR) for the attachment | ENDED (graceful) | final position in next PIPE_ACK |
| OPEN | linger timeout after the PIPE_ABANDON exchange completed | ENDED (graceful) | close carrier |
| OPEN | carrier error, reset, end inside a record, or unexpected end | ENDED (failed) | discard incomplete record; fail own outbound direction of a pair; PIPE_ABANDON(ZMUX_PIPE_FAILED) (MULTIPATH 7.3) |
| OPEN, attachment without a local outbound direction | inbound silence reaches the limit in MULTIPATH 7.3, including its allowance for the last live inbound pipe | ENDED (failed) | as above; close carrier |
| OPEN | local abrupt removal | ENDED (failed) | close carrier |
| ENDED | attachment retired (MULTIPATH 8.4; at once when the end of this direction completes the conditions) | RETIRED | stop listing in PIPE_ACK |

An inbound pipe is **live** while JOINING or OPEN, and **serving** when it is
live and not held (MULTIPATH 8.5). Only OPEN inbound pipes that are not held
count for leaving SUSPENDED (RESUME 4.4).

### 3.3 Lanes

A pipe with lanes (MULTIPATH 2.5) has the states above as a whole; its
lanes have none of their own. A lane exists from its PIPE_LANE until the
pipe ends: "acknowledged position advances" and every stall in the tables
above are taken at the pipe's cumulative acknowledgement point (MULTIPATH
2.5, 7.1); "carrier error", "reset", "end inside a record" and "unexpected
end" apply to any lane and fail the whole pipe; a graceful end is the
graceful end of every lane at a record boundary (MULTIPATH 7.3, 8.2); and
"count positions; acknowledge" counts each lane's position (MULTIPATH 6.1).
Only confirmed lanes fail their pipe: a lane that names no live pipe is
closed, a writer's lane that ends before it is confirmed (a PIPE_ACK position
above 0 on it, within the join timeout, MULTIPATH 5.7) is refused (MULTIPATH
5.8), and on the reader's side an inbound lane that ends before its second
record is no event.

| Pipe state (outbound) | Lanes the writer may open |
|---|---|
| JOINING | none (lane 0 not yet acknowledged) |
| any state of a Sealed pipe | none: a Sealed pipe has no lanes (MULTIPATH 5.8) |
| ACTIVE, SUSPECT | new lanes once a position greater than 0 on lane 0 is acknowledged, none after a refused one; a lane carries only its PIPE_LANE until confirmed; SUSPECT pipes take only what rule S1 of MULTIPATH 11.1 allows, on any confirmed lane |
| DRAINING, FAILED, CLOSED, RETIRED | none |

### 3.4 Handshake of a join

The Join states of secure-carrier/SPEC.md Section 11.5 lie around the pipe states. A
carrier below has no attachment state on the acceptor until Confirmed:

| Side | Join state | Pipe state |
|---|---|---|
| Joiner | Pending | none: the pipe ID is consumed (MULTIPATH 5.7 step 1), the carrier still connecting, or a pair still incomplete |
| Joiner | HelloSent | JOINING |
| Joiner | Proven, decision 0 | ACTIVE, inbound OPEN |
| Acceptor | classified to step 6 of MULTIPATH 5.4 | none; holds a slot |
| Acceptor | Unconfirmed | none; the Pipe ID's bit is set, the first batch applied |
| Acceptor | Confirmed | ACTIVE and OPEN by direction; cap check and displacement happen here |

### 3.5 Attachments without multipath

Outside multipath sessions there is one attachment, pipe 0, with no
JOINING, SUSPECT or DRAINING states: the failure of either direction, on any
of its lanes, ends the session (SPEC 6.6).

---

## 4. Session

### 4.1 States

| State | Meaning | Timers |
|---|---|---|
| ESTABLISHING | the carrier handshake or either part of the parameter exchange is still pending (SPEC 6.1). Application frames wait for the peer's parameters except for plain QMux 0-RTT (SPEC 5.1, 6.1.2) | handshake timeout |
| ACTIVE | normal operation | idle timeout, keep-alive |
| DRAINING | GOAWAY sent or received; no new streams; existing streams continue | idle timeout, keep-alive, GOAWAY fence |
| SUSPENDED | resume in use and no serving outbound or no serving inbound pipe (MULTIPATH 8.5) | resume grace |
| CLOSING | CONNECTION_CLOSE sent or received, or idle timeout expired; write sides shut down; reading until end or linger timeout; after a received CONNECTION_CLOSE also the read drain: no new streams, nothing sent, reads return the data received before the close (SPEC 6.5) | linger timeout |
| CLOSED | all state released | none |

### 4.2 Transitions

| From | Event | To | Actions |
|---|---|---|---|
| ESTABLISHING | the complete local parameters record was written successfully and the peer's parameters were processed successfully, in either order, before the handshake deadline (SPEC 6.1) | ACTIVE | fix roles, features and any multipath session secret. Start idle and keep-alive timers (SPEC 6.4) and apply any pending GOAWAY transition |
| ESTABLISHING | loss of a required bootstrap direction before establishment (SPEC 6.6) | CLOSED | report carrier failure (RESUME 4.1) |
| ESTABLISHING | invalid parameters or first frame | CLOSING | CONNECTION_CLOSE(transport error) |
| ESTABLISHING | handshake timeout | CLOSED | close carriers without frames |
| ESTABLISHING | carrier handshake fails before completion (SPEC 6.1) | CLOSED | close carriers without frames; drop early bytes; report handshake failure |
| ESTABLISHING | first bytes rejected (SPEC 6.2) | CLOSING | QX_TRANSPORT_PARAMETERS, then CONNECTION_CLOSE(PROTOCOL_VIOLATION) |
| ACTIVE | GOAWAY sent or received | DRAINING | EXTENSIONS 3.3, 3.5 |
| ACTIVE, DRAINING | no serving outbound or inbound pipe (MULTIPATH 8.5), resume in use | SUSPENDED | RESUME 4.1 |
| ACTIVE, DRAINING | no serving outbound or inbound pipe (MULTIPATH 8.5), resume not in use (multipath) | CLOSING or CLOSED | CONNECTION_CLOSE(NO_VIABLE_PATH) if an outbound pipe is live; report pipes lost (MULTIPATH 8.5) |
| ACTIVE, DRAINING | bootstrap pipe failure, not a multipath session | CLOSED | report carrier failure (SPEC 6.6) |
| ACTIVE, DRAINING | graceful end of the inbound bootstrap pipe without CONNECTION_CLOSE, session without acknowledgement (plain QMux peer) | CLOSING | shut down writes without frames; report the peer's idle close (SPEC 6.4) |
| ACTIVE, DRAINING | graceful end of the inbound bootstrap pipe (every lane) without CONNECTION_CLOSE, pipe acknowledgement in use | CLOSED | a pipe failure: report carrier failure (`PipesLost`, SPEC 6.4, 6.6) |
| SUSPENDED | an ACTIVE outbound pipe and an OPEN inbound pipe exist, neither held | DRAINING if it was DRAINING or a GOAWAY was sent or received while suspended, otherwise ACTIVE | stop grace timer; send queued frames (RESUME 4.4); the first records of the new pipes already carried complete PIPE_ACK snapshots (RESUME 5) |
| SUSPENDED | local protocol error detected (for example on an inbound pipe of a partially suspended endpoint) | CLOSING, or CLOSED without a live outbound pipe | CONNECTION_CLOSE on every live outbound pipe (SPEC 6.5) |
| SUSPENDED | grace timer expired | CLOSED (or CLOSING if an outbound pipe is live) | ZMUX_RESUME_TIMEOUT (RESUME 8) |
| SUSPENDED | application closes | CLOSED (or CLOSING if an outbound pipe is live) | CONNECTION_CLOSE on any live outbound pipe (RESUME 11) |
| any but CLOSED | fail-closed resume condition | CLOSING or CLOSED | ZMUX_RESUME_FAILED (RESUME 7) |
| ACTIVE, DRAINING | local close or local protocol error | CLOSING | CONNECTION_CLOSE on every live outbound pipe, then shut down writes (SPEC 6.5) |
| ACTIVE, DRAINING, SUSPENDED | CONNECTION_CLOSE received | CLOSING | start the read drain (SPEC 6.5); no new streams accepted, writes fail with the peer's error; at most one CONNECTION_CLOSE per outbound pipe; shut down writes |
| ACTIVE, DRAINING | idle timeout | CLOSING | shut down writes without frames; in sessions with acknowledgement (multipath or pipe acknowledgement) CONNECTION_CLOSE(ZMUX_IDLE_TIMEOUT) first (SPEC 6.4) |
| DRAINING | all streams done and application closes | CLOSING | application CONNECTION_CLOSE(NO_ERROR) |
| CLOSING | every inbound pipe ended, or linger timeout; after a received CONNECTION_CLOSE also not before the read drain is over (the data received before it read, or the linger timeout) | CLOSED | close carriers (abortive close only after the linger timeout); release state and discard unread data |

### 4.3 Error precedence

The session error is the first of: a processed peer CONNECTION_CLOSE, a local
close or detected violation, a timeout, a carrier failure (SPEC 6.5).

### 4.4 Session epochs

In a multipath session each endpoint also runs the epoch exchange of MULTIPATH 10.7,
independently of the session states above; d is its last completed epoch:

| End | Epoch state | New joins use | Epochs accepted |
|---|---|---|---|
| either | Stable(d) | d | d |
| offering | Offering | d | d |
| offering | committed, timer R running | d+1 | d, d+1 |
| answering | answered, awaiting a switch trigger from MULTIPATH 10.7 | d | d, d+1 |
| answering | switched under MULTIPATH 10.7, timer R running | d+1 | d, d+1 |

---

## 5. Protocol timing index

This index points to the timing rules a peer can rely on. An em dash means
the contract supplies no fixed value for that column. Durations follow the
monotonic-clock convention in [SPEC Section 1.3](SPEC.md#13-conventions).

| Timer or timing rule | Start or trigger | Default or absent value | Protocol bounds and units | Contract |
|---|---|---|---|---|
| Bootstrap establishment | Bootstrap establishment pending | — | Local duration; expiry closes the carrier | [SPEC Section 6.1](SPEC.md#61-establishment) |
| Split bootstrap pairing | First half awaits its complement | — | Establishment handshake timeout | [SPEC Section 6.1.1](SPEC.md#611-pairing-split-carriers) |
| First record or Hello | Accepted carrier established, before classification | — | Local duration; expiry closes the carrier | [MULTIPATH Sections 5.5–5.6](MULTIPATH.md#56-pending-join-limits) |
| Join deadline | Joiner enters JOINING; acceptor classifies Hello and takes a slot | 10 s | Positive, at most 60 s per end | [MULTIPATH Section 5.7](MULTIPATH.md#57-joiner-behaviour) |
| Acceptor's first outbound Join record | A down or bidirectional Join becomes Confirmed and is attached | 25 ms if the ACK delay parameter is absent | Acceptor's `zmux_max_ack_delay`, in ms | [MULTIPATH Section 5.4, step 8](MULTIPATH.md#54-acceptor-processing) |
| Lane confirmation | Lane stream opens, until confirmed by PIPE_ACK | Join timeout | Same bound as Join | [MULTIPATH Section 5.8](MULTIPATH.md#58-opening-a-lane) |
| Join refusal backoff | Verified refusal or peer resource-limit abandonment | 1 s on first event | Doubles to 60 s; the qualifying retirement in the contract can end the wait sooner | [MULTIPATH Section 5.7](MULTIPATH.md#57-joiner-behaviour) |
| Session idle timeout | Establishment or qualifying activity; stops at suspension and restarts on leaving it | Absent advertisement counts as 0; 30,000 ms recommended to send | Minimum nonzero advertisement, or off if both are zero; whole ms, at most 2^62 − 1 ms per advertisement | [SPEC Section 5.3](SPEC.md#53-core-parameters), [Section 6.4](SPEC.md#64-idle-timeout-and-keep-alive), [RESUME Section 4.4](RESUME.md#44-leaving-suspended) |
| Keep-alive | Idle timer has not restarted for the chosen period | — | When used, shorter than the effective idle timeout; at most one request per idle-timer restart | [SPEC Section 6.4](SPEC.md#64-idle-timeout-and-keep-alive) |
| Resume grace | Once on entering SUSPENDED | Absent leaves resume unnegotiated | Smaller of the two advertised values; 1 to 2^62 − 1 ms | [RESUME Sections 3, 4 and 8](RESUME.md#3-negotiation) |
| PIPE_ACK delay | First newly processed ack-eliciting byte on an inbound pipe; immediate cases follow the contract | 25 ms if absent | Advertised range 0 to 2^14 − 1 ms; measured ACK Delay field in µs | [MULTIPATH Sections 3.2, 6.2 and 6.3](MULTIPATH.md#63-when-to-acknowledge) |
| Outbound stall thresholds | Acknowledgement or carrier-write progress stalls on an attached pipe | — | T_suspect ≥ max(50 ms, 2 × PTO); T_fail ≥ max(2 s, 8 × PTO, T_suspect) when another outbound pipe is ACTIVE; T_dead ≥ max(1 s, T_suspect) on the last outbound pipe | [MULTIPATH Section 7.1](MULTIPATH.md#71-suspect-and-failed-pipes) |
| Idle probe on a one-way attachment | Last ack-eliciting byte reaches the carrier, or pipe becomes ACTIVE if none | — | Probe interval at most 15 s; probe dispatch also follows the PIPE_PING rate rule | [MULTIPATH Sections 6.4 and 7.1](MULTIPATH.md#71-suspect-and-failed-pipes) |
| Inbound silence on a one-way attachment | Last complete record, or entry to OPEN if none | — | At least L_in from the contract, in seconds; the last live inbound pipe can wait longer | [MULTIPATH Section 7.3](MULTIPATH.md#73-inbound-pipe-end-and-inbound-silence) |
| Pipe drain | Entry to DRAINING | — | T_fail bounds the wait for the exchange and outstanding stream acknowledgements | [MULTIPATH Section 8.2](MULTIPATH.md#82-graceful-removal) |
| Unilateral retirement | Own PIPE_ABANDON acknowledged and peer PIPE_ABANDON still missing | — | max(2 s, 3 × PTO), with the PTO selection in the contract | [MULTIPATH Section 8.4](MULTIPATH.md#84-retirement) |
| Linger and read drain | Close dispatch completes or its wait ends; on receipt if sending no close. For pipe removal, the PIPE_ABANDON exchange completes | 333 ms input SRTT when unknown | min(2 s, max(250 ms, 3 × SRTT)); also bounds the close waits specified in step 1 | [SPEC Section 6.5](SPEC.md#65-closing), [MULTIPATH Section 8.2](MULTIPATH.md#82-graceful-removal) |
| QX_PING outstanding request | Request sent | — | max(1 s, 3 × SRTT), ending sooner on a qualifying response or failure of the sending pipe | [SPEC Section 4.5](SPEC.md#45-qx_ping) |
| GOAWAY fence | QX_PING response covers the fence | — | Wait a further SRTT in the multipath and inbound-lane cases | [EXTENSIONS Section 3.3](EXTENSIONS.md#33-sending-two-phases-with-a-ping-fence) |
| Datagram holding before stream open | Eligible arrival before the opening frame | — | Optional, at most one smoothed RTT; duplicates do not renew the hold | [EXTENSIONS Sections 6.4 and 6.9](EXTENSIONS.md#64-association-rules) |
| DATAGRAM_ACK report spacing | New arrival for the reported pipe and channel | 25 ms floor without SRTT | At least max(25 ms, SRTT / 4) per tuple; per-session cap in a rolling 1 s window; Ack Delay field in µs | [EXTENSIONS Section 6.10](EXTENSIONS.md#610-datagram_ack) |
| Ping and no-effect budgets | Ping, qualifying padding or chargeable frame | — | Rolling 1 s sender limits; receiver token replenishment in seconds | [SPEC Sections 9.4 and 13.2](SPEC.md#943-sender-rules-the-compliant-floor), [MULTIPATH Section 6.4](MULTIPATH.md#64-pipe_ping) |
| SESSION_EPOCH retransmission | Offer sent until answer arrives; answer sent until acknowledged | Pipe probe interval | Repeat on each new pipe and once per probe interval of each pipe | [MULTIPATH Section 10.7](MULTIPATH.md#107-session-epochs) |
| SESSION_EPOCH retention R | Offering end commits; answering end meets a switch trigger | — | 180 s (three times the maximum Join deadline); see the later-offer rule for earlier deletion | [MULTIPATH Section 10.7](MULTIPATH.md#107-session-epochs) |
| Secure carrier rejection stall | Reject policy selects stall | — | Closes silently on expiry; Join remains subject to its deadline | [secure-carrier/SPEC Section 9](secure-carrier/SPEC.md#9-errors), [MULTIPATH Section 5.4](MULTIPATH.md#54-acceptor-processing) |
