# AI interaction record

## 1. Separating inference sessions from chat conversations

### Prompt

> This is exactly where the state machine is missing. For a system with state like this, the state machine is central. A user creates an account, connects their devices, establishes connectivity between them, selects a model, and starts an inference session. Each inference session can then contain several different chat conversations. Why does this state machine keep getting left out?

### AI Response

In the first version of the chat workflow, the AI combined starting a conversation with creating an inference session. That made it unclear what should happen to the running model and its devices when the user opened a second chat.

### What Your Team Did With It

Haoyang applied the state model he had designed for the system. In the device-backed workflow, the user enrolls devices, checks that they are online and connected, selects a model, and then explicitly starts the inference session. That session owns the model and device configuration.

We gave each conversation its own ID and message history. Opening a new chat reuses the active session, so the user can change topics without restarting the model. Ending the session stops further inference, but earlier conversations stay available to read.

We then tested both boundaries. The [frontend test](web/src/test/pipeline-device.test.tsx) verifies that chat input stays disabled before a session starts. The [server test](server/test/pp-probe.test.ts) creates two chats in one session, ends it, and checks that a new session cannot append to a conversation from the old one.

## 2. Finding the origin of a public 502 during inference

### Prompt

> [Image 1] The model selection step is not clear enough: a user cannot tell which model is selected or what to do next. [Image 2] The site also just went down with a Cloudflare 502 during inference, so file upload is unavailable too. Why did the origin go down?

The screenshots showed the model selection step and a Cloudflare 502 page reporting an origin host error.

### AI Response

The assistant traced the request deadline through the inference stream reader. The upstream stream had aborted, a Node readline interface emitted an unhandled error, and the web process exited. Because its service unit was configured without automatic restart, the site stayed down. The assistant proposed consuming the response body directly, handling stream failure within the request, and enabling service restart on failure.

### What Your Team Did With It

The public error page alone did not establish the cause, so we used the origin service logs to distinguish a process exit from a proxy or DNS failure.

We kept the change to the [stream reader](server/src/inference-lines.ts) and added two [regression tests](server/test/inference-lines.test.ts). One covers a disconnection during a pending read. The other covers a late transport error that arrives after the provider's completion marker.

After restoring the service, we checked that the public registration-status endpoint returned HTTP 200. This confirmed that the web service had recovered, independently of the stream-reader tests.
