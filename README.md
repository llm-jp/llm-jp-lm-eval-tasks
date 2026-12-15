# llm-jp-lm-eval-tasks

[lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) task definitions from the LLM-jp project.

> [!NOTE]
> For testing purposes only for now. Task names, prompts and settings may change, and scores are not official results.

## Tasks

| Dataset | Description | Questions | Task | Licence |
| --- | --- | --- | --- | --- |
| [JamC-QA](https://huggingface.co/datasets/sbintuitions/JamC-QA) | Multiple-choice questions on knowledge specific to Japan, such as culture, customs, geography, history and law | 2,309 | `llmjp_jamcqa` | CC BY-SA 4.0 |
| [JMMLU](https://github.com/nlp-waseda/JMMLU) | Japanese version of MMLU: multiple-choice questions over 53 subjects | 7,097 | `llmjp_jmmlu` | CC BY-SA 4.0 |
| [JEMHopQA](https://github.com/aiishii/JEMHopQA) | Multi-hop questions with short free-form answers, scored by character-level F1 | 120 | `llmjp_jemhopqa` | CC BY-SA 4.0 |
| [JGPQA](https://github.com/llm-jp/jgpqa) | Japanese version of GPQA: graduate-level multiple-choice science questions, in three subsets (diamond, main, extended) | 197 / 447 / 542 | `llmjp_jgpqa_diamond`, `llmjp_jgpqa_main`, `llmjp_jgpqa_extended` | CC BY 4.0 |

All tasks use the prompts and scoring of [llm-jp-eval](https://github.com/llm-jp/llm-jp-eval) v2.1.3.
The data is downloaded on first use.

## Usage

Tested with lm-evaluation-harness 0.4.13 (`pip install "lm_eval[api]"`).

```bash
git clone https://github.com/llm-jp/llm-jp-lm-eval-tasks

export OPENAI_API_KEY=...   # key of the endpoint
lm_eval --model local-chat-completions \
  --model_args model=MODEL,base_url=https://HOST/v1/chat/completions \
  --apply_chat_template \
  --include_path llm-jp-lm-eval-tasks/tasks \
  --tasks llmjp_jamcqa,llmjp_jmmlu,llmjp_jemhopqa,llmjp_jgpqa_diamond
```
