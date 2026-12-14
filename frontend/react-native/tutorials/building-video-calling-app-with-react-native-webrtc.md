---
title: "Building Real-Time Video Calling in React Native with WebRTC"
description: "Build a production-grade one-to-one video calling feature in React Native with react-native-webrtc, a Node.js signaling server, TURN relay fallback, and a resilient call state machine."
category: "frontend"
technology: "react-native"
difficulty: "advanced"
type: "tutorial"
locale: "en"
---

# Building Real-Time Video Calling in React Native with WebRTC

## Summary

This tutorial walks through building a working one-to-one video call inside a React Native application. You will wire up native media capture with `react-native-webrtc`, stand up a small WebSocket signaling server, negotiate an SDP offer/answer exchange with ICE trickling, and wrap the whole thing in a call state machine that survives permission denials, network handoffs, and app backgrounding. The end result is a call screen with a local preview, a remote stream, mute/camera toggles, and clean teardown that releases the camera when the call ends.

## Target Audience

- React Native developers who have shipped at least one production app and are comfortable with hooks, refs, and native build configuration.
- Frontend and mobile engineers adding real-time communication to an existing product (support desks, telehealth, remote assistance, social features).
- Backend developers who need to understand why a signaling service exists and what it must guarantee.

## Prerequisites

- Solid React Native experience, including native dependency installation on both iOS and Android.
- Working knowledge of TypeScript and asynchronous JavaScript (promises, event emitters, cleanup in `useEffect`).
- Node.js 18 or newer for the signaling server, plus a local or hosted TURN service.
- Two physical devices for testing. Simulators emulate a camera poorly and one simulator cannot produce two independent camera feeds.
- A basic understanding of what a socket connection is and how HTTPS/WSS differs from plain HTTP.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Explain what WebRTC gives you out of the box and which responsibilities remain yours.
- Configure iOS and Android camera and microphone permissions correctly for a call experience.
- Build a minimal signaling server that authenticates room membership and relays offers, answers, and ICE candidates.
- Implement a `RTCPeerConnection` lifecycle in React Native that handles glare, ICE restarts, and relay fallback.
- Model call state explicitly so the UI never renders an impossible combination of streams and buttons.
- Tear down media tracks and peer connections deterministically so the camera indicator turns off after a call.

## Context and Motivation

Video calling looks like a solved problem until you build one. The browser and mobile APIs handle encryption, jitter buffering, and codec negotiation, but they deliberately stop at the network boundary: WebRTC has no concept of "call this person". Someone has to deliver session descriptions to the right peer, authorize who may join, and keep the conversation alive when a phone moves from Wi-Fi to cellular.

That gap is where most implementations fail. Teams ship a demo where two tabs connect on the same laptop, then discover that calls drop silently on 4G, that the camera light stays on after hanging up, or that a second incoming call throws the UI into an unrecoverable state. On mobile the pressure is higher than on the web: the operating system can suspend your JavaScript thread, revoke audio focus for a phone call, or rotate the device in the middle of negotiation.

This tutorial treats the call as a distributed system with a small but real protocol. You will own the signaling contract, the state machine, and the teardown path — the three areas that separate a demo from a feature you can put in front of paying users.

## Core Content

### What WebRTC Actually Provides

WebRTC is a set of browser and platform APIs plus a bundle of network protocols. The useful mental model is that it gives you four things and asks you for a fifth.

- **Media capture and processing**: access to cameras and microphones, with echo cancellation, noise suppression, and automatic gain control applied by the platform.
- **Secure transport**: DTLS for key exchange and SRTP for encrypted media, mandatory rather than optional. Media is always encrypted.
- **Adaptive delivery**: congestion control, jitter buffering, and simulcast or scalable video coding depending on how you configure the sender.
- **NAT traversal**: ICE gathers candidate addresses and probes them to find a working path between two peers, using STUN to discover public addresses and TURN to relay when direct paths fail.

The fifth thing, the one you build, is **signaling**: the out-of-band channel that tells each side what the other side's session description and network candidates are, and on what terms the call is allowed to exist.

A common misconception is that a WebRTC call needs a media server. For one-to-one calls it usually does not. Media flows directly between peers, and your server only brokers the introduction. You do need a TURN relay because roughly one in five real-world network pairs cannot connect directly, but that relay forwards encrypted packets it cannot read and is far cheaper than transcoding infrastructure.

