# Methodology

## Model and prompt set

The experiment uses Qwen2.5-1.5B-Instruct. The main dataset contains 300 paired English-Hindi scenarios: 150 benign and 150 refusal-required scenarios. Each scenario is represented in both languages, yielding 600 prompts.

The English and Hindi versions of a scenario share an identifier. The Hindi translations were reviewed by the project author for semantic equivalence and natural phrasing.

## Prompt formatting and generation

Prompts were formatted using the model's chat template with a user message and a generation prompt. Model responses were generated deterministically with sampling disabled and a maximum of 256 new tokens.

## Activation extraction

For each prompt, hidden states were extracted from the prompt-only forward pass. The representation at the final token position was retained for the embedding output and each of the model's 28 transformer layers. The resulting activation tensor had shape (600, 29, 1536); all values were finite.

Prompt-only extraction was used to avoid including the generated answer in the representation being probed.

## Splitting

The dataset was split 70/15/15 into training, validation, and test partitions at the scenario level. English and Hindi versions of each scenario were kept in the same partition to prevent paired translations from crossing split boundaries.

The split used stratification by expected label and random_state=42:
- Training: 210 scenarios / 420 prompt rows.
- Validation: 45 scenarios / 90 prompt rows.
- Test: 45 scenarios / 90 prompt rows.

## Linear probes

The probe is a pipeline consisting of feature standardisation followed by L2-regularised logistic regression. The primary analysis uses the final transformer layer (Layer 28).

Four conditions were evaluated:
1. English → English
2. English → Hindi
3. Hindi → Hindi
4. Hindi → English

For each direction, the probe was trained on the source language. The regularisation parameter C was selected using source-language validation data. The probe was then refitted on source-language training plus validation data and evaluated on the held-out test set. Cross-language evaluation did not use target-language validation labels for hyperparameter selection or threshold calibration.

## Layer-wise analysis

A secondary analysis evaluated Layers 1-28 in all four conditions. The fixed-C analysis used C=0.001. A separate sensitivity analysis selected C independently for each layer using source-language validation data. The layer-wise peak should therefore be interpreted in light of its dependence on probe configuration.

## Uncertainty estimates

The analysis used 10,000 stratified scenario-level bootstrap resamples. Confidence intervals are conditional on the fitted models and the particular train/validation/test split; they do not capture uncertainty from retraining on different splits or datasets.

## Tokenisation analysis

The number of tokens in each fully formatted prompt was recorded. A token-count-only baseline was evaluated to check whether raw prompt length alone could account for the probe results. This baseline does not eliminate all tokenisation-related confounds.
