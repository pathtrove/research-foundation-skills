# Four kinds of executor: what to check after using one

For what each kind is and how it goes wrong, see §4 of the standing principles; this page covers only what to check after use. For the entry points available in the runtime environment, and their prices and rate limits, consult that environment’s calling documentation.

## Script

- Being right on the samples seen does not show that it is right on input not yet seen. Check the rule first: you can say why it holds for every input within the task’s scope, and a short, checkable rationale normally suffices. When the task is defined as counting distinct patient IDs, deduplicating on that field holds for IDs never seen before; when reading free text, a keyword or regular-expression match is only evidence, and the conclusion still depends on context. Then check the implementation: it really follows that rule.
- Input the rules do not cover must have a visible destination: list codes outside the code table and unmatched records separately as unknown.
- For a premise whose failure would still yield a result that looks valid, check it whenever the input allows; when the check fails, identify the affected records or tasks and do not adopt the corresponding results. For a critical premise that the input cannot settle, such as what a field means, consult the source or specification first; mark it unresolved if it still cannot be confirmed.

## System One model

- It gives no reasons, so a single wrong judgment cannot be diagnosed from the output, and accuracy varies by task and by model. Validate a new use on representative labeled samples first; support a critical judgment with other evidence.
- Check that the options cover every case: when “none of these” or “the material does not say” is not listed, those cases end up mixed into the other options.
- Check that the material sent was complete: the response does not show that it was truncated or missing a part.
- Check extracted values against the source text: the marked position can be correct while the value is not the one wanted, especially when the text holds several similar values.
- Set the threshold by the task’s goal, do not share thresholds across models, and revalidate after changing the model; when downstream work will read the output as a probability, also check its calibration.

## LLM (single call)

- The caller assembles the material and sets the parameters that matter to the task. A successful call does not mean a usable result: the response may carry an empty answer, one truncated by a limit, a requested parameter that did not take effect, or a model different from the requested one, and still look like a normal result. So check every final answer for completeness and usability, and check the finish reason, model identifier, and usage that the response exposes against the interface documentation; mark any requested configuration that the response cannot confirm as unverified. Set empty and truncated results aside, and merge them into the result set only after they are handled.
- When the interface supports prefix caching, put fixed content (instructions, criteria, shared material) before per-item content; check cache hits against the statistics the interface reports.

## Agent (harness)

A sub-agent is this kind of executor inside the current harness.

- Every tool-call turn and every compaction adds latency and a chance of failure.
- “I found everything” and “it is done” must match the places it actually checked and the artifacts it delivered; for the rest, follow the verification section of `/delegating`.

## Reading images

Before reading images through a new model or calling path, run a trial with an image whose answer you know and that tests the detail the task needs. This applies to direct calls and harnesses alike: some paths convert an image to text or shrink it, and the model still answers without an error.

## Comparing two paths

Total token count is not cost: cache reads, uncached input, and output differ in unit price and latency. To compare two available paths, use the same set of representative tasks and the same quality standard; record uncached input, cache reads and writes, output, total latency, and invalid results for each, and compare them at each path’s actual pricing. Measure latency with the dependent turns and the concurrency actually used. Savings count only when quality is comparable. When a comparable free path exists, run the trial directly (§3 of the standing principles).

## Batches

Start with a small representative batch and check answer quality, the share of empty and truncated answers, and latency; then set batch size and concurrency.