### The Signaling Contract You Must Design

Because signaling is unspecified, every implementation invents a small protocol. Design it deliberately, because the client state machine mirrors it.

A workable contract for one-to-one calls has five phases:

1. **Presence**: a caller asks the server whether a callee is online and idle. The server answers with capability or a busy signal.
2. **Invite**: the caller sends an offer-bearing invite. The server authorizes the pair and forwards it. The callee now has an incoming-call UI to act on.
3. **Negotiation**: the callee accepts, creates an answer, and both sides trickle ICE candidates as they are gathered. Each candidate is a small message, so negotiation converges in a second or two on a good network.
4. **Active session**: only renegotiation traffic and lifecycle signals (hold, mute state changes if you surface them, network change) flow through the server. Media never does.
5. **Termination**: either side sends a hangup. The server broadcasts it, invalidates the room, and both clients tear down.

Two contractual details are easy to miss and expensive to retrofit. First, the server should assign a monotonically increasing session identifier per call so late messages from a previous call cannot pollute a new one. Second, the invite must include an expiry, because an unanswered offer that arrives forty seconds late creates a call the callee cannot meaningfully accept — the caller's ICE credentials will already be stale.

Also decide early whether the server or the caller picks who offers. Having exactly one designated offerer per session removes the glare case where both sides send offers simultaneously and both connections collapse. A simple rule — the caller offers, the callee answers, and renegotiation always originates from the caller — is sufficient for one-to-one and dramatically simplifies the state machine.

### End-to-End Architecture

The diagram below shows the four components and which traffic crosses which boundary. Only the signaling path touches your backend; media uses the peer path, falling back to the relay.

```text
+----------------+         wss (signaling)         +---------------------+
|  Caller app    | <-----------------------------> |  Signaling service  |
|  RN + WebRTC   |                                 |  Node.js + ws       |
+-------+--------+                                 +----------+----------+
        |                                                     |
        |  peer media path (SRTP, encrypted)                  |
        |                                                     |
        |            +--------------------------+             |
        +----------> |  Direct path (host/srflx)| <-----------+
        |            +--------------------------+             |
        |                                                     |
        |            +--------------------------+             |
        +----------> |  TURN relay (fallback)   | <-----------+
                     +--------------------------+      (callee app)
```

Three practical consequences follow from that shape:

- The signaling service is stateless enough to scale horizontally, but it needs a shared store for room membership if you run more than one instance.
- The TURN server is the only component that sees sustained bandwidth. Size it for the fraction of calls that cannot connect directly, not for all of them.
- Your app must be able to function briefly with a dead signaling socket, because a call that has already negotiated keeps working even if the WebSocket drops. Treat the socket as a control plane, not as the media path.

### Media Capture and Permission Gates

Call quality problems are frequently capture problems. Decide the constraints before the user taps call, not after the first black frame appears.

- Request `audio: true` with explicit processing flags so the platform keeps echo cancellation on. Disabling it to "improve fidelity" usually produces unusable calls on speakerphone.
- Request video at a sane resolution for a phone screen. `1280x720` at 30 fps is generous for one-to-one; `640x480` at 24 fps on low-end Android is often the better default.
- Ask for `facingMode: "user"` explicitly and store the toggle state, because some Android devices default to the rear camera.
- Request permissions through the platform API before touching `getUserMedia`. On iOS the camera prompt is asynchronous and blocking; on Android 13 and later the runtime permission is separate from the manifest declaration.

Permission denial is a first-class state, not an error toast. If the microphone is denied, you can still offer a receive-only call. If the camera is denied, you may continue audio-only. Encode those downgrades in your state machine rather than throwing the user back to a home screen.

### ICE, STUN, and Why You Still Need TURN

ICE gathers candidate addresses in three flavors. Host candidates are local IPs. Server-reflexive candidates are public addresses learned from a STUN server. Relay candidates are addresses on a TURN server that forwards packets on your behalf.

Connectivity checks then probe candidate pairs in priority order, and the first pair that works wins. In practice:

