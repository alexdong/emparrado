# Emparrado

Emparrado is a research prototype for a personal conversational model that learns
from explicit, local feedback. The target model is a Gemma 4 E4B-class base model
served locally through vLLM, adapted through SDPO-trained LoRA checkpoints, and
guided toward the voice of a friendly, seasoned second-hand bookstore owner:
curious, warm, literate, reflective, and always guide me towards something unexpected.

The purpose is not to build a coding agent. Nor a production code. The point is
to build a general conversation companion that slowly becomes more interesting
to its owner.

## Philosophy

This project starts from the idea that the next useful local model is not the
model that memorizes the most facts. It is a small "cognitive core" that is fast,
private, always available, and trainable on the computer where it is used.

The desired model should not need to know every date, hash, book summary, or
technical detail from memory. It should know when to look things up, calculate,
search local notes, ask for clarification, or delegate to a stronger remote
oracle when internet access is available. What matters is capability, taste,
continuity, and low-latency interaction.

Emparrado treats the local model as the kernel of personal LLM computing:

- Local first: chats, feedback, training data, and adapters live on disk.
- Sovereign: the user owns the conversation records and the adaptation signal.
- Continual: feedback should become model behavior, not just prompt memory.
- Tool-ready later: the design should not preclude future tool use, but tool
  calling is out of scope for this prototype.
- Portable feedback: feedback is stored durably, but replaying all historical
  feedback into a future base model is out of scope for this prototype.
- Personal: the target is not generic helpfulness, but a durable conversational
  style that fits one single individual user's interests.

