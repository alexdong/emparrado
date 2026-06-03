# Plan

This is a detailed implementation checklist for Emparrado. The plan assumes the
README remains the product contract: a local-first conversational prototype with
SQLite persistence, explicit response-level feedback, SDPO-trained LoRA
checkpoints, and vLLM serving.

Task format: every implementation item is written as a numbered checkbox so it
can be copied into issues or completed directly in this file.

## Phase 0 - Product Contract And Boundaries

1. [ ] Re-read the README and treat it as the initial source of truth for scope,
   constraints, terminology, and example behavior.
2. [ ] Record that Emparrado is a research prototype, not a production service
   and not a coding agent.
3. [ ] Preserve the target user experience: a plain local chat UI with durable
   feedback and explicit training.
4. [ ] Preserve the local-first constraint: chats, feedback, training metadata,
   and adapters must live on disk by default.
5. [ ] Keep tool calling out of scope for the initial prototype.
6. [ ] Keep replaying all historical feedback into a future base model out of
   scope for the initial prototype.
7. [ ] Treat the live assistant as `base model + current Emparrado LoRA`.
8. [ ] Treat the base model as fixed during normal feedback training.
9. [ ] Treat the LoRA adapter as the mutable personalization artifact.
10. [ ] Preserve feedback as durable data even if checkpoints are deleted or
    replaced.
11. [ ] Make training explicit through a user action, not automatic on textarea
    edits.
12. [ ] Preserve the README personality target as the first default system
    prompt: friendly, seasoned second-hand bookstore owner without theatrical
    roleplay.
13. [ ] Prefer short, debuggable prototype paths over broad abstractions until
    the full feedback-to-adapter loop works.
14. [ ] Create a simple `DONE.md` or changelog later only if this checklist
    becomes too large to review comfortably.

## Phase 1 - Repository Skeleton

15. [ ] Choose the first app stack and write the decision into the repo docs.
16. [ ] Use Python for the first implementation unless a concrete blocker is
    found.
17. [ ] Use `fasthtml` for the first UI pass, matching the README recommendation.
18. [ ] Use SQLite as the only durable application database.
19. [ ] Use `vllm` as the serving process and keep it separate from the app
    process.
20. [ ] Use a separate trainer module or process so gradient updates do not live
    inside request handlers.
21. [ ] Create a Python package directory, for example `emparrado/`.
22. [ ] Create an app entrypoint, for example `emparrado/app.py`.
23. [ ] Create a database module, for example `emparrado/db.py`.
24. [ ] Create a migrations or schema module, for example
    `emparrado/schema.py`.
25. [ ] Create a settings module, for example `emparrado/settings.py`.
26. [ ] Create a vLLM client module, for example `emparrado/vllm_client.py`.
27. [ ] Create a prompt rendering module, for example
    `emparrado/prompts.py`.
28. [ ] Create a feedback materialization module, for example
    `emparrado/examples.py`.
29. [ ] Create a training module or package, for example
    `emparrado/training/`.
30. [ ] Create an adapter management module, for example
    `emparrado/adapters.py`.
31. [ ] Create a tests directory with focused tests for schema, message ordering,
    feedback materialization, and adapter manifests.
32. [ ] Add a dependency file such as `pyproject.toml`.
33. [ ] Add a development command section to the README once commands exist.
34. [ ] Add `.gitignore` entries for SQLite databases, generated checkpoints,
    caches, virtualenvs, and local environment files.
35. [ ] Add a `data/` directory convention in docs, but do not commit private
    user data.
36. [ ] Add a `checkpoints/` directory convention in docs, but do not commit
    generated LoRA checkpoints.

## Phase 2 - Configuration And Runtime Layout

37. [ ] Define a single settings object loaded from environment variables and
    sensible local defaults.
38. [ ] Add `EMPARRADO_DB_PATH` for the SQLite database path.
39. [ ] Add `EMPARRADO_DATA_DIR` for local durable application data.
40. [ ] Add `EMPARRADO_CHECKPOINT_DIR` for generated adapter checkpoints.
41. [ ] Add `EMPARRADO_BASE_MODEL` for the base model identifier.
42. [ ] Add `EMPARRADO_SERVED_MODEL_NAME` for the model name sent to the vLLM
    OpenAI-compatible endpoint.
