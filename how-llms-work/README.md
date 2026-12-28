# How LLMs Work

How large language models are created, trained and used, in the order it happens, and what separates training from inference.

Open `index.html` in a browser, or view it live: https://build-things-that-break-things.github.io/from-enter-to-pixels/how-llms-work/

## How it's organised

Every model goes through the same **seven stages**:

1. Data: collect and clean the text
2. Tokens: turn text into numbers
3. Design: build an empty network
4. Pre-training: learn by guessing the next token
5. Post-training: become an assistant
6. Test and ship: evaluate, shrink, deploy
7. Inference: answer your question

The weights only change in stages 4 and 5. Stage colours (`--s1`…`--s7`) are the same in every view.

## Views

Add `#overview`, `#inside`, `#side`, `#lab`, `#sampling`, `#concepts`, `#compare`, `#open` or `#deep` to the URL to open a view directly.

- **High level:** the seven stages in plain language, plus **"Why does it do that?"**: pick an oddity (made-up facts, miscounted letters, forgetting a long chat…) to see which stage causes it.
- **Interview** group:
  - **Inside:** one forward pass, from tokens to the next-token prediction. Click a token to see where its attention goes.
  - **Side by side:** five questions (what goes in, is computed, comes out, changes, costs) for three groups: *Training vs inference* · *Ways of training* (pre-training, SFT, preference training, RL) · *Ways to customise* (prompting, RAG, tools, LoRA).
  - **Tiny model:** a real 81-weight model trained live in the browser. Train it, fine-tune it, or only generate, and watch which counters move.
  - **Sampling:** temperature, top-k and top-p sliders on one next-token choice.
  - **Concepts:** 34 terms in plain sentences.
  - **Compare:** a table per group, plus a rule of thumb.
  - **Open or closed?:** what you really get when a model is called "open", in four parts. *How open?* (five levels against the seven stages) · *Who runs it?* (your machine, a rented server, a provider) · *Compare* (eight questions, plus real models and their licences) · *What if…?* (six cases, such as a retired model or a licence with conditions).
- **Deep internals:** 16 topics.
  - *The model:* BPE merges · attention (Q, K, V) · where 8 billion parameters sit · mixture of experts.
  - *Training:* one step in detail · memory compared with inference · thousands of GPUs · scaling laws · RLHF and DPO · LoRA.
  - *Inference:* prefill, decode and the KV cache · the cost of long contexts · quantisation · continuous batching · speculative decoding · the agent loop.

## Controls

Same as the other projects: group picker, arrow keys (steps, then the next group), Pause animation (space bar), and a looping Auto-advance.

## What's real and what's illustrative

- **Real:** the tiny model (softmax over a 9×9 weight table, full-batch gradient descent on cross-entropy) and the BPE merges are calculated in the page.
- **Published figures:** Llama 3 / 3.1, Chinchilla, DeepSeek-V3, InstructGPT, LoRA and speculative decoding, linked in the page footer and checked in December 2026. Parameter counts and memory sizes are worked out from the published dimensions.
- **Open or closed?:** licences, definitions, the EU guidelines, retirement rules and the two studies were read at the source on 28 December 2026 and are linked in the page footer. The advice on cost, privacy and upkeep is general knowledge. This part ages fastest.
- **Illustrative:** token numbers, attention shares and the probabilities in Inside and Sampling.

## Structure of `index.html`

- `STAGES`: the seven stages, each with a `plain` block for High level. `WHY`: the oddities.
- `PHASES`, `ITEMS`, `GROUPS`: Side by side. Each item has `actors` (the lanes) and `ph[phaseId]`: `s`, the sequence (`[from, to, label]`, or `[lane, "=", note]` for a note), and `t`, the text.
- `COMPARE` and `CMP`: compare-table rows and values. `CONCEPTS`: the glossary, `[term, meaning, stage]`.
- `INSIDE`, `ATT`, `NEXT`: the forward pass. `LAB`, `trainStep()`, `lossOf()`: the tiny model. `SAMPLE`, `CAND`, `dist()`: sampling.
- `LEVELS`, `PLACES`, `OCMP` and `WHATIF`: the four parts of Open or closed?. `MODELS` and `CHECKED` hold the real models, their licences and the check date: update them together, along with the date in the footer.
- `DG`, `DEEPT` and `DGRAPH`: the deep groups, topics and diagrams.
- Shared helpers (`Flow`, `seqDiagram`, `drawGraph`, `cycler`) are copied from the other projects. `seqDiagram` takes an optional lane width here.

## Adding a deep topic

Add an entry to `DEEPT[group]` with `title`, `stage`, `sum`, `text`, `facts`, `say` and a `kind`:
- `"graph"`: `g` (a `DGRAPH` id) and `m` (messages routed along the links)
- `"seq"`: `actors` and `rows`, in the same format as Side by side
- `"bars"`: `legend`, `unit` and `bars` (`[name, [segments], total, note]`)
- `"table"`: `cols` and `rows`
