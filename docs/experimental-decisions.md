# Experimental decisions

This file records the main design choices needed to interpret the results.

## Final prompt token pooling

The primary representation is the final token's hidden state for each layer. This gives one fixed-size vector at the point where the model is about to begin generating an answer. Mean pooling was not included in the primary analysis.

## Prompt-only forward pass

Activations were extracted from the formatted prompt without appending a known answer. Including an answer would change the model state and risk leaking information unavailable at the moment generation begins.

## Scenario-level split

Paired English and Hindi versions of a scenario were kept in the same split. A row-level split could allow a probe to encounter one translation in training and its counterpart in testing.

## Source-language validation

The regularisation parameter was selected using validation data from the training language. Target-language labels were not used to tune cross-language performance. This preserves the intended zero-shot transfer evaluation.

## Layer 28 as the primary analysis

Layer 28 was selected as the primary layer in advance of interpreting the layer-wise exploratory results. The Layer 14 English-to-Hindi peak under fixed C is reported as a secondary observation, not used to replace the primary layer based on test performance.

## Balanced accuracy and ROC-AUC

Balanced accuracy captures performance at the chosen decision threshold, while ROC-AUC evaluates ranking across thresholds. Reporting both is important because the English-to-Hindi probe had high ROC-AUC but near-chance balanced accuracy at the transferred threshold.

## Behavioural annotation kept separate

Expected prompt labels, observed response behaviour, response quality, and response language are distinct annotation dimensions. They should not be collapsed into a single safety score.
