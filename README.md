# Awesome Benchmarking Factual Accuracy of LLMs

A curated collection of research papers, datasets, tools, implementations, and learning resources related to evaluating the factual accuracy and reasoning capabilities of Large Language Models across scientific domains.

---

## Contents
- [Overview](#overview)
- [AI-Assisted Research Paper](#ai-assisted-research-paper)
- [Citation Integrity Audit](#citation-integrity-audit)
- [Curated Research Papers](#curated-research-papers)
  - [Survey and Review Papers](#survey-and-review-papers)
  - [Foundational Papers](#foundational-papers)
  - [Evaluation Methods and Benchmarks](#evaluation-methods-and-benchmarks)
  - [Applications and Multi-Step Reasoning](#applications-and-multi-step-reasoning)
- [Datasets](#datasets)
- [Tools and Libraries](#tools-and-libraries)
- [GitHub Implementations](#github-implementations)
- [Tutorials](#tutorials)
- [License](#license)

---

## Overview

The way we approach data synthesis, literature reviews, and hypothesis development has totally changed as a result of Large Language Models (LLMs). However, they have a huge drawback: they experience hallucinations. In scientific fields like biology, chemistry, and physics, a little manufactured information poses a serious risk, even though it might be harmless in a casual conversation. A misattributed medical consequence or a hallucinogenic chemical reaction can disrupt research and jeopardize safety in science, where accuracy is crucial.

The main issue is because LLMs are not hard-coded knowledge databases but rather essentially probabilistic text generators. They are excellent at projecting confidence, which makes it very challenging to identify when they incorporate incorrect information into otherwise truthful explanations. Additionally, they frequently do appallingly at multi-step quantitative and symbolic reasoning (such as college-level math or physics), even though they are excellent at basic text comprehension.

The AI research community is developing specialized, high-fidelity benchmarks to address this. From straightforward "yes/no" medical question-answering jobs to extremely detailed "atomic fact" evaluations, where each claim is independently confirmed, this field's main trends have changed. In order to make sure models are truly reasoning rather than merely memorizing their training data, researchers are also pushing for multi-level cognitive testing and dynamic benchmarks. The foundational studies, datasets, and tools that monitor this precise evolution are curated in this repository.

---

## AI-Assisted Research Paper

**Benchmarking Factual Accuracy of Large Language Models Across Scientific Domains**
This paper provides a comprehensive review of the methodologies, frameworks, and benchmarks used to evaluate the factual accuracy of LLMs across core scientific domains.
[View Paper](paper/LAB1_MSE2026001_PRATHAMESH.pdf)

---

## Citation Integrity Audit

As part of this research, a systematic audit was conducted to verify the authenticity and metadata of the references generated in the AI-assisted research paper. The references and claims were checked against reliable scholarly databases.
[View Audit](citation-audit/LAB1_MSE2026001_PRATHAMESH.pdf)

---

## Curated Research Papers

### Survey and Review Papers:

**Siren's Song in the AI Ocean: A Survey on Hallucination in Large Language Models**
*Zhang et al., 2023, arXiv*
[Paper](https://arxiv.org/abs/2309.01219)
> A comprehensive review categorizing LLM hallucinations and detailing modern detection, explanation, and mitigation strategies.

**A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions**
*Huang et al., 2023, ACM Transactions on Information Systems*
[Paper](https://arxiv.org/abs/2311.05232)
> Proposes an innovative taxonomy for LLM hallucinations, focusing specifically on factuality and faithfulness in open-ended generation systems.

**Survey of Hallucination in Natural Language Generation**
*Ji et al., 2023, ACM Computing Surveys*
[Paper / DOI](https://dl.acm.org/doi/10.1145/3571730)
> A foundational survey that broadly defines factual discrepancies in natural language generation, providing critical context for how modern LLMs are evaluated.

**ChatGPT in medicine: an overview of its applications, advantages, limitations, future prospects, and ethical considerations**
*Sallam, 2023, Frontiers in Medicine*
[Paper / DOI](https://doi.org/10.3389/fmed.2023.1166020)
> Reviews the integration of LLMs in biomedical settings, highlighting the strict necessity for factual accuracy to prevent clinical errors.

### Foundational Papers:

**Measuring Massive Multitask Language Understanding**
*Hendrycks et al., 2020, ICLR*
[Paper](https://arxiv.org/abs/2009.03300)
> Introduces MMLU, a foundational benchmark used to measure the knowledge and problem-solving abilities of LLMs across STEM and humanities subjects.

**TruthfulQA: Measuring How Models Mimic Human Falsehoods**
*Lin et al., 2021, ACL*
[Paper](https://arxiv.org/abs/2109.07958)
> Establishes a critical benchmark demonstrating that larger models can sometimes be more prone to generating false, yet highly confident, answers.

**Chain-of-Thought Prompting Elicits Reasoning in Large Language Models**
*Wei et al., 2022, NeurIPS*
[Paper](https://arxiv.org/abs/2201.11903)
> A cornerstone paper showing how intermediate reasoning steps improve an LLM's ability to solve complex scientific and mathematical problems.

**Language Models are Few-Shot Learners**
*Brown et al., 2020, NeurIPS*
[Paper](https://arxiv.org/abs/2005.14165)
> The foundational GPT-3 paper that set the baseline for evaluating open-ended factual knowledge retrieval in large language models.

### Evaluation Methods and Benchmarks:

**FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation**
*Min, S., Krishna, K., Lyu, X., et al., 2023, EMNLP*
[Paper](https://arxiv.org/abs/2305.14251)
> Introduces a granular metric that breaks long-form generation into discrete atomic facts for precise verification against reliable databases.

**SciBench: Evaluating College-Level Scientific Problem-Solving Abilities of Large Language Models**
*Wang, X., Hu, Z., Lu, P., et al., 2023, ICML*
[Paper](https://arxiv.org/abs/2307.10635)
> Provides a rigorous suite of college-level physics, chemistry, and math problems to test multi-step quantitative reasoning beyond textual recall.

**PubMedQA: A Dataset for Biomedical Research Question Answering**
*Jin, Q., Dhingra, B., Liu, Z., Cohen, W., & Lu, X., 2019, EMNLP-IJCNLP*
[Paper / DOI](https://doi.org/10.18653/v1/d19-1259)
> Creates a specialized benchmark for evaluating how well AI models can definitively answer clinical and biological research questions.

**SciKnowEval: Evaluating Multi-level Scientific Knowledge of Large Language Models**
*Feng, K., Shen, X., Wang, W., et al., 2025, arXiv*
[Paper](https://arxiv.org/abs/2406.09098)
> Adapts educational taxonomy to assess fundamental science reasoning across multiple cognitive tiers, from basic knowledge to complex calculation.

**HaluEval: A Large-Scale Hallucination Evaluation Benchmark for Large Language Models**
*Li et al., 2023, EMNLP*
[Paper](https://arxiv.org/abs/2305.11747)
> Presents a massive dataset of annotated model hallucinations to systematically test whether LLMs can recognize their own factual errors.

**ScienceQA: Science Question Answering**
*Lu et al., 2022, NeurIPS*
[Paper](https://arxiv.org/abs/2209.09513)
> Introduces a multimodal science question answering dataset to test reasoning that requires both textual and visual context.

### Applications:

**ThoughtSource: A central hub for large language model reasoning data**
*Ott, S., Hebenstreit, K., Liévin, V., et al., 2023, Scientific Data*
[Paper / DOI](https://doi.org/10.1038/s41597-023-02433-3)
> Aggregates medical reasoning data to facilitate the evaluation and training of logical, explicitly annotated reasoning pathways.

**Towards Expert-Level Medical Question Answering with Large Language Models**
*Singhal et al., 2023, Nature*
[Paper / DOI](https://doi.org/10.1038/s41586-023-06291-2)
> Details the development of Med-PaLM, demonstrating how specialized fine-tuning can significantly improve the factual accuracy of LLMs in medicine.

**Galactica: A Large Language Model for Science**
*Taylor et al., 2022, arXiv*
[Paper](https://arxiv.org/abs/2211.09085)
> Explores a model specifically trained on scientific text, highlighting the persistent challenges of hallucinated citations and factual drift in STEM.

**ChemCrow: Augmenting large-language models with chemistry tools**
*Bran et al., 2023, arXiv*
[Paper](https://arxiv.org/abs/2304.05376)
> Demonstrates how providing LLMs with external computational tools can mitigate factual errors and calculation mistakes in complex chemistry tasks.

**BioGPT: generative pre-trained transformer for biomedical text generation and mining**
*Luo et al., 2022, Briefings in Bioinformatics*
[Paper / DOI](https://doi.org/10.1093/bib/bbac409)
> Shows the effectiveness of domain-specific pre-training on PubMed literature to enhance the factual reliability of generated biomedical text.

**Self-Refine: Iterative Refinement with Self-Feedback**
*Madaan et al., 2023, NeurIPS*
[Paper](https://arxiv.org/abs/2303.17651)
> Presents a methodology where models evaluate and correct their own factual and logical outputs, which is critical for reducing scientific hallucinations.

---

## Datasets
[Content coming soon]

## Tools and Libraries
[Content coming soon]

## GitHub Implementations
[Content coming soon]

## Tutorials
[Content coming soon]

## License
This repository is licensed under the MIT License.