43. [ ] Add `EMPARRADO_VLLM_BASE_URL` for the vLLM API base URL.
44. [ ] Add `EMPARRADO_LORA_NAME` for the runtime LoRA adapter name.
45. [ ] Add generation settings for temperature, top-p, max tokens, and stop
    handling.
46. [ ] Add training settings for LoRA rank, LoRA alpha, learning rate, batch
    size, max sequence length, and device.
47. [ ] Add a boolean setting for allowing dynamic LoRA reload.
48. [ ] Add a setting for the default system prompt or a path to a prompt file.
49. [ ] Ensure runtime directories are created at application startup.
50. [ ] Ensure missing runtime directories fail with a clear error when they
    cannot be created.
51. [ ] Add structured logging with timestamps, level, module, and request or
    training-run identifiers where practical.
52. [ ] Avoid logging full private chat contents by default.
53. [ ] Add an explicit debug flag for verbose local development logs.

## Phase 3 - SQLite Schema

54. [ ] Implement schema initialization that can create a fresh database from
    nothing.
55. [ ] Add a `schema_migrations` table or equivalent version marker.
56. [ ] Create the `chats` table with `id`, `title`, `model_name`, `created_at`,
    and `updated_at`.
57. [ ] Add indexes for chat ordering by `updated_at`.
58. [ ] Create the `messages` table with `id`, `chat_id`, `role`,
    `parent_message_id`, `content_markdown`, `adapter_id`, token counts, and
    `created_at`.
59. [ ] Enforce valid message roles: `system`, `user`, `assistant`, `tool`, and
    `feedback`.
60. [ ] Enforce `messages.chat_id` as a foreign key to `chats.id`.
61. [ ] Enforce `messages.parent_message_id` as a nullable self-reference.
62. [ ] Add an index for messages by `chat_id, created_at`.
63. [ ] Add an index for feedback lookup by `role, parent_message_id`.
64. [ ] Create the `training_runs` table with run identifiers, adapter lineage,
    start and finish timestamps, status, metrics, and error text.
65. [ ] Use a `status` field for training runs such as `pending`, `running`,
    `succeeded`, and `failed`.
66. [ ] Add metric columns for elapsed seconds, KL, loss, response token count,
    and example count.
67. [ ] Create `training_run_feedback_messages` to link a training run to one or
    more feedback messages.
68. [ ] Enforce uniqueness so the same feedback message cannot be consumed twice
    by the same output adapter lineage.
69. [ ] Add a table or manifest record for adapters if the filesystem manifest
    alone is not enough.
70. [ ] Store adapter IDs as stable strings, not implicit paths.
71. [ ] Store the base model name associated with each chat and adapter.
72. [ ] Store assistant messages with the adapter ID used to generate them.
73. [ ] Store token counts when available, but allow nulls for early prototype
    calls.
74. [ ] Decide whether system prompts are stored as messages or only rendered at
    runtime, then document the decision.
75. [ ] Add schema tests that create an empty database and verify all tables and
    indexes exist.
76. [ ] Add schema tests for foreign-key behavior.
77. [ ] Add schema tests for valid and invalid message roles.
78. [ ] Add migration tests that applying initialization twice is safe.

## Phase 4 - Database Access Layer

79. [ ] Implement a connection helper that enables SQLite foreign keys.
80. [ ] Implement transaction helpers for multi-row operations.
81. [ ] Implement `create_chat(title, model_name)`.
82. [ ] Implement `list_chats()` ordered by most recent activity.
83. [ ] Implement `get_chat(chat_id)`.
84. [ ] Implement `update_chat_title(chat_id, title)`.
85. [ ] Implement `touch_chat(chat_id)` whenever a message is added.
86. [ ] Implement `add_message(chat_id, role, content_markdown, ...)`.
87. [ ] Implement `list_messages(chat_id)` in deterministic chronological order.
88. [ ] Implement `get_message(message_id)`.
89. [ ] Implement `add_feedback(chat_id, assistant_message_id, content_markdown)`.
90. [ ] Validate that feedback parent messages exist and have role `assistant`.
91. [ ] Validate that feedback messages belong to the same chat as the assistant
    message they correct.
