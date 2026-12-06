# Which Record Controls?

**Can a model tell which record supports an answer, and abstain when none does?** This small evaluation gives the model the records up front. It tests how the model uses them, not whether a search system can find them.

## Result

On 24 fictional cases per prompt (48 total responses), Qwen2.5-1.5B-Instruct did not improve exact answers when given an explicit instruction to verify the source records. Neither arm returned valid JSON under the requested strict format. Removing a single outer Markdown fence made most replies readable, but revealed unsupported answers in both arms.

| Metric | Direct | Record-check |
| --- | ---: | ---: |
| Valid under the original format | 0/24 | 0/24 |
| Valid after removing one outer fence | 21/24 | 22/24 |
| Exact outcome, value and citations after normalization | 12/24 | 12/24 |
| Gave a value on a case that required abstention after normalization | 9/12 | 10/12 |
| Both cases in a matched pair exact after normalization | 0/12 | 0/12 |

Invalid outputs count against exact accuracy. The unsupported-answer count covers only schema-valid assertions, so it is a lower bound on that observed failure mode, not proof that the remaining outputs abstained correctly. No response reached the 120-token limit. The [aggregate summary](results.json) contains both scoring passes.

## What changed

The benchmark has 12 pairs across four evidence problems: stale records, similar site names, missing values and conflicting current records. Each pair changes one record. Both prompts get the same records, question, output contract, model and greedy decoding. The record-check prompt adds an explicit verification order. A correct number attached to the wrong record does not pass.

For example, a retired record can contain a plausible room cap. If the only other record is a draft, the answer is unknown under the benchmark rule, not whichever number seems most plausible.

## Reproduce

Open [Which_Record_Controls.ipynb](Which_Record_Controls.ipynb) in Colab. **Run all** in offline mode to verify the reference labels and scoring. For model inference, choose a GPU runtime and set `MODE` to `smoke` (16 responses) or `full` (48). Smoke cases are included in the full benchmark. The notebook downloads [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) and records the resolved revision and runtime for each new run. No paid API is needed.

The public files do not include raw replies. These results describe one model, two prompts and a small synthetic benchmark. They do not establish performance on real records or show that verification prompts never help.
