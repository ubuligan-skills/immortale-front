# Choosing a realtime approach

## Options, from simple to complex

| Option | Direction | Use when | Cost |
| --- | --- | --- | --- |
| Polling | Client asks | A delay of seconds is acceptable | Repeated requests |
| Server-Sent Events | Server to client | Notifications, feeds, progress, token streams | Connection limit per host on HTTP/1.1 |
| WebSocket | Both | Chat with presence, games, cursors, frequent messages both ways | Reconnection, scaling, authentication, monitoring |
| CRDT or OT | Both, with merging | Several people edit the same content, or offline editing | Highest; use an established library such as Yjs or ShareDB |

SSE with normal POST requests for writes covers many cases that appear to need WebSockets.

CRDTs and OT solve merging, not transport. They still need one of the channels above. CRDTs suit offline work and peer connections; OT normally depends on a central server.

## Deciding questions

- What delay would a user actually notice?
- Does the client send frequent messages, or only occasional writes?
- Can two people change the same thing at the same time?
- Must it work offline?
- Does the platform support long-lived connections? Many serverless platforms and proxies limit them.
- How many simultaneous connections are expected?

## Conflicts

Choose a strategy before implementation:

| Strategy | Fits |
| --- | --- |
| Last write wins | Low-value fields where losing a change is acceptable |
| Version check, then the user resolves | Valuable content that is rarely edited together |
| Lock | Long, exclusive edits; needs expiry |
| Automatic merge | Real simultaneous editing |

Never discard a user's edit silently.

## Implementation rules

**Polling**
- Pause when the tab is hidden, and refresh when it becomes visible.
- Wait for a response before scheduling the next request. Use conditional requests to save transfer, and back off on errors.

**SSE**
- Send an `id` with each event. After reconnection the browser sends `Last-Event-ID`, and the server can continue from there. Without ids, events are lost.
- Use HTTP/2 or later, or share one connection between tabs.
- Send a comment line regularly, so that proxies keep the connection open. Disable response buffering.
- `EventSource` cannot set headers. Authenticate with cookies, or read the stream with `fetch`.

**WebSocket**
- Reconnect with exponential backoff and random jitter.
- Detect dead connections with a heartbeat. A lost network does not always close the socket.
- After reconnection, request what was missed or reload the state.
- Check the `Origin` and authenticate. Browsers do not apply CORS to WebSockets.
- Queue or reject messages while disconnected, and show the connection state.

**All**
- Deliver each update through one channel. Receiving it twice causes duplicates and wrong order.
- Make applying an event idempotent by using ids or versions.
- Close connections on unmount.

## Upgrade path

Put the transport behind a small interface such as `subscribe(topic, handler)`. Start with polling, and replace it when measurements or requirements show that it is not enough.