92. [ ] Implement `list_feedback_for_message(assistant_message_id)`.
93. [ ] Implement `list_pending_feedback(current_adapter_id)`.
94. [ ] Define pending feedback as feedback not linked to a successful training
    run for the current adapter lineage.
95. [ ] Implement `create_training_run(input_adapter_id, output_adapter_id)`.
96. [ ] Implement `mark_training_run_running(run_id)`.
97. [ ] Implement `mark_training_run_succeeded(run_id, metrics)`.
98. [ ] Implement `mark_training_run_failed(run_id, error)`.
99. [ ] Implement `link_feedback_to_training_run(run_id, feedback_ids)`.
100. [ ] Make feedback linking and training-run status updates transactional.
101. [ ] Add tests for chat creation and listing.
102. [ ] Add tests for message ordering across user, assistant, and feedback
    roles.
103. [ ] Add tests that feedback under one assistant response does not attach to
    another.
104. [ ] Add tests that pending feedback excludes already-consumed feedback.
105. [ ] Add tests for rollback behavior when training-run linking fails.

## Phase 5 - Prompt Rendering And Conversation Context

106. [ ] Define the default system prompt from the README personality target.
107. [ ] Keep the system prompt plain and avoid theatrical bookstore roleplay.
108. [ ] Implement prompt rendering in one shared module used by serving and
    training.
109. [ ] Select the chat template required by the target Gemma model.
110. [ ] Add a test or fixture that snapshots the rendered prompt for a simple
    conversation.
111. [ ] Render conversation context from saved messages, excluding feedback
    messages during normal assistant generation.
112. [ ] Preserve chronological order when rendering user and assistant turns.
113. [ ] Decide whether previous assistant retries stay in context, then document
    and test the behavior.
114. [ ] Ensure feedback can be rendered as privileged teacher context during
    SDPO example construction.
115. [ ] Ensure the same assistant response text can be scored under both student
    context and feedback-conditioned teacher context.
116. [ ] Add truncation logic for long chats based on max sequence length.
117. [ ] Prefer dropping oldest turns before dropping the current user message or
    corrected assistant response.
118. [ ] Add tests for truncation boundaries.
119. [ ] Preserve markdown content exactly when storing and rendering messages.
120. [ ] Add a small prompt rendering CLI or debug command for inspecting context.

## Phase 6 - vLLM Serving

121. [ ] Write a documented command for starting vLLM with only the base model.
122. [ ] Write a documented command for starting vLLM with static LoRA enabled.
123. [ ] Document required vLLM environment variables, including runtime LoRA
    updating when dynamic reload is used.
124. [ ] Implement an OpenAI-compatible chat completions client for vLLM.
125. [ ] Send the configured served model name in requests.
126. [ ] Send configured generation settings in requests.
127. [ ] Capture response text from the vLLM response shape.
128. [ ] Capture prompt and completion token counts when vLLM returns them.
129. [ ] Add a timeout for vLLM requests.
130. [ ] Add useful error messages when vLLM is offline or returns malformed
    data.
131. [ ] Add a lightweight health check that confirms the vLLM endpoint is
    reachable.
132. [ ] Add a fake or stub vLLM client for UI and database tests.
133. [ ] Add tests for successful chat completion parsing.
134. [ ] Add tests for vLLM failure handling.
135. [ ] Add a manual smoke-test command that sends one prompt and prints the
    assistant response.
136. [ ] Store the adapter ID used for each assistant response.
137. [ ] Store the base model name used for each assistant response through the
    owning chat or message metadata.

## Phase 7 - Chat UI

138. [ ] Build the first page as the actual chat application, not a landing page.
139. [ ] Implement a two-pane layout with historical chats on the left and the
    active transcript on the right.
