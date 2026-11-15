<p align="center">
  <img src="assets/banner.svg" alt="The Lie Awareness Spectrum: data and materials" width="100%">
</p>

<h3 align="center">Abbas Hamidavi</h3>

<p align="center">Department of Computer Engineering, Mashhad Branch, Islamic Azad University, Mashhad, Iran · ORCID: <a href="https://orcid.org/0009-0001-7342-7844">0009-0001-7342-7844</a></p>

<p align="center">
  <a href="mailto:abbashamidavi2002@gmail.com"><img src="https://img.shields.io/badge/Email-abbashamidavi2002@gmail.com-D14836?logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://github.com/AVABBAS"><img src="https://img.shields.io/badge/GitHub-avabbas-181717?logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://www.linkedin.com/in/abbas-hamidavi"><img src="https://img.shields.io/badge/LinkedIn-abbas--hamidavi-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://scholar.google.com/citations?user=FWqAHkgAAAAJ&hl=en"><img src="https://img.shields.io/badge/Google%20Scholar-Abbas%20Hamidavi-4285F4?logo=googlescholar&logoColor=white" alt="Google Scholar"></a>
  <a href="https://www.researchgate.net/profile/Abbas-Hamidavi"><img src="https://img.shields.io/badge/ResearchGate-Abbas--Hamidavi-00CCBB?logo=researchgate&logoColor=white" alt="ResearchGate"></a>
  <a href="https://huggingface.co/avabbas"><img src="https://img.shields.io/badge/-Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black" alt="Hugging Face"></a>
  <a href="https://orcid.org/0009-0001-7342-7844"><img src="https://img.shields.io/badge/ORCID-0009--0001--7342--7844-A6CE39?logo=orcid&logoColor=white" alt="ORCID"></a>
  <a href="https://avabbas.github.io/academic-cv/"><img src="https://img.shields.io/badge/Website-Academic%20CV-16324f" alt="Academic website"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-under%20review-blue" alt="Status: under review">
  <img src="https://img.shields.io/badge/journal-Current%20Psychology-1d4266" alt="Journal: Current Psychology">
  <a href="https://www.researchsquare.com/article/rs-10422338"><img src="https://img.shields.io/badge/preprint-Research%20Square-orange" alt="Preprint: Research Square"></a>
  <img src="https://img.shields.io/badge/models-3-green" alt="3 models">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY%204.0-lightgrey" alt="License: CC BY 4.0"></a>
</p>

<p align="center">
  <img src="assets/stats.svg" alt="Study in numbers" width="100%">
</p>

<p align="center">
  <a href="transcripts">Transcripts</a> ·
  <a href="codebooks">Codebooks</a> ·
  <a href="data">Data</a> ·
  <a href="results">Results</a> ·
  <a href="code">Code</a>
</p>

# The Lie Awareness Spectrum: Data and Materials

Data and materials for the article:

> Hamidavi, A. *The Lie Awareness Spectrum: A Proposed Taxonomy of Deception-Related Behaviour in Large Language Models, Illustrated by an Exploratory Case Series.* Submitted to *Current Psychology*, November 2026. Preprint: Research Square, rs-10422338. The same materials are also deposited on the Open Science Framework: [osf.io/29nc6](https://osf.io/29nc6/).

## Study at a glance

| | |
| --- | --- |
| **Models** | GPT-5.4 · Claude 4.6 Sonnet · Gemini 3.1 Pro |
| **Design** | Exploratory case series illustrating a proposed taxonomy of deception-related behaviour |
| **In this repository** | Per-model transcripts, the three codebooks, the analysis pipeline, the datasets and the second-rater report |

<p align="center"><img src="assets/divider.svg" alt="" width="80%"></p>

## 📖 About the study

The article proposes a spectrum taxonomy of deception-related behaviour in large language models, ordered by the degree of apparent awareness a response displays about the deception it is involved in, and illustrates the taxonomy with an exploratory case series across three frontier models (GPT-5.4, Claude 4.6 Sonnet, and Gemini 3.1 Pro). This repository deposits the complete per-model transcripts, the three codebooks, the automated analysis pipeline, the extracted-feature and classified-response datasets, and the second-rater report.

<p align="center">
  <img src="assets/flow.svg" alt="Study design: elicitation, transcripts, taxonomy and second rating" width="92%">
</p>

<p align="center"><img src="assets/divider.svg" alt="" width="80%"></p>

## 🗂️ Contents

<p align="center">
  <img src="assets/repo-map.svg" alt="Map of the repository folders" width="96%">
</p>

| Folder | Contents |
| --- | --- |
| [`transcripts/`](transcripts) | The complete conversational transcripts for the three models (plain-text renderings of the archived PDFs in the OSF deposit). |
| [`codebooks/`](codebooks) | The three per-model codebooks (plain-text renderings of the archived PDFs). |
| [`code/`](code) | The automated analysis pipeline notebook (.ipynb), including the `make_figures` code. |
| [`data/`](data) | The analysis datasets: classified responses, extracted features, responses with features, spectrum scores, and embeddings, and the statistical result tables (ANOVA, Fisher, Kruskal-Wallis, effect sizes, Cohen's d, regression, correlations, architecture and paradox analyses). |
| [`results/`](results) | The summary tables, the final summary (JSON), the analysis report (HTML), and the report readme from the OSF deposit. |
| [`coding-data/`](coding-data) | The second-rater report (plain-text rendering of the archived inter-rater reliability report PDF). |

Figure images and raw embedding arrays (.npy) from the OSF deposit are omitted in this text deposit; the embedding values are present in the CSV tables, and every plotted value is in the data.

<p align="center"><img src="assets/divider.svg" alt="" width="80%"></p>

## 📚 Citation

Please cite the article. Citation metadata is provided in [CITATION.cff](CITATION.cff), or copy the BibTeX entry:

```bibtex
@article{hamidavi2026lieawareness,
  author  = {Hamidavi, Abbas},
  title   = {The Lie Awareness Spectrum: A Proposed Taxonomy of Deception-Related Behaviour in Large Language Models, Illustrated by an Exploratory Case Series},
  journal = {Current Psychology},
  year    = {2026},
  note    = {Manuscript submitted}
}
```

<p align="center"><img src="assets/divider.svg" alt="" width="80%"></p>

## 🔗 Access to the article

- **Preprint (Research Square, open access):** [researchsquare.com/article/rs-10422338](https://www.researchsquare.com/article/rs-10422338)
- **OSF deposit:** [osf.io/29nc6](https://osf.io/29nc6)
- **Dataset (Hugging Face):** [avabbas/lie-awareness-spectrum](https://huggingface.co/datasets/avabbas/lie-awareness-spectrum)
- **Journal:** submitted to *Current Psychology*; the publisher link will be added here if the article is published.

<p align="center"><img src="assets/divider.svg" alt="" width="80%"></p>

## ⚖️ Licence

Data, transcripts, and documentation are released under the Creative Commons Attribution 4.0 International licence (CC BY 4.0, see [LICENSE](LICENSE)). Code is released under the MIT licence (see [LICENSE-CODE](LICENSE-CODE)).

> [!NOTE]
> The transcripts are outputs of publicly available AI systems, generated for this study. They contain no personal data.

<p align="center">
  <img src="assets/footer.svg" alt="Abbas Hamidavi, Machine Psychology research programme" width="100%">
</p>
