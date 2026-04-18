# Morze Signaling Server API

## Connection

WebSocket connection to the server:

```
ws://<host>:<port>
```

Default port: `9001`. All messages are JSON objects sent as WebSocket text frames.

## Server Configuration

| Parameter | CLI arg | Env variable | Default |
|-----------|---------|-------------|---------|
| Port | `argv[1]` | `PORT` | `9001` |
| Threads | `argv[2]` | `THREADS` | `1` |
| DB path | `argv[3]` | `DB_PATH` | `morze.db` |

---

## Room Types

| Type | Value | Description |
|------|-------|-------------|
| Direct | `"direct"` | P2P chat, max 2 participants. Signaling only (offer/answer/ICE). Messages go directly between clients via WebRTC. |
| Group | `"group"` | Group chat. Server relay messages via broadcast. Supports message buffering for offline members. |

---

## Client -> Server Messages

### `join`

Join or reconnect to a room.

```json
{
  "type": "join",
  "roomId": "my-room",
  "username": "alice",
  "roomType": "direct"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | `"join"` |
| `roomId` | string | yes | Room identifier (non-empty) |
| `username` | string | yes | Display name (non-empty) |
| `roomType` | string | no | `"direct"` or `"group"`. Default: `"direct"`. Ignored if room already exists. |

**Reconnection:** If a member with the same `username` exists in the room but is offline (disconnected without `leave`), the server reconnects them with the **same `peerId`**. For group rooms, buffered messages are delivered after the `joined` response.

**Errors:**
- `"roomId and username must be non-empty"`
- `"session already joined"`
- `"room type mismatch"` — room exists with a different type
- `"username already in use in this room"` — same username is already online
- `"direct room supports at most 2 participants"`
- `"roomType must be 'direct' or 'group'"`

---

### `offer`

Send a WebRTC offer to a peer. **Direct rooms only.**

```json
{
  "type": "offer",
  "roomId": "my-room",
  "toPeerId": "peer2",
  "sdp": { "type": "offer", "sdp": "v=0..." }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | `"offer"` |
| `roomId` | string | yes | Room identifier |
| `toPeerId` | string | yes | Target peer's ID |
| `sdp` | any | yes | SDP payload (forwarded as-is) |

**Errors:**
- `"join room before signaling"`
- `"roomId does not match active session room"`
- `"offer/answer/ice-candidate are allowed only in direct rooms"`
- `"target peer is offline"`

---

### `answer`

Send a WebRTC answer to a peer. **Direct rooms only.**

```json
{
  "type": "answer",
  "roomId": "my-room",
  "toPeerId": "peer1",
  "sdp": { "type": "answer", "sdp": "v=0..." }
}
```

Fields identical to `offer`. Same errors apply.

---

### `ice-candidate`

Send an ICE candidate to a peer. **Direct rooms only.**

```json
{
  "type": "ice-candidate",
  "roomId": "my-room",
  "toPeerId": "peer1",
  "candidate": { "candidate": "candidate:...", "sdpMid": "0" }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | `"ice-candidate"` |
| `roomId` | string | yes | Room identifier |
| `toPeerId` | string | yes | Target peer's ID |
| `candidate` | any | yes | ICE candidate (forwarded as-is) |

Same errors as `offer`.

---

### `group-message`

Send a message to all online members of a group room. **Group rooms only.**

```json
{
  "type": "group-message",
  "roomId": "my-group",
  "payload": { "text": "Hello everyone!" }
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | `"group-message"` |
| `roomId` | string | yes | Room identifier |
| `payload` | any | yes | Message content (forwarded as-is) |

The message is saved to the server database and broadcast to all online members. Offline members will receive it as a buffered message on reconnect.

**Errors:**
- `"group-message requires fields: roomId, payload"`
- `"join room before signaling"`
- `"roomId does not match active session room"`
- `"group message allowed only in group chats"`

---

### `ack`

Acknowledge receipt of group messages up to a sequence number.

```json
{
  "type": "ack",
  "roomId": "my-group",
  "upToSeq": 42
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | `"ack"` |
| `roomId` | string | yes | Room identifier |
| `upToSeq` | int64 | yes | Acknowledge all messages with `messageSeq <= upToSeq` |

The server updates the member's cursor and cleans up messages that all members have acknowledged. Without ACK, messages remain in the database and will be re-delivered on each reconnect.

**Errors:**
- `"ack requires fields: roomId, upToSeq(int)"`
- `"session is not in any room"`
- `"roomId does not match active session room"`

---

### `leave`

Explicitly leave a room. Permanently removes the member.

```json
{
  "type": "leave",
  "roomId": "my-room",
  "peerId": "peer1"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `type` | string | yes | `"leave"` |
| `roomId` | string | yes | Room identifier |
| `peerId` | string | yes | Your peer ID (from `joined` response) |

The member is fully removed from the room and database. If no members remain, the room is deleted. No explicit success response — other members receive `peer-left`.

**Errors:**
- `"leave requires fields: roomId, peerId"`
- `"session is not in any room"`
- `"roomId does not match active session room"`
- `"peerId does not match active session peerId"`

---

## Server -> Client Messages

### `joined`

Response to a successful `join`.

```json
{
  "type": "joined",
  "roomId": "my-room",
  "roomType": "direct",
  "peerId": "peer1",
  "participants": [
    { "peerId": "peer2", "username": "bob" }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | `"joined"` |
| `roomId` | string | Room identifier |
| `roomType` | string | `"direct"` or `"group"` |
| `peerId` | string | Your assigned peer ID (save this!) |
| `participants` | array | Currently **online** members (excluding you) |

**Important:** `peerId` is stable across reconnections. If you disconnect and rejoin with the same `username`, you get the same `peerId` back. Store `peerId` locally.

---

### `peer-joined`

Broadcast when another member joins or reconnects.

```json
{
  "type": "peer-joined",
  "roomId": "my-room",
  "peerId": "peer2",
  "username": "bob"
}
```

---

### `peer-left`

Broadcast when a member leaves or disconnects.

```json
{
  "type": "peer-left",
  "roomId": "my-room",
  "peerId": "peer2"
}
```

**Note:** `peer-left` is sent both for explicit `leave` and connection drop. On connection drop, the member remains in the room (they may reconnect). On explicit `leave`, the member is permanently removed.

---

### `offer` (forwarded)

Forwarded offer from another peer in a direct room.

```json
{
  "type": "offer",
  "roomId": "my-room",
  "fromPeerId": "peer1",
  "toPeerId": "peer2",
  "sdp": { "type": "offer", "sdp": "v=0..." }
}
```

---

### `answer` (forwarded)

Forwarded answer from another peer in a direct room.

```json
{
  "type": "answer",
  "roomId": "my-room",
  "fromPeerId": "peer2",
  "toPeerId": "peer1",
  "sdp": { "type": "answer", "sdp": "v=0..." }
}
```

---

### `ice-candidate` (forwarded)

Forwarded ICE candidate from another peer in a direct room.

```json
{
  "type": "ice-candidate",
  "roomId": "my-room",
  "fromPeerId": "peer1",
  "toPeerId": "peer2",
  "candidate": { "candidate": "candidate:...", "sdpMid": "0" }
}
```

---

### `group-message` (broadcast)

Broadcast message from another member in a group room.

```json
{
  "type": "group-message",
  "roomId": "my-group",
  "fromPeerId": "peer1",
  "messageSeq": 42,
  "payload": { "text": "Hello everyone!" }
}
```

| Field | Type | Description |
|-------|------|-------------|
| `type` | string | `"group-message"` |
| `roomId` | string | Room identifier |
| `fromPeerId` | string | Sender's peer ID |
| `messageSeq` | int64 | Monotonically increasing sequence number |
| `payload` | any | Message content |

**Client should:** Track the highest `messageSeq` received and send `ack` periodically or after processing.

---

### `buffered-messages`

Delivered after `joined` if there are unacknowledged messages for this member. **Group rooms only.**

```json
{
  "type": "buffered-messages",
  "roomId": "my-group",
  "messages": [
    {
      "messageSeq": 40,
      "fromPeerId": "peer1",
      "payload": { "text": "You missed this" },
      "createdAt": "2026-04-18T12:00:00Z"
    },
    {
      "messageSeq": 41,
      "fromPeerId": "peer2",
      "payload": { "text": "And this too" },
      "createdAt": "2026-04-18T12:01:00Z"
    }
  ]
}
```

Messages are ordered by `messageSeq` ascending. After processing, send `ack` with the highest `messageSeq`.

---

### `ack-confirm`

Response to a successful `ack`.

```json
{
  "type": "ack-confirm",
  "roomId": "my-group",
  "upToSeq": 42
}
```

---

### `error`

Sent on any validation or operation error.

```json
{
  "type": "error",
  "message": "description of the problem"
}
```

---

## Flows

### Direct Chat (P2P)

```
Client A                    Server                    Client B
   |                          |                          |
   |--- join(room, alice) --->|                          |
   |<-- joined(peerId=p1) ---|                          |
   |                          |                          |
   |                          |<--- join(room, bob) -----|
   |                          |--- joined(peerId=p2) --->|
   |<-- peer-joined(p2) -----|                          |
   |                          |                          |
   |--- offer(to=p2, sdp) -->|--- offer(from=p1) ------>|
   |                          |                          |
   |                          |<-- answer(to=p1, sdp) ---|
   |<-- answer(from=p2) -----|                          |
   |                          |                          |
   |--- ice(to=p2) --------->|--- ice(from=p1) -------->|
   |<-- ice(from=p2) --------|<-- ice(to=p1) -----------|
   |                          |                          |
   |========= WebRTC P2P established, data flows ======= |
   |<=============== direct data channel ===============>|
```

After WebRTC is established, messages go directly between clients. The server is not involved.

### Group Chat with Buffering

```
Alice                       Server                    Bob (online)    Carol (offline)
  |                           |                          |                  |
  |--- group-message -------->|                          |                  |
  |                           |-- save to DB (seq=1) ----|                  |
  |                           |--- group-message(seq=1)->|                  |
  |                           |                          |                  X
  |--- group-message -------->|                          |                  |
  |                           |-- save to DB (seq=2) ----|                  |
  |                           |--- group-message(seq=2)->|                  |
  |                           |                          |                  |
  |                           |<--- ack(upToSeq=2) ------|                  |
  |                           |--- ack-confirm --------->|                  |
  |                           |                          |                  |
  |                           |      ... time passes ... Carol reconnects   |
  |                           |                          |                  |
  |                           |<-------------- join(carol) -----------------|
  |                           |-------------- joined -------------------- >|
  |                           |--- buffered-messages(seq=1,2) ------------>|
  |<-- peer-joined(carol) ---|--- peer-joined(carol) -->|                  |
  |                           |                          |                  |
  |                           |<-------------- ack(upToSeq=2) -------------|
  |                           |-------------- ack-confirm ---------------->|
  |                           |                          |                  |
  |                           |  (all acked -> cleanup)  |                  |
```

### Reconnection

| Scenario | What happens |
|----------|-------------|
| Connection drops (app closed, network lost) | Member stays in room. `peer-left` sent to others. On reconnect with same `username` + `roomId`: same `peerId`, buffered messages delivered. |
| Explicit `leave` | Member permanently removed. Cannot reconnect to same slot. |
| Server restart | In-memory connections cleared. DB retains rooms and members. Clients must reconnect (join). Peer sessions cleared on startup. |

### Client Startup Checklist

1. Load saved rooms from local storage (`[{roomId, username}, ...]`)
2. Connect to server via WebSocket
3. For each saved room: send `join` with stored `roomId` + `username`
4. Handle `joined` response — update participant list
5. Handle `buffered-messages` — display missed messages, then send `ack`
6. Listen for live `group-message` / `peer-joined` / `peer-left`
7. Send `ack` periodically with the highest `messageSeq` received
8. On app close: WebSocket drops automatically (no need to send `leave` unless user explicitly leaves the room)