140. [ ] Keep the visual design plain, readable, and work-focused.
141. [ ] Show chats ordered by most recent activity.
142. [ ] Add a button to create a new chat.
143. [ ] Auto-create an initial chat when the database is empty.
144. [ ] Show the active chat title.
145. [ ] Allow selecting a historical chat.
146. [ ] Render user messages as markdown.
147. [ ] Render assistant messages as markdown.
148. [ ] Render feedback messages near the assistant message they correct.
149. [ ] Add a message composer at the bottom of the transcript.
150. [ ] Submit user messages without losing typed content on request failure.
151. [ ] Store the user message before requesting an assistant completion.
152. [ ] Request a completion from vLLM after the user message is stored.
153. [ ] Store the assistant response after vLLM returns.
154. [ ] Display a loading state while an assistant response is being generated.
155. [ ] Display a clear local error when generation fails.
156. [ ] Avoid discarding failed user messages when generation fails.
157. [ ] Add feedback textareas directly below assistant responses.
158. [ ] Keep one feedback textarea scoped to one assistant message.
159. [ ] Save feedback explicitly through a visible action.
160. [ ] Show saved feedback text after it is submitted.
161. [ ] Allow replacing unsaved feedback text before submission.
162. [ ] Decide whether saved feedback can be edited before training, then
    document and test the behavior.
163. [ ] Show assistant response metadata in a compact way during development:
    adapter ID, token counts, and timestamp.
164. [ ] Hide or de-emphasize noisy metadata later if it distracts from chatting.
165. [ ] Add responsive behavior for narrow screens.
166. [ ] Make sure long markdown blocks, code blocks, and URLs do not break the
    layout.
167. [ ] Add basic accessibility labels for chat selection, composer, feedback,
    and training actions.

## Phase 8 - Feedback And Train Button Semantics

168. [ ] Add a visible `Train` or `Update` action below saved feedback or in a
    stable toolbar.
169. [ ] Keep the action explicit; never train on every textarea keystroke.
170. [ ] Decide whether `Train` consumes all pending feedback globally or only
    feedback in the active chat.
171. [ ] Prefer the README behavior first: select all feedback messages not yet
    committed into the current adapter.
172. [ ] Show how many feedback messages will be consumed before training starts.
173. [ ] Disable the train action when there is no pending feedback.
174. [ ] Disable duplicate training starts while a run is active.
175. [ ] Create a training run row before invoking the trainer.
176. [ ] Mark the run as `running` when the trainer starts.
177. [ ] Mark the run as `succeeded` only after checkpoint export and adapter
    reload succeed.
178. [ ] Mark the run as `failed` with error text when materialization,
    training, export, or reload fails.
179. [ ] Link consumed feedback messages to the successful training run.
180. [ ] Avoid marking feedback as consumed when training fails before producing
    a usable adapter.
181. [ ] Display elapsed time after training.
182. [ ] Display KL after training.
183. [ ] Display loss after training.
184. [ ] Display response token count or trained token count after training.
185. [ ] Display output checkpoint ID after training.
186. [ ] After successful training, request a new assistant response using the
    updated adapter.
187. [ ] Store the retry assistant response as a normal assistant message.
188. [ ] Make it visually clear which assistant response was generated after the
    update.
189. [ ] Add tests for selecting pending feedback.
190. [ ] Add tests for failed training not consuming feedback.

## Phase 9 - Feedback-To-Example Materialization

191. [ ] Given a feedback message, load the parent assistant message.
192. [ ] Reject feedback whose parent message is missing.
193. [ ] Reject feedback whose parent message is not an assistant message.
194. [ ] Load the chat that owns the feedback message.
195. [ ] Reconstruct conversation context before the corrected assistant
    response.
196. [ ] Exclude the corrected assistant response from the student prompt prefix
    when scoring its completion tokens.
197. [ ] Include the corrected assistant response as the response whose tokens
    are scored.
198. [ ] Include feedback only in the teacher-conditioned context.
199. [ ] Preserve the exact feedback text as user-provided correction signal.
200. [ ] Preserve markdown in user context, assistant response, and feedback.
201. [ ] Include adapter lineage metadata in each materialized example.
202. [ ] Include base model metadata in each materialized example.
203. [ ] Include source message IDs in each materialized example for auditability.
204. [ ] Validate that the materialized example has at least one prior user
    message.
205. [ ] Validate that the assistant response being corrected is not empty.
206. [ ] Validate that the feedback text is not empty after trimming.
207. [ ] Validate that the feedback has not already been consumed by the current
    adapter lineage.
208. [ ] Add deterministic ordering for examples when multiple feedback messages
    are selected.
