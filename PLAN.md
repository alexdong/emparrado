# Plan

This plan breaks the README roadmap into implementation milestones. The intent
is to keep the first usable system small: local chat, durable feedback, explicit
training, and vLLM serving.

## Phase 0: vLLM Inference

- Add configuration for:
  - base model,
  - vLLM OpenAI-compatible endpoint,
  - text only; 
  - generation settings.
- Start Gemma 4 E4B through vLLM without training.

## Phase 1: SQLite Persistence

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

## Phase 2: Local Chat Skeleton

- Choose the app stack and package layout.
- Build a two-pane chat UI:
  - left pane for historical chats,
  - right pane for turn-by-turn markdown chat,
  - feedback textarea under each assistant response.
- Add basic chat creation, chat selection, and message rendering.
- Use a local vllm as the backend so the UI can be exercised before vLLM is
  wired in.
- Store assistant responses with the model and adapter identifiers used.
- Feedback's retry assistant response is basically in-context learning for this step.
- Wire into cloudflared so the website is available via https://explore.alexdong.com/

Done when: a user can create chats, send messages, see assistant responses, and
enter feedback under a specific assistant message.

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