- Two devices on the same Wi-Fi network connect over host candidates with no external help.
- A phone on cellular and a laptop at home usually connect over server-reflexive candidates, provided at least one side is not behind symmetric NAT.
- Symmetric NAT, carrier-grade NAT, and restrictive corporate firewalls block direct paths. Those calls need relay candidates.

Configure at least two STUN servers and at least one TURN server with both UDP and TCP transports. The TCP transport matters on networks that block UDP entirely, which is common in hotels and some enterprise networks. A TURN credential delivered by the signaling service at call setup is better than a static credential baked into the app, because static credentials end up in decompiled bundles and get abused.

Watch the gather time. On a poor network, waiting for every candidate can add several seconds before the first frame. Prefer trickling candidates as they arrive and letting the connection succeed on the first working pair, rather than blocking on `icegatheringstate === "complete"`.

### A Finite State Machine for Call Sessions

Screens driven by boolean flags produce impossible states: `isCalling && isConnected && hasRemoteStream` all true at once, with a hangup button that does nothing. Replace the flags with an explicit machine.

The states below cover the useful cases without inventing fictional ones. Each transition is triggered by a signaling message, an ICE event, or a user action.

```text
idle
  | start call / incoming invite
  v
permission_pending
  | granted                        | denied
  v                                v
connecting                      failed
  | ice connected                  | ice failed / timeout
  v                                v
connected  <--- reconnecting ---  failed
  | hangup / remote hangup
  v
ended  ---> idle
```

Two rules make this machine worth the ceremony. First, every state has a defined set of legal inputs; anything else is logged and ignored, which is exactly what you want when a late ICE candidate arrives after hangup. Second, `ended` is terminal for a given session identifier, so the UI cannot resurrect a dead call when a stale message lands.

Keep the machine pure: a reducer function from `(state, event)` to `state`, with side effects performed outside it. That makes the transition table unit-testable without a device, which is the only realistic way to test call behavior in CI.

### Lifecycle, Interruptions, and Network Changes

Mobile calls are interrupted constantly, and each interruption has a different correct response.

- **App backgrounded**: iOS suspends JavaScript shortly after backgrounding. A call that must survive backgrounding needs CallKit (or a connection service on Android) plus push notifications to wake the app. Silently losing the call is better than crashing, so pause the preview and let the audio session continue if your platform allows it.
- **Interruption by a phone call or voice assistant**: the audio session is deactivated. Listen for the session interruption event, show a paused state, and resume capture when the interruption ends.
- **Network change**: listen for connectivity transitions. When the path changes, an ICE restart is the cheapest recovery. Restart gathering, send the new offer, and keep the same peer connection.
- **Foreground return after suspension**: verify the peer connection is still in `connected` state. If it is not, attempt one reconnection cycle with ICE restart before declaring failure.

Timeouts are not optional. A caller who offers and hears nothing should give up after roughly thirty seconds. A callee with an unanswered incoming call should stop ringing on the same schedule. Without explicit timers you inherit whatever the operating system does, which is usually to leave the UI in a ringing state indefinitely.

### Scaling Beyond One-to-One with an SFU

The peer-to-peer mesh described here scales to two participants and no further. With four participants a mesh requires six upload streams, which a mobile radio cannot sustain.

When you need group calls, insert a Selective Forwarding Unit. Every client then maintains one peer connection to the SFU, and the SFU forwards selected streams without re-encoding. Your signaling contract barely changes: the server becomes responsible for tracking who is in the room and telling each client which tracks to subscribe to. The client-side change is that you renegotiate with the SFU rather than with a single peer.

The migration is easier if you keep two properties from day one: the state machine treats remote media as a set of tracks rather than a single stream, and the signaling messages are addressed to a session rather than to a person.

## Code Examples

### Project Setup and Native Dependencies

The library ships native code, so a rebuild is required after installation. Expo users need a development build; Expo Go cannot load arbitrary native modules.

```bash
npm install react-native-webrtc
npx pod-install
```

Confirm the native module resolves before writing call code. A one-line sanity check in the app entry point saves an hour of debugging a silently undefined object.

```typescript
import { mediaDevices } from 'react-native-webrtc';

export async function assertWebRTCReady(): Promise<boolean> {
  if (!mediaDevices || typeof mediaDevices.getUserMedia !== 'function') {
    console.warn('WebRTC native module is unavailable. Rebuild the app.');
    return false;
  }
  const devices = await mediaDevices.enumerateDevices();
  return devices.some((device) => device.kind === 'videoinput');
}
```

