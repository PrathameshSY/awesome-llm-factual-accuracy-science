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
> A thorough analysis that classifies LLM hallucinations and describes current methods for detection, explanation, and mitigation.

**A Survey on Hallucination in Large Language Models: Principles, Taxonomy, Challenges, and Open Questions**
*Huang et al., 2023, ACM Transactions on Information Systems*
[Paper](https://arxiv.org/abs/2311.05232)
> Focuses on factuality and faithfulness in open-ended generation systems and offers a novel taxonomy for LLM hallucinations.

**Survey of Hallucination in Natural Language Generation**
*Ji et al., 2023, ACM Computing Surveys*
[Paper / DOI](https://dl.acm.org/doi/10.1145/3571730)
> A basic survey that provides crucial background for the assessment of contemporary LLMs by establishing a comprehensive definition of factual differences in natural language generation.

**ChatGPT in medicine: an overview of its applications, advantages, limitations, future prospects, and ethical considerations**
*Sallam, 2023, Frontiers in Medicine*
[Paper / DOI](https://doi.org/10.3389/fmed.2023.1166020)
> Examines how LLMs are incorporated into biomedical contexts, emphasizing the critical need for factual accuracy to avoid clinical errors.

### Foundational Papers:

**Measuring Massive Multitask Language Understanding**
*Hendrycks et al., 2020, ICLR*
[Paper](https://arxiv.org/abs/2009.03300)
> The MMLU, a fundamental benchmark used to assess LLMs' knowledge and problem-solving skills in a variety of STEM and humanities topics.

**TruthfulQA: Measuring How Models Mimic Human Falsehoods**
*Lin et al., 2021, ACL*
[Paper](https://arxiv.org/abs/2109.07958)
> Creates a crucial benchmark that shows how larger models may occasionally be more likely to produce erroneous but extremely confident responses.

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
**1. PubMedQA**
*   **Source:** Hugging Face / GitHub
*   **Description:** A biomedical question-answering dataset collected from PubMed abstracts, featuring expert-annotated and artificially generated yes/no/maybe questions.
*   **Application:** Evaluating the factual reasoning and quantitative comprehension of LLMs on scientific medical literature.
*   **Link:** [PubMedQA on Hugging Face](https://huggingface.co/datasets/bigbio/pubmed_qa)

**2. SciBench Dataset**
*   **Source:** GitHub
*   **Description:** A curated dataset of open-ended, free-response college-level scientific problems sourced from textbooks in chemistry, physics, and mathematics.
*   **Application:** Testing multi-step quantitative reasoning, complex numerical computation, and domain-specific knowledge application in LLMs.
*   **Link:** [SciBench on GitHub](https://github.com/mandyyyyii/scibench)

**3. MedQA (USMLE Benchmark)**
*   **Source:** Hugging Face / GitHub
*   **Description:** A dataset containing complex multiple-choice questions sourced from the United States Medical Licensing Examination (USMLE).
*   **Application:** Assessing the medical knowledge retrieval and diagnostic reasoning capabilities of large language models.
*   **Link:** [MedQA on Hugging Face](https://huggingface.co/datasets/shuyuej/MedQA-USMLE-Benchmark)

## Tools and Libraries
**1. Language Model Evaluation Harness (EleutherAI)**
*   **Purpose:** A single framework for testing generative language models on a wide range of assessment tasks, such as factual benchmarks and STEM reasoning.
*   **Link:** [GitHub - lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness)

**2. TruLens**
*   **Purpose:** A software tool with particular measures for groundedness and factual relevance to detect hallucinations is used to assess and monitor the operation of LLM applications.
*   **Link:** [TruLens Official Site](https://www.trulens.org/)

**3. Ragas (Retrieval Augmented Generation Assessment)**
*   **Purpose:** A system that offers measures (such as answer relevance and faithfulness) to thoroughly assess RAG processes, guaranteeing that LLMs adhere to scientific settings without inventing anything.
*   **Link:** [GitHub - ragas](https://github.com/explodinggradients/ragas)

**4. OpenAI Evals**
*   **Purpose:** An open-source system for assessing LLMs that enables academics to produce unique datasets and standards for rigorous fact-checking and scientific reasoning.
*   **Link:** [GitHub - evals](https://github.com/openai/evals)

**5. DeepEval**
*   **Purpose:** An open-source framework for evaluating LLMs with pre-built, reliable measures for factuality, answer correctness, and hallucinations.
*   **Link:** [GitHub - deepeval](https://github.com/confident-ai/deepeval)

## GitHub Implementations
**1. FActScore Official Implementation**
*   **What it implements:** The official code for the EMNLP 2023 paper "FActScore," providing an automated pipeline using retrieval and language models to compute fine-grained factual precision.
*   **Why it is relevant:** It allows researchers to reproduce atomic fact evaluations on their own long-form scientific text generations to see exactly which claims are unsupported.
*   **Link:** [FActScore on GitHub](https://github.com/shmsw25/factscore)

**2. SciBench Benchmark Suite**
*   **What it implements:** The evaluation protocol and dataset loaders for the SciBench framework, including zero-shot and Chain-of-Thought testing scripts for multi-step scientific calculations.
*   **Why it is relevant:** It provides the exact code needed to reproduce college-level STEM reasoning evaluations and pinpoint specific calculation failures in LLMs.
*   **Link:** [SciBench on GitHub](https://github.com/mandyyyyii/scibench)

**3. ChemCrow**
*   **What it implements:** An open-source package (built with LangChain) designed to augment large language models with external chemistry tools, like RDKit and PubChem.
*   **Why it is relevant:** It demonstrates a practical implementation of "tool-use" to mitigate factual hallucinations in complex, reasoning-intensive chemistry tasks.
*   **Link:** [ChemCrow on GitHub](https://github.com/ur-whitelab/chemcrow-public)

**4. HaluEval Evaluation Scripts**
*   **What it implements:** A large-scale collection of generated hallucinations and the evaluation scripts necessary to test whether LLMs can detect fabricated information.
*   **Why it is relevant:** It directly addresses the core hallucination problem by providing the code to train and benchmark hallucination-recognition capabilities in AI models.
*   **Link:** [HaluEval on GitHub](https://github.com/RUCAIBox/HaluEval)

**5. ScienceQA**
*   **What it implements:** The baseline models and multimodal data structures for evaluating AI on science questions that require both textual and visual understanding.
*   **Why it is relevant:** It expands factual benchmarking beyond just text, which is critical for disciplines like biology and physics that rely heavily on diagrams and charts.
*   **Link:** [ScienceQA on GitHub](https://github.com/lupantech/ScienceQA)

## Tutorials
**1. FActScore Official Implementation**
*   **What it implements:** The official code for the EMNLP 2023 paper "FActScore," providing an automated pipeline using retrieval and language models to compute fine-grained factual precision.
*   **Why it is relevant:** It allows researchers to reproduce atomic fact evaluations on their own long-form scientific text generations to see exactly which claims are unsupported.
*   **Link:** [FActScore on GitHub](https://github.com/shmsw25/factscore)

**2. SciBench Benchmark Suite**
*   **What it implements:** The evaluation protocol and dataset loaders for the SciBench framework, including zero-shot and Chain-of-Thought testing scripts for multi-step scientific calculations.
*   **Why it is relevant:** It provides the exact code needed to reproduce college-level STEM reasoning evaluations and pinpoint specific calculation failures in LLMs.
*   **Link:** [SciBench on GitHub](https://github.com/mandyyyyii/scibench)

**3. ChemCrow**
*   **What it implements:** An open-source package (built with LangChain) designed to augment large language models with external chemistry tools, like RDKit and PubChem.
*   **Why it is relevant:** It demonstrates a practical implementation of "tool-use" to mitigate factual hallucinations in complex, reasoning-intensive chemistry tasks.
*   **Link:** [ChemCrow on GitHub](https://github.com/ur-whitelab/chemcrow-public)

**4. HaluEval Evaluation Scripts**
*   **What it implements:** A large-scale collection of generated hallucinations and the evaluation scripts necessary to test whether LLMs can detect fabricated information.
*   **Why it is relevant:** It directly addresses the core hallucination problem by providing the code to train and benchmark hallucination-recognition capabilities in AI models.
*   **Link:** [HaluEval on GitHub](https://github.com/RUCAIBox/HaluEval)

**5. ScienceQA**
*   **What it implements:** The baseline models and multimodal data structures for evaluating AI on science questions that require both textual and visual understanding.
*   **Why it is relevant:** It expands factual benchmarking beyond just text, which is critical for disciplines like biology and physics that rely heavily on diagrams and charts.
*   **Link:** [ScienceQA on GitHub](https://github.com/lupantech/ScienceQA)

## License