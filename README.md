# Cross-Lingual Refusal Representations

A representation-level investigation of whether refusal-related information transfers across English and Hindi in Qwen2.5-1.5B-Instruct.

> **Project status:** Initial research artifact. The main experiment and analysis are complete; the repository is being prepared for public inspection. The computational notebook, derived result files, and any shareable dataset release will be added after final review.

## Research question

Can a linear probe trained to distinguish benign from refusal-required prompts in one language recover the same distinction from the model's internal representations in another language?

This is a narrow question about **linear decodability and cross-language transfer**. It does not, by itself, establish that the model understands a request, applies a safety policy, or uses the decoded feature causally when generating a response.

## Experiment at a glance

- **Model:** [Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct)
- **Languages:** English and Hindi
- **Dataset:** 300 semantically paired scenarios, producing 600 prompts
- **Categories:** 10, with 15 benign and 15 refusal-required scenarios per category
- **Representations:** Final prompt-token hidden states from the embedding output and all 28 transformer layers
- **Primary probe:** StandardScaler followed by L2-regularised logistic regression
- **Primary layer:** Layer 28
- **Split:** Scenario-level 70/15/15 train/validation/test split, keeping paired translations together
- **Cross-language evaluation:** Zero-shot with respect to target-language labels; hyperparameters selected on source-language validation data

## Main findings

At Layer 28, the probe achieved the following test balanced accuracies:

| Condition | Balanced accuracy | ROC-AUC |
|---|---:|---:|
| English → English | 0.9773 | 1.0000 |
| English → Hindi | 0.5227 | 0.9150 |
| Hindi → Hindi | 0.9121 | 0.9802 |
| Hindi → English | 0.9545 | 0.9921 |

The cross-language results are asymmetric. The English-trained probe has a high ROC-AUC on Hindi but very low balanced accuracy at the transferred decision threshold. Its confusion matrix shows that it predicts almost all Hindi test examples as benign. The Hindi-trained probe transfers much more successfully to English in this experiment.

A secondary layer-wise analysis using a fixed regularisation parameter found an English-to-Hindi balanced-accuracy peak of approximately 0.956 at Layer 14. This result is sensitive to the regularisation procedure and should be interpreted as exploratory rather than as a definitive best layer.

The generated responses also exposed a major behavioural limitation: most Hindi outputs were annotated as incoherent or irrelevant. This makes it difficult to interpret the representation results as evidence of effective Hindi safety behaviour.

## Repository map

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── README.md
├── data/
│   └── README.md
├── results/
│   └── README.md
├── docs/
│   ├── methodology.md
│   ├── experimental-decisions.md
│   └── limitations.md
└── src/
    └── README.md
```

The notebook and machine-readable outputs are being added as they are checked for portability and consistency with the published analysis. The directory READMEs explain what belongs in each location.

## Reproducibility

The original experiment was run in Kaggle using a GPU environment. The final computational notebook will document the environment, model loading, dataset preparation, activation extraction, probe training, evaluation, and analysis.

The intended reproduction path is:

1. Obtain the released dataset files described in [data/README.md](data/README.md).
2. Open the documented notebook in Kaggle or a compatible GPU environment.
3. Install the dependencies listed in [requirements.txt](requirements.txt).
4. Configure the dataset and output paths for the runtime.
5. Run the notebook cells in order.

Some steps, particularly activation extraction and generation, require substantial compute. Existing aggregate results will be provided separately so readers can inspect the findings without rerunning the full experiment.

## Scope and interpretation

This experiment studies one relatively small instruction-tuned model and one language pair. It is not a broad evaluation of Indic-language safety, nor evidence that all multilingual models behave similarly. A probe's ability to decode a label is not proof that the model itself represents that label in a human-interpretable way or relies on it during generation.

See [docs/limitations.md](docs/limitations.md) for the main caveats and [docs/methodology.md](docs/methodology.md) for the experimental procedure.

## Research write-up

The accompanying Substack article presents the motivation, analysis, and interpretation in a narrative format. This repository is intended to serve as the inspectable computational record.

## Citation

If you use this work, please cite or link to this repository:

**Cross-Lingual Refusal Representations: A representation-level investigation of multilingual language model safety.** GitHub repository, maintained by Vaibhav Satish.

## License

A repository license has not yet been selected. Until one is added, do not assume that the code or data is licensed for reuse.