209. [ ] Add tests for a single-turn feedback example.
210. [ ] Add tests for a multi-turn feedback example.
211. [ ] Add tests for malformed parent references.
212. [ ] Add tests for already-consumed feedback.
213. [ ] Add a debug command that prints a materialized example without running
    training.

## Phase 10 - Local SDPO Trainer

214. [ ] Keep the trainer independent from vLLM serving.
215. [ ] Choose the initial trainer implementation path: `trl` SDPOTrainer if it
    fits the required feedback-conditioned scoring, otherwise a small custom
    SDPO loop.
216. [ ] Load the configured base model for training.
217. [ ] Load the latest input LoRA adapter if one exists.
218. [ ] Initialize a new LoRA adapter if no prior adapter exists.
219. [ ] Configure LoRA target modules appropriate for the Gemma architecture.
220. [ ] Configure LoRA rank, alpha, dropout, and dtype from settings.
221. [ ] Use the same tokenizer and chat template as serving.
222. [ ] Tokenize the student context plus assistant response.
223. [ ] Tokenize the teacher context plus assistant response.
224. [ ] Build masks so only assistant response tokens contribute to the SDPO
    objective.
225. [ ] Score the assistant response under the student context.
226. [ ] Score the same assistant response under the feedback-conditioned teacher
    context.
227. [ ] Compute per-token advantages from teacher logprob minus student logprob.
228. [ ] Apply the SDPO loss according to the chosen trainer implementation.
229. [ ] Track KL for the update.
230. [ ] Track loss for the update.
231. [ ] Track trained token count.
232. [ ] Run one SDPO step for each selected example in the first prototype.
233. [ ] Keep batching optional until the one-example path works.
234. [ ] Add gradient clipping if the training loop is custom.
235. [ ] Add deterministic seeds for repeatable local debugging where practical.
236. [ ] Save enough trainer metadata to explain what input adapter produced
    what output adapter.
237. [ ] Handle out-of-memory errors with a clear message and failed run status.
238. [ ] Add a tiny dry-run trainer mode for CI or CPU-only development.
239. [ ] Add unit tests around example-to-batch conversion.
240. [ ] Add unit tests around response-token masking.
241. [ ] Add a smoke test that runs the dry trainer on a toy example.
242. [ ] Document the GPU assumptions for real training.

## Phase 11 - Adapter Export, Manifest, And Reload

243. [ ] Define adapter IDs with a stable format such as `run-000001`.
244. [ ] Create a checkpoint directory for each successful training run.
245. [ ] Export PEFT LoRA checkpoints into the run checkpoint directory.
246. [ ] Write an adapter manifest containing adapter ID, base model, created
    time, source input adapter, training run ID, and path.
247. [ ] Maintain a `current` pointer or manifest for the active adapter.
248. [ ] Update the `current` pointer only after export completes.
249. [ ] Keep previous adapter checkpoints available for rollback during
    development.
250. [ ] Implement a function to resolve the current adapter path.
251. [ ] Implement a function to resolve an adapter ID to a path.
252. [ ] Validate that an adapter's base model matches the configured base model
    before loading it.
253. [ ] Implement static vLLM adapter startup documentation using
    `--lora-modules`.
254. [ ] Implement dynamic LoRA reload through `/v1/load_lora_adapter` when
    enabled.
255. [ ] Send `load_inplace: true` for the first dynamic reload path if vLLM
    supports it in the installed version.
256. [ ] Handle dynamic reload failure by leaving the prior adapter marked
    current.
257. [ ] Add a manual rollback command or documented procedure.
258. [ ] Add tests for adapter ID generation.
259. [ ] Add tests for current-manifest updates.
260. [ ] Add tests for base-model mismatch rejection.

## Phase 12 - End-To-End Application Flow

261. [ ] Start the app with an empty database and no adapter.
262. [ ] Create the first chat automatically or through the new-chat action.
263. [ ] Send a user message.
264. [ ] Store the user message.
265. [ ] Generate a base-model assistant response through vLLM.
266. [ ] Store the assistant response with base model and adapter metadata.
267. [ ] Enter feedback below that assistant response.
268. [ ] Store the feedback as a `feedback` role message linked to the assistant
    message.
