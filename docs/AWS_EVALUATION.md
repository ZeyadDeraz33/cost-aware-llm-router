# AWS Experiments and Results

Here we compare our baseline router with the proposed cost-aware router.

## Dataset

We used 1,500 questions:
- 900 training questions
- 300 validation questions
- 300 test questions

We kept the test set separate while choosing the router settings.

## Approaches

**Always Small:** Sends every question to Qwen 0.5B.

**Always Large:** Sends every question to Qwen 3B.

**Baseline:** Uses TF-IDF and Logistic Regression to choose a model.

**Proposed:** Uses expected accuracy improvement and extra inference latency to choose a model. We selected `lambda = 0.14` on the validation set.

## Results on 300 test questions

| Approach | Accuracy | Correct answers | Recorded inference latency | Large model usage |
|---|---:|---:|---:|---:|
| Always Small | 46.00% | 138 | 0.469 s | 0% |
| Always Large | 84.00% | 252 | 1.377 s | 100% |
| Baseline | 50.67% | 152 | 0.489 s | 10.67% |
| Proposed | **78.67%** | **236** | **0.823 s** | **77%** |

## What the results mean

Our proposed router answered **84 more questions correctly** than the baseline. That is a **28 percentage point** improvement in accuracy.

The proposed router also had about **40.2% lower recorded inference latency** than Always Large. However, it was **slower than the baseline**.

So our main improvement was accuracy while avoiding the need to always use the large model.

## What we measured on AWS

| Router | Router decision time |
|---|---:|
| Baseline | 0.675 ms |
| Proposed | 2.481 ms |

These two numbers were measured on AWS.

**Important difference:** The accuracy and inference latency comparison uses previously recorded model results, replayed during our AWS experiments. It is **not** a fresh end-to-end test of both Qwen models on AWS.

We also did not calculate the real AWS dollar cost for each question. We used inference latency as a cost-related measure.

## Limits

The results come from our test dataset, so they may change with other question types. The proposed router chooses the large model more often than the baseline, which explains part of the accuracy and latency trade-off.

We still need to upload the experiment scripts and output files to GitHub so other people can check the steps.
