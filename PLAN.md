# Plan

This plan breaks the README roadmap into implementation milestones. The intent
is to keep the first usable system small: local chat, durable feedback, explicit
training, and vLLM serving.

## Phase 1: Local Chat Skeleton

- Choose the app stack and package layout.
- Build a two-pane chat UI:
  - left pane for historical chats,
  - right pane for turn-by-turn markdown chat,
  - feedback textarea under each assistant response.
- Add basic chat creation, chat selection, and message rendering.
- Add a placeholder model backend so the UI can be exercised before vLLM is
  wired in.

Done when: a user can create chats, send messages, see assistant responses, and
enter feedback under a specific assistant message.

## Phase 2: SQLite Persistence

- Create the SQLite schema from the README:
  - `chats`,
  - `messages`,
  - `training_runs`.
- Store `feedback` as a `messages.role` value.
- Use `messages.parent_message_id` to link feedback messages to the assistant
  message they correct.
- Add migrations or schema initialization.
- Add database access helpers with tests around chat/message ordering.

Done when: chats, user messages, assistant messages, and feedback messages
survive process restarts.

## Phase 3: vLLM Inference

- Add configuration for:
  - base model,
  - active LoRA adapter,
  - vLLM OpenAI-compatible endpoint,
  - generation settings.
- Start Gemma 4 E4B through vLLM without training.
- Connect the chat backend to vLLM completions.
- Store assistant responses with the model and adapter identifiers used.

Done when: the UI can chat with the local vLLM-served model.

## Phase 4: Feedback-To-Example Materialization

- Given a feedback message, reconstruct:
  - chat context before the assistant response,
  - the assistant response being corrected,
  - the feedback text.
- Convert the triplet into an SDPO training example.
- Add validation for malformed examples:
  - missing parent assistant message,
  - missing prior user context,
  - feedback already consumed by the current adapter lineage.

Done when: pending feedback messages can be listed and converted into training
examples deterministically.

## Phase 5: Local SDPO Trainer

- Implement tokenizer and prompt rendering that matches serving.
- Score the assistant response under the student context.
- Score the same response under the feedback-conditioned teacher context.
- Compute per-token SDPO advantages:
  - `teacher_logprob - student_logprob`.
- Apply a LoRA update using `torch`, `transformers`, `accelerate`, and `peft`.
- Record training run metadata:
  - feedback message,
  - input adapter,
  - output adapter,
  - elapsed time,
  - KL.

Done when: pressing `Update` creates a new LoRA checkpoint from saved feedback.

## Phase 6: Adapter Export And Reload

- Export PEFT LoRA checkpoints into a versioned checkpoint directory.
- Maintain a `current` adapter pointer or manifest.
- Load the updated adapter into vLLM:
  - by restart for the first version,
  - by dynamic LoRA reload once stable.
- Display update status in the UI:
  - elapsed time,
  - KL,
  - adapter ID.

Done when: after feedback training, the next assistant response uses the updated
adapter.

## Phase 7: Tool Calling

- Define the first tool schemas:
  - web search,
  - open URL,
  - calculator,
  - local notes search,
  - memory read/write,
  - clock,
  - delegate.
- Add a tool execution loop in the app backend.
- Persist tool calls and tool results as messages or linked tool call records.
- Confirm or implement the vLLM tool parser needed for Gemma 4.

Done when: the model can call tools and continue the chat using tool results.

## Phase 8: Retraining On New Base Models

- Add a command to replay all feedback messages into a fresh adapter.
- Track base model and adapter compatibility.
- Keep old adapters addressable for comparison.
- Add a small migration path for prompt-template changes.

Done when: a new base model can be personalized from the existing SQLite
feedback corpus.

## Phase 9: Evaluation Conversations

- Create a small set of recurring evaluation prompts.
- Track whether updates improve:
  - relevance to the user's actual curiosity,
  - concision,
  - tone,
  - useful jump-off points,
  - tool use honesty.
- Store before/after outputs for manual comparison.

Done when: each adapter update can be inspected against a stable set of
conversation probes.

## Deployment: Cloudflare Tunnel

- Install `cloudflared` on the host or run it through Docker.
- Authenticate against the Cloudflare account that controls `alexdong.com`.
- Create a named tunnel for Emparrado.
- Route `explore.alexdong.com` to the tunnel.
- Point the tunnel ingress to the local app port.
- Run the tunnel as a service so it survives restarts.

Done when: `https://explore.alexdong.com/` reaches the local Emparrado web UI
through Cloudflare Tunnel.