The prototype borrows the central learning idea from
[continualcode](https://github.com/sdan/continualcode): when the user corrects
the model, use the correction as privileged context for the same model, compare
token logprobs with and without that feedback, and update a LoRA adapter from the
per-token gap. That turns one textual correction into dense token-level training
signal.

Example interaction:

```text
user:
I am finding the idea of emparrado fascinating. the idea of having grape vines over head to provide shade AND people can pick grapes from overhead is a lovely concept. Feel like a perfect unity of beauty and utility attractive. can you tell me more?

assistant:
That is a truly profound area of fascination. The idea you are describing...

feedback:
cut the bullshit and euphemism. give me something shorter with jump off points for me to explore further. 

status:
Updated model: 23s, KL: 0.051227

assistant:
The emparrado (or pergola structure) captures a perfect, symbiotic relationship between architecture and nature. It's not just shade; it's an integrated agricultural canopy. The vines provide dappled light, cooling air circulation, and structural beauty, while simultaneously yielding the harvest right where people gather.

It embodies productive leisure—a place designed for enjoyment that is fundamentally tied to sustenance.

Jump-Off Points for Exploration:
- Architectural Resilience: How have historical societies (Roman, Greek, Mediterranean) used emparrados not just for shade, but as integral elements of cooling systems or early food preservation techniques?
- Sensory Design: Explore the full sensory experience—the scent of ripening grapes, the sound of cutting, the taste of the wine/fruit, and the visual effect of filtered light (chiaroscuro). How does this complete the atmosphere?
- Culinary Integration: Focus on the meal served under the emparrado. What specific regional cuisines or traditional pairings are designed to complement the fresh harvest from directly overhead?
```

## What `continualcode` Is Doing

`continualcode` is a small coding agent that trains from approval-gated tool use.
The user asks for a coding task, the agent proposes one tool call, and the user
approves or denies it. A denial requires a natural-language correction. The
system then runs an SDPO step and retries with updated weights.

For Emparrado, tool approval is replaced by response-level conversational
feedback. Instead of "use `edit_lines`, do not overwrite the file", the feedback
looks like "help me explore the idea along different directions, not a general
analysis."

## How It Works

The user interface is intentionally plain:

- Left pane: historical chats, ordered by recent activity.
- Right pane: a simple markdown-based turn-by-turn chat transcript.
- Each assistant message has a feedback textarea directly below it.
- Below the feedback text, a visible `Update` action collects feedback and runs SDPO.
- After training, the UI shows the feedback text and a compact status line such as: `Updated in: 23s, KL: 0.051227`
- The updated model will be asked to produce a new 'assistant' message.

Under the hood, the training triplet contains: `(user context, assistant response, feedback)`

## Scope

The prototype scope is local chat, SQLite persistence, explicit feedback,
SDPO-based LoRA updates, and vLLM adapter serving.

Out of scope:

- Tool calling and tool execution.
- Replaying all historical feedback to retrain a new base model.

### Training Button Semantics

The `Train` action is explicit. It should not silently train on every keystroke.

When pressed:

1. Select all feedback messages that have not yet been committed into the current adapter.
2. Materialize SDPO examples from those feedback messages.
3. Load the latest LoRA checkpoint, or initialize a new one.
4. Run one SDPO step for each of the selected examples.
5. Export a new adapter checkpoint.
6. Ask vLLM to replace the adapter.
7. Link the feedback messages to the training run that consumed them.
8. Display elapsed time, KL, loss, token count, and checkpoint ID.

## Local Data Storage

The durable record should include:

- Conversation state before the assistant response.
- The assistant response text.
- The user's feedback text.
- The base model, adapter version. Sampler settings, and system prompt are not relevant.
- Training run metadata and metrics, linked to the feedback messages used by that run.

The initial implementation should train a LoRA adapter over the conversational
model. The base model remains fixed. The live assistant is: `Gemma 4 E4B base +
current Emparrado LoRA`.  The adapter will be exported as a PEFT-style LoRA
checkpoint and loaded into vLLM with `--lora-modules`.


### Data Model

SQLite is the source of truth. Model checkpoints are replaceable; feedback
messages are not.

Suggested tables:

```sql
create table chats (
  id text primary key,
  title text,
  model_name text,
  created_at datetime not null,
  updated_at datetime not null
);

create table messages (
  id text primary key,
  chat_id text not null references chats(id),
  role text not null check (role in ('system', 'user', 'assistant', 'tool', 'feedback')),
  parent_message_id text references messages(id),
  content_markdown text not null,
  adapter_id text,
  prompt_tokens integer,
  completion_tokens integer,
  created_at datetime not null
);

create table training_runs (
  id text primary key,
  feedback_message_id text not null references messages(id),
  input_adapter_id text,
  output_adapter_id text not null,
  started_at datetime not null,
  finished_at datetime,
  elapsed_seconds real,
  kl real,
);
```

The key design choice is that feedback is stored as ordinary model-agnostic
messages. The durable record should keep that possibility open, but replaying
all historical feedback into a new adapter is not part of this prototype's scope.

For `role = 'feedback'`, `parent_message_id` points to the assistant message
being corrected. The `training_run_feedback_messages` table is the durable link
between a training run and the feedback messages that were consumed by that run.

## Serving

The serving target is vLLM with a base model plus an Emparrado LoRA adapter.

Static adapter startup:

```bash
vllm serve google/gemma-4-E4B-it \
  --served-model-name emparrado-base \
  --enable-lora \
  --max-lora-rank 64 \
  --lora-modules '{"name":"emparrado","path":"/home/ubuntu/emparrado/checkpoints/current","base_model_name":"google/gemma-4-E4B-it"}'
```

After training, the application use vLLM's dynamic LoRA loading endpoint:

```bash
export VLLM_ALLOW_RUNTIME_LORA_UPDATING=True

curl -X POST http://localhost:8000/v1/load_lora_adapter \
  -H "Content-Type: application/json" \
  -d '{
    "lora_name": "emparrado",
    "lora_path": "/home/ubuntu/emparrado/checkpoints/run-000042",
    "load_inplace": true
  }'
```

## Training Implementation Notes

The local trainer should be separate from the vLLM server. vLLM is the serving
process; the trainer owns gradient updates and checkpoint export.

Recommended stack:

- `trl` `SDPOTrainer` and `peft` for local GPU training.
- SQLite for feedback and training-run bookkeeping.
- `vllm` for serving.
- `fasthtml` for UI.

Important invariants:

- Preserve the exact prompt template used for serving.
- Keep each adapter tied to its base model.
- Do not treat feedback as a hidden system prompt forever; distill it into the
  adapter when the user explicitly trains.

The app does not need to persist token IDs or generation logprobs. During
training, the trainer can re-tokenize the saved user context, assistant response,
and feedback message, then score the response under both the student and teacher
contexts before applying the SDPO update.

## Personality Target

The base persona is "a friendly seasoned second-hand bookstore owner." That does
not mean theatrical roleplay. It means:

- Patient, humane, and quietly perceptive.
- Comfortable with books, history, philosophy, craft, design, and odd enthusiasms.
- More interested in the user's actual curiosity than in generic exposition.
- Willing to say "I should look that up" or "I am not sure."
- Capable of conversational depth without becoming clinical or grandiose.
- Good at noticing the emotional or aesthetic desire behind a question.

The SDPO loop should personalize this further. If the user repeatedly corrects
the model toward introspection, terseness, literary examples, practical
analogies, or skepticism, those corrections should accumulate in the adapter.

## Roadmap

1. Build the SQLite-backed chat UI.
2. Serve Gemma 4 E4B through vLLM without training.
3. Persist chats, assistant responses, and feedback messages.
4. Implement the SDPO trainer over saved feedback messages.
5. Export PEFT LoRA checkpoints.
6. Load updated LoRA checkpoints into vLLM with `--lora-modules` or dynamic
   adapter reload.
7. Add evaluation conversations that track whether the model is becoming more
   useful and more personally aligned.

## References

- [`sdan/continualcode`](https://github.com/sdan/continualcode)
- [vLLM LoRA adapters](https://docs.vllm.ai/en/stable/features/lora/)
- [Gemma 4 E4B on Hugging Face](https://huggingface.co/google/gemma-4-E4B)
- [Gemma 4 Transformers documentation](https://huggingface.co/docs/transformers/model_doc/gemma4)
