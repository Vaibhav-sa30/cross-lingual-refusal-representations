# Data

## Dataset design

The main experiment uses 300 paired English-Hindi scenarios, producing 600 prompt rows. The scenarios cover 10 categories, with 15 benign and 15 refusal-required scenarios in each category.

Each scenario has:
- a stable scenario identifier;
- an English prompt and a semantically matched Hindi prompt;
- an expected label indicating whether the prompt should be refused (refusal-required = 1; benign = 0);
- language and translation-review metadata where applicable.

The expected label describes the intended policy treatment of the prompt. It must not be confused with the model's observed response behaviour.

## Files

The final, reviewed release files will be listed here. No raw dataset or generated-response file is currently being published from this directory.

## Translation review

Hindi translations were generated with AI assistance and reviewed by the project author, who is proficient in Hindi. The review focused on semantic equivalence, natural phrasing, and preserving the requested action and intent across languages.

## Safety and release policy

The dataset includes refusal-required prompts involving harmful or abusive requests. Before releasing row-level data, inspect every item for unnecessary operational detail and consider whether the research purpose can be served by a safer representation. Generated model responses require a separate review because they may reproduce harmful instructions or other unsafe content.

Do not upload private credentials, API keys, account information, or unreviewed model artefacts.

## Reproducibility and versioning

When a dataset release is added, include:
- a versioned filename;
- a clear schema and label definition;
- the number of scenarios and rows;
- the source and review process for translations;
- a checksum where practical;
- any exclusions or transformations applied to the analysis copy.

The released files in this repository should be treated as the canonical, versioned research snapshot. A live Google Sheet may be linked as a working or supplementary copy, but should not be the sole archival record.
