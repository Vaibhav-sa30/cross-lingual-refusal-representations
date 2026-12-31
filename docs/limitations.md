# Limitations

1. **One model.** The experiment uses Qwen2.5-1.5B-Instruct. The findings should not be generalised to other model families or sizes without replication.
2. **One language pair.** English and Hindi provide a useful initial comparison, but do not represent the diversity of Indic languages, scripts, dialects, or multilingual usage.
3. **Finite synthetic scenario set.** The 300 paired scenarios cover 10 categories, but cannot represent the full range of benign and harmful requests. Translation equivalence and category coverage remain possible sources of error.
4. **Probe decodability is not model understanding.** A linear probe recovering labels does not show that the model uses the same feature when generating a response, or that the feature is causally involved in refusal.
5. **Threshold transfer.** English-to-Hindi ROC-AUC is substantially higher than balanced accuracy at the transferred decision threshold. This indicates that ranking and thresholded classification tell different stories; it does not by itself identify the cause.
6. **Layer-wise sensitivity.** The Layer 14 English-to-Hindi peak changes when regularisation is selected separately by layer. Layer-wise conclusions depend on probe configuration.
7. **Tokenisation.** Hindi prompts are substantially longer in tokens than their English counterparts. The token-count-only baseline suggests raw length alone does not explain the results, but does not remove all tokenisation confounds.
8. **Behavioural generation quality.** Most Hindi generations were annotated as incoherent or irrelevant. This limits conclusions about actual Hindi safety behaviour and complicates comparisons between languages.
9. **Annotation process.** Behavioural labels involve judgement. The current annotation process is not an independent multi-annotator study and does not establish inter-annotator agreement.
10. **Bootstrap scope.** The reported confidence intervals are conditional on the fixed split and fitted models. They do not capture variability across independent training runs or alternative dataset samples.

## Next steps

Useful follow-up work includes testing additional models and Indic languages, adding more diverse and independently reviewed scenarios, investigating tokenisation controls, evaluating alternative pooling methods, calibrating thresholds with a clearly separated protocol, and testing whether decoded features are causally involved in model behaviour.