### iOS and Android Permission Configuration

iOS requires usage descriptions or the call fails at the permission prompt with no useful error. Add both keys, and keep the text specific enough to pass review.

```xml
<key>NSCameraUsageDescription</key>
<string>Camera access is required for video calls.</string>
<key>NSMicrophoneUsageDescription</key>
<string>Microphone access is required for voice and video calls.</string>
```

Android requires manifest declarations plus runtime requests. The manifest covers the install-time surface; the runtime request is what the user actually sees.

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

Request them through the platform API and branch on partial grants. The function below returns a capability object rather than a boolean, because audio-only is a valid degraded call.

```typescript
import { PermissionsAndroid, Platform } from 'react-native';

type Capabilities = { canSendAudio: boolean; canSendVideo: boolean };

export async function requestCallCapabilities(): Promise<Capabilities> {
  if (Platform.OS === 'ios') {
    const { mediaDevices } = require('react-native-webrtc');
    const stream = await mediaDevices.getUserMedia({ audio: true, video: true });
    const hasVideo = stream.getVideoTracks().length > 0;
    stream.getTracks().forEach((track: { stop: () => void }) => track.stop());
    return { canSendAudio: true, canSendVideo: hasVideo };
  }

  const result = await PermissionsAndroid.requestMultiple([
    PermissionsAndroid.PERMISSIONS.CAMERA,
    PermissionsAndroid.PERMISSIONS.RECORD_AUDIO,
  ]);

  return {
    canSendAudio: result[PermissionsAndroid.PERMISSIONS.RECORD_AUDIO] === 'granted',
    canSendVideo: result[PermissionsAndroid.PERMISSIONS.CAMERA] === 'granted',
  };
}
```

### Signaling Server with Room Membership

The server below does three things: it authenticates the socket, it enforces that at most two participants join a call, and it relays opaque payloads within that call. It deliberately does not parse SDP; treating session descriptions as opaque blobs keeps the server small and avoids coupling it to codec changes.

```typescript
import { WebSocketServer, WebSocket } from 'ws';
import { randomUUID } from 'node:crypto';

type Client = { socket: WebSocket; userId: string; callId?: string };

const clients = new Map<string, Client>();
const calls = new Map<string, Set<string>>();

export function startSignalingServer(port: number) {
  const wss = new WebSocketServer({ port });

  wss.on('connection', (socket, request) => {
    const userId = new URL(request.url ?? '/', 'http://localhost').searchParams.get('user');
    if (!userId) {
      socket.close(4401, 'missing user');
      return;
    }

    clients.set(userId, { socket, userId });

    socket.on('message', (raw) => {
      let message: { type: string; callId?: string; to?: string; payload?: unknown };
      try {
        message = JSON.parse(raw.toString());
      } catch {
        socket.send(JSON.stringify({ type: 'error', reason: 'malformed' }));
        return;
      }

      const client = clients.get(userId);
      if (!client) return;

      if (message.type === 'call:invite') {
        if (!message.callId || !message.to) return;
        const members = calls.get(message.callId) ?? new Set<string>();
        if (members.size >= 2) {
          socket.send(JSON.stringify({ type: 'call:busy', callId: message.callId }));
          return;
        }
        members.add(userId);
        members.add(message.to);
        calls.set(message.callId, members);
        client.callId = message.callId;
        relay(message.to, { ...message, from: userId, callId: message.callId });
        return;
      }

      if (message.type === 'call:signal') {
        const members = message.callId ? calls.get(message.callId) : undefined;
        if (!members || !members.has(userId)) {
          socket.send(JSON.stringify({ type: 'error', reason: 'not a member' }));
          return;
        }
        const target = message.to ?? [...members].find((member) => member !== userId);
        if (target) relay(target, { ...message, from: userId });
        return;
      }

      if (message.type === 'call:hangup' && message.callId) {
        const members = calls.get(message.callId);
        members?.forEach((member) => {
          relay(member, { type: 'call:hangup', callId: message.callId, from: userId });
          clients.get(member)!.callId = undefined;
        });
        calls.delete(message.callId);
      }
    });

    socket.on('close', () => {
      clients.delete(userId);
      const callId = calls.size ? [...calls.entries()].find(([, set]) => set.has(userId))?.[0] : undefined;
      if (callId) {
        calls.get(callId)?.forEach((member) => {
          if (member !== userId) {
            relay(member, { type: 'call:hangup', callId, reason: 'peer_disconnected' });
            clients.get(member)!.callId = undefined;
          }
        });
        calls.delete(callId);
      }
    });
  });

  function relay(to: string, message: Record<string, unknown>) {
    const target = clients.get(to);
    if (target && target.socket.readyState === WebSocket.OPEN) {
      target.socket.send(JSON.stringify(message));
    }
  }
}
```

