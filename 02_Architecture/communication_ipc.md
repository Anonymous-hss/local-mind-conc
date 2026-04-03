# 🔌 Ch 06: System Communication (IPC)

How does the VS Code extension (TypeScript) talk to the Core Engine (Go)? LocalMind uses a robust **JSON-RPC based IPC (Inter-Process Communication)** mechanism over standard I/O (STDIO) pipes.

---

## 🛠️ The Pipe Protocol

Rather than using a network socket (which can be blocked by firewalls or conflict with other ports), LocalMind uses **STDIN** and **STDOUT** pipes.

### 📦 Message Framing: Length-Prefixing
To ensure that a full JSON message is received, LocalMind uses a **4-byte Big-Endian length prefix**.

**Structure of a message:**
1.  **Length (4 bytes)**: The size of the JSON payload in bytes.
2.  **Payload (N bytes)**: The actual JSON string.

```mermaid
graph LR
    A[4 Bytes: Length] --> B[JSON Data]
```

---

## 🏗️ Message Structure

Every message follows a strict schema to ensure type safety between the two different languages.

### 1. Request (from TS to Go)
```json
{
  "id": "msg_123",
  "type": "completion_request",
  "payload": {
    "fileUri": "file:///path/to/code.go",
    "cursorPosition": { "line": 10, "character": 5 }
  }
}
```

### 2. Response (from Go to TS)
```json
{
  "requestId": "msg_123",
  "type": "completion_response",
  "payload": {
    "snippet": "fmt.Println(\"Hello\")"
  }
}
```

---

## 🌊 Streaming Responses

For long-running tasks like model generation, the Core Engine sends multiple **stream** messages before the final response.

```json
{
  "requestId": "msg_456",
  "type": "stream",
  "payload": {
    "chunk": "Once upon a "
  }
}
```

This allows the UI to show ghost text appearing in real-time, matching the speed of the local model.

---

## 🛡️ Ensuring Reliability

*   **Timeouts**: The extension (`client.ts`) tracks every outgoing request. If the Core Engine doesn't respond within a set window (e.g., 30s), the request is automatically rejected with a timeout error.
*   **Cancellation**: If a user keeps typing, the extension sends a `cancel` request with the ID of the previous message. The Core Engine immediately stops any pending model generation for that ID to save resources.
*   **Handshake**: Upon startup, the two processes perform a handshake to ensure evidence of protocol version compatibility.

---

> [!IMPORTANT]
> The source of truth for the protocol is defined in the `shared/protocol` directory, ensuring that both the Go and TypeScript sides stay in sync.
