# The Lie Awareness Spectrum: Data and Materials

Data and materials for the article:

> Hamidavi, A. *The Lie Awareness Spectrum: A Proposed Taxonomy of Deception-Related Behaviour in Large Language Models, Illustrated by an Exploratory Case Series.* Submitted to *AI and Society*, November 2026. Preprint: Research Square, rs-10422338. The same materials are also deposited on the Open Science Framework: [osf.io/29nc6](https://osf.io/29nc6/).

## About the study

The article proposes a spectrum taxonomy of deception-related behaviour in large language models, ordered by the degree of apparent awareness a response displays about the deception it is involved in, and illustrates the taxonomy with an exploratory case series across three frontier models (GPT-5.4, Claude 4.6 Sonnet, and Gemini 3.1 Pro). This repository deposits the complete per-model transcripts, the three codebooks, the automated analysis pipeline, the extracted-feature and classified-response datasets, and the second-rater report.

## Contents

| Folder | Contents |
| --- | --- |
| `transcripts/` | The complete conversational transcripts for the three models (plain-text renderings of the archived PDFs in the OSF deposit). |
| `codebooks/` | The three per-model codebooks (plain-text renderings of the archived PDFs). |
| `code/` | The automated analysis pipeline notebook (.ipynb), including the `make_figures` code. |
| `data/` | The analysis datasets: classified responses, extracted features, responses with features, spectrum scores, and embeddings, and the statistical result tables (ANOVA, Fisher, Kruskal-Wallis, effect sizes, Cohen's d, regression, correlations, architecture and paradox analyses). |
| `results/` | The summary tables, the final summary (JSON), the analysis report (HTML), and the report readme from the OSF deposit. |
| `coding-data/` | The second-rater report (plain-text rendering of the archived inter-rater reliability report PDF). |

Figure images and raw embedding arrays (.npy) from the OSF deposit are omitted in this text deposit; the embedding values are present in the CSV tables, and every plotted value is in the data.

## Citation

Please cite the article. Citation metadata is provided in [CITATION.cff](CITATION.cff).

## Licences

Data, transcripts, and documentation are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0, see [LICENSE](LICENSE)). Code is released under the MIT licence (see [LICENSE-CODE](LICENSE-CODE)).

The transcripts are outputs of publicly available AI systems, generated for this study. They contain no personal data.

## Contact

Abbas Hamidavi
Department of Computer Engineering, Mashhad Branch, Islamic Azad University, Mashhad, Iran
ORCID: [0009-0001-7342-7844](https://orcid.org/0009-0001-7342-7844)