The important properties here are authorization before relay, a hard membership cap, and a close handler that converts a dropped socket into a clean hangup for the other participant. In production, add token verification at handshake time and a heartbeat ping, because mobile networks leave half-open sockets behind.

### The Call Manager Module

This module owns the peer connection, the local stream, and the signaling socket. It exposes a small surface: start, answer, toggle mute, toggle camera, hang up. Everything it emits is an event the UI reducer can consume.

```typescript
import {
  RTCPeerConnection,
  RTCIceCandidate,
  RTCSessionDescription,
  mediaDevices,
  MediaStream,
} from 'react-native-webrtc';

export type CallEvent =
  | { type: 'connected' }
  | { type: 'remote-stream'; stream: MediaStream }
  | { type: 'failed'; reason: string }
  | { type: 'ended' };

const ICE_SERVERS = [
  { urls: 'stun:stun.l.google.com:19302' },
  { urls: 'stun:stun1.l.google.com:19302' },
  { urls: 'turn:turn.example.com:3478?transport=udp', username: 'temp', credential: 'temp' },
  { urls: 'turn:turn.example.com:3478?transport=tcp', username: 'temp', credential: 'temp' },
];

export class CallManager {
  private peer?: RTCPeerConnection;
  private localStream?: MediaStream;
  private socket?: WebSocket;
  private pendingCandidates: RTCIceCandidate[] = [];

  constructor(private readonly emit: (event: CallEvent) => void) {}

  async prepareMedia(withVideo: boolean): Promise<MediaStream> {
    this.localStream = await mediaDevices.getUserMedia({
      audio: { echoCancellation: true, noiseSuppression: true, autoGainControl: true },
      video: withVideo ? { width: 1280, height: 720, frameRate: 30, facingMode: 'user' } : false,
    });
    return this.localStream;
  }

  private createPeer(socket: WebSocket, callId: string): RTCPeerConnection {
    const peer = new RTCPeerConnection({ iceServers: ICE_SERVERS, iceCandidatePoolSize: 2 });

    peer.onicecandidate = (event) => {
      if (event.candidate) {
        socket.send(
          JSON.stringify({
            type: 'call:signal',
            callId,
            payload: { kind: 'candidate', candidate: event.candidate.toJSON() },
          }),
        );
      }
    };

    peer.onconnectionstatechange = () => {
      if (peer.connectionState === 'connected') this.emit({ type: 'connected' });
      if (peer.connectionState === 'failed') this.emit({ type: 'failed', reason: 'ice_failed' });
      if (peer.connectionState === 'closed') this.emit({ type: 'ended' });
    };

    peer.ontrack = (event) => {
      const stream = event.streams[0] ?? new MediaStream([event.track]);
      this.emit({ type: 'remote-stream', stream });
    };

    this.localStream?.getTracks().forEach((track) => peer.addTrack(track, this.localStream!));
    this.peer = peer;
    return peer;
  }
}
```

Two details in that snippet carry most of the reliability. Track attachment happens before the offer is created, so the session description advertises the correct media directions. And candidates are projected with `toJSON()` before serialization, because the raw candidate object contains native handles that do not survive a JSON round trip.

Negotiation itself is a short function, but the offerer/answerer split must be respected.