269. [ ] Press `Train` or `Update`.
270. [ ] Materialize pending feedback into SDPO examples.
271. [ ] Train or dry-run train a LoRA adapter from those examples.
272. [ ] Export the output adapter.
273. [ ] Reload the output adapter into vLLM or document that restart is required
    for the first version.
274. [ ] Link feedback messages to the successful training run.
275. [ ] Display training status and metrics in the UI.
276. [ ] Generate a new assistant response with the updated adapter.
277. [ ] Store the new assistant response with the new adapter ID.
278. [ ] Restart the app and confirm chats, messages, feedback, and training
    metadata remain available.
279. [ ] Restart vLLM and confirm the current adapter can be loaded again.

## Phase 13 - Local HTTPS Exposure

280. [ ] Decide whether local HTTPS exposure is part of the first usable version
    or a follow-up after the local loop works.
281. [ ] Document the local app port.
282. [ ] Document the cloudflared tunnel command for
    `https://explore.alexdong.com/`.
283. [ ] Keep authentication and network exposure risks explicit in the README
    before exposing private chats outside localhost.
284. [ ] Ensure the app can bind to localhost for private local use.
285. [ ] Ensure the app can bind to the configured host and port for tunnel use.
286. [ ] Add a health route that cloudflared or a browser can check.
287. [ ] Add a note that this prototype stores private data locally and should
    not be exposed casually.

## Phase 14 - Verification

288. [ ] Add a fast test command for unit tests.
289. [ ] Add a slower smoke-test command for database plus fake vLLM flow.
290. [ ] Add a manual real-vLLM smoke test for one prompt.
291. [ ] Add a manual real-training smoke test for one feedback item.
292. [ ] Verify that a process restart preserves chats.
293. [ ] Verify that a process restart preserves feedback.
294. [ ] Verify that a process restart preserves training-run metadata.
295. [ ] Verify that pending feedback remains pending after failed training.
296. [ ] Verify that successful training consumes the selected feedback.
297. [ ] Verify that the same feedback is not consumed twice for the same adapter
    lineage.
298. [ ] Verify that the assistant response after training records the new
    adapter ID.
299. [ ] Verify that markdown rendering handles normal prose, lists, links, and
    code blocks.
300. [ ] Verify that long messages do not break the chat layout.
301. [ ] Verify that vLLM offline errors are visible and do not corrupt chat
    state.
302. [ ] Verify that dynamic adapter reload failure does not mark a failed
    checkpoint current.
303. [ ] Verify that the dry trainer works on machines without the target GPU.
304. [ ] Verify that the real trainer documentation states required hardware and
    expected memory constraints.

## Phase 15 - Documentation And Handoff Notes

305. [ ] Document how to install dependencies.
306. [ ] Document how to initialize the database.
307. [ ] Document how to start the app locally.
308. [ ] Document how to start vLLM with the base model.
309. [ ] Document how to start vLLM with the current LoRA adapter.
310. [ ] Document how to run tests.
311. [ ] Document how to run a dry training pass.
312. [ ] Document where chats and feedback are stored.
313. [ ] Document where checkpoints are stored.
314. [ ] Document how to inspect pending feedback.
315. [ ] Document how to inspect training runs.
316. [ ] Document how to roll back to a prior adapter during development.
317. [ ] Document current limitations: no tool calling, no production auth, no
    historical replay into a new base model.
318. [ ] Add a short "first successful loop" checklist to the README once the
    end-to-end path works.

## First Usable System Definition

319. [ ] A user can open the app and create or select a chat.
320. [ ] A user can send a message and receive an assistant response from local
    vLLM.
321. [ ] The app stores the chat, user message, assistant response, and adapter
    metadata in SQLite.
322. [ ] A user can enter feedback under a specific assistant response.
323. [ ] The app stores feedback as a durable `feedback` message linked to the
    corrected assistant message.
324. [ ] A user can press an explicit training action.
325. [ ] The app materializes pending feedback into deterministic SDPO examples.
326. [ ] The trainer creates a new LoRA checkpoint from the selected feedback.
327. [ ] The app records training metrics and consumed feedback links.
328. [ ] The app reloads or prepares the new adapter for vLLM.
329. [ ] The next assistant response uses the updated adapter.
330. [ ] Restarting the app does not lose chats, feedback, training metadata, or
    the current adapter pointer.