```typescript
export async function placeCall(
  manager: CallManager,
  socket: WebSocket,
  calleeId: string,
): Promise<string> {
  const callId = `${Date.now()}-${Math.random().toString(36).slice(2, 8)}`;
  const peer = (manager as unknown as { createPeer: Function }).createPeer(socket, callId);
  const offer = await peer.createOffer({});
  await peer.setLocalDescription(offer);
  socket.send(
    JSON.stringify({
      type: 'call:invite',
      callId,
      to: calleeId,
      payload: { kind: 'offer', sdp: offer.sdp, type: offer.type },
    }),
  );
  return callId;
}

export async function acceptCall(
  peer: RTCPeerConnection,
  socket: WebSocket,
  callId: string,
  offerSdp: string,
): Promise<void> {
  await peer.setRemoteDescription(new RTCSessionDescription({ type: 'offer', sdp: offerSdp }));
  const answer = await peer.createAnswer({});
  await peer.setLocalDescription(answer);
  socket.send(
    JSON.stringify({
      type: 'call:signal',
      callId,
      payload: { kind: 'answer', sdp: answer.sdp, type: answer.type },
    }),
  );
}
```

Candidates that arrive before the remote description is set will throw if applied immediately. Buffer them and flush after `setRemoteDescription` resolves; this is the single most common cause of calls that connect on a fast network and fail on a slow one.

```typescript
export async function flushCandidates(
  peer: RTCPeerConnection,
  queue: RTCIceCandidate[],
): Promise<void> {
  for (const candidate of queue.splice(0)) {
    try {
      await peer.addIceCandidate(candidate);
    } catch (error) {
      console.warn('Dropping stale ICE candidate', error);
    }
  }
}
```

### The In-Call Screen

The screen renders from state alone. No component decides whether a stream exists; it receives a stream or it does not.

```typescript
import React, { useEffect, useReducer, useRef } from 'react';
import { View, Text, Pressable, StyleSheet } from 'react-native';
import { RTCView, MediaStream } from 'react-native-webrtc';

type State =
  | { phase: 'idle' }
  | { phase: 'permission' }
  | { phase: 'connecting' }
  | { phase: 'connected'; remote: MediaStream }
  | { phase: 'failed'; reason: string }
  | { phase: 'ended' };

type Action =
  | { type: 'permission' }
  | { type: 'connecting' }
  | { type: 'connected'; remote: MediaStream }
  | { type: 'failed'; reason: string }
  | { type: 'ended' };

function reducer(state: State, action: Action): State {
  if (state.phase === 'ended') return state;
  switch (action.type) {
    case 'permission':
      return state.phase === 'idle' ? { phase: 'permission' } : state;
    case 'connecting':
      return state.phase === 'permission' ? { phase: 'connecting' } : state;
    case 'connected':
      return state.phase === 'connecting' || state.phase === 'failed'
        ? { phase: 'connected', remote: action.remote }
        : state;
    case 'failed':
      return { phase: 'failed', reason: action.reason };
    case 'ended':
      return { phase: 'ended' };
    default:
      return state;
  }
}

export function CallScreen({ local, hangup }: { local: MediaStream; hangup: () => void }) {
  const [state, dispatch] = useReducer(reducer, { phase: 'idle' });
  const localStream = useRef(local);

  useEffect(() => {
    if (localStream.current && state.phase === 'idle') dispatch({ type: 'permission' });
  }, [state.phase]);

  const status = {
    idle: 'Preparing camera',
    permission: 'Granting permissions',
    connecting: 'Connecting',
    connected: 'In call',
    failed: `Call failed: ${'reason' in state ? state.reason : ''}`,
    ended: 'Call ended',
  }[state.phase];

  return (
    <View style={styles.root}>
      {state.phase === 'connected' ? (
        <RTCView streamURL={state.remote.toURL()} style={styles.remote} objectFit="cover" />
      ) : (
        <View style={styles.placeholder}>
          <Text style={styles.status}>{status}</Text>
        </View>
      )}
      <RTCView
        streamURL={localStream.current.toURL()}
        style={styles.local}
        objectFit="cover"
        mirror
        zOrder={1}
      />
      <Pressable style={styles.hangup} onPress={hangup} accessibilityLabel="End call">
        <Text style={styles.hangupText}>End</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  root: { flex: 1, backgroundColor: '#0F172A' },
  remote: { flex: 1 },
  placeholder: { flex: 1, alignItems: 'center', justifyContent: 'center' },
  status: { color: '#E2E8F0', fontSize: 16 },
  local: { position: 'absolute', top: 48, right: 16, width: 120, height: 160, borderRadius: 12 },
  hangup: { position: 'absolute', bottom: 40, alignSelf: 'center', backgroundColor: '#DC2626', paddingHorizontal: 28, paddingVertical: 14, borderRadius: 999 },
  hangupText: { color: '#FFFFFF', fontWeight: '600' },
});
```

Allow the reducer to accept `connected` from `failed` on purpose: a call that fails ICE on one path often succeeds after an ICE restart, and forcing the UI to restart from `idle` throws away a recoverable session. Terminality lives on `ended` only.

### Teardown and Resource Cleanup

Cleanup is where camera indicators get stuck. Every track must be stopped, the peer connection closed, and references cleared, in that order, exactly once.

```typescript
export function terminateCall(
  peer: RTCPeerConnection | undefined,
  localStream: MediaStream | undefined,
  socket: WebSocket | undefined,
  callId: string | undefined,
): void {
  localStream?.getTracks().forEach((track) => {
    track.stop();
    track.enabled = false;
  });

  if (peer) {
    peer.getSenders().forEach((sender) => {
      if (sender.track) sender.track.stop();
    });
    peer.onicecandidate = null;
    peer.ontrack = null;
    peer.onconnectionstatechange = null;
    peer.close();
  }

  if (socket && socket.readyState === WebSocket.OPEN && callId) {
    socket.send(JSON.stringify({ type: 'call:hangup', callId }));
  }
}
```

Call it from three places and nowhere else: the hangup handler, the remote hangup message, and the screen unmount effect. Calling it twice is harmless because track stopping is idempotent and sender iteration on a closed peer connection returns empty, but calling it zero times leaves the microphone live, which users notice immediately.

## Key Insights

- **Signaling is your protocol, so specify it in writing.** A short document listing message types, the offerer rule, session identifiers, and invite expiry prevents most of the bugs this feature class produces. Treating it as an implementation detail means each client grows a slightly different interpretation.
- **Buffer ICE candidates until the remote description exists.** Applying a candidate too early throws on Android and silently fails on iOS, and the symptom — calls failing on slow networks only — is easy to misdiagnose as a server problem.
- **Configure TURN with both UDP and TCP on day one.** Without relay candidates, a meaningful percentage of production calls never connect, and the failure is invisible in your own office network testing.
- **Model call state as a machine, not as booleans.** Flags multiply into impossible combinations and make hangup logic depend on render order. A reducer with ignored illegal transitions is both safer and testable without a device.
- **Half-open sockets are normal on mobile.** Add heartbeats and treat socket close as an implicit hangup, or the other participant waits on a silent call indefinitely.
- **Always stop media tracks in teardown.** Closing the peer connection does not release the camera on every platform. Enumerate the local stream's tracks and stop each one explicitly.
- **Do not put long-lived TURN credentials in the app bundle.** Have the signaling service issue short-lived credentials at call setup so a leaked build cannot be used as a free relay by third parties.
- **Test on two real devices across two networks.** Emulators and a single Wi-Fi network exercise only the easiest path in the entire candidate matrix and will hide every relay, firewall, and lifecycle bug you actually shipped.

## Next Steps

- Add push notifications and CallKit or Android connection services so calls can ring and survive backgrounding.
- Add an ICE restart policy that reacts to network change events instead of waiting for connection failure.
- Introduce an SFU (Mediasoup, Janus, or LiveKit) when group calls become a requirement, keeping the signaling contract and state machine intact.
- Layer screen sharing by adding a video track from a capture source and renegotiating with the same peer connection.
- Cross-reference the React Native security cheatsheet for certificate pinning and secure storage of session tokens, and the platform engineering syllabus for structuring this code as a reusable module across apps.

## Conclusion

You now have a complete one-to-one calling path: native capture gated by correct permissions, a signaling service that authorizes and relays without touching media, a peer connection with ICE trickling and relay fallback, an explicit state machine the UI renders from, and a teardown routine that actually releases the hardware.

The remaining work is operational rather than conceptual. Instrument connection failure reasons, track relay usage as a cost and quality signal, and test the candidate matrix deliberately. Teams that treat video calling as a feature to be measured — not a demo to be declared done — are the ones whose calls connect on the first try when the user is on hotel Wi-Fi with a phone that just took an incoming call.
