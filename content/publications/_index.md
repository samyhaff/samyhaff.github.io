+++
title = "Publications"
description = "Publications and preprints by Samy Haffoudhi."
template = "prose.html"
insert_anchor_links = "none"

[extra]
lang = 'en'
math = false
mermaid = false
copy = true
comment = false
+++

My publications, most recent first. See also my [Google Scholar profile](https://scholar.google.com/citations?user=YI7i_z8AAAAJ&hl=fr) and my [projects](/projects).

## 2027

**When Does Reasoning Help Entity Disambiguation? Small LLMs In-Domain and Under Shift** \
**Samy Haffoudhi**, Fabian M. Suchanek, Nils Holzenberger \
*Findings of the Association for Computational Linguistics: EACL 2027* \
[arXiv](https://arxiv.org/abs/2611.30334) · [code](https://github.com/samyhaff/ed-study) · [models](https://huggingface.co/collections/samyhaff/ed-study)

<details>
<summary><span>Abstract</span></summary>

Entity disambiguation (mapping ambiguous mentions in text to entities in a knowledge base) is a foundational step in tasks such as knowledge graph construction, question answering, and information extraction. Recent work has applied LLMs to this problem, achieving state-of-the-art performance. Notably, reasoning LLMs have been shown to perform entity disambiguation in a true zero-shot fashion, generalizing across knowledge bases and domains. However, it is unclear whether this capability survives, or remains competitive, with smaller LLMs, where entity disambiguation has typically relied on reranking rather than reasoning. We ask when reasoning is worth its cost at small scale. We compare pointwise, listwise, and reasoning-based candidate-selection components within a classical coarse-to-fine entity disambiguation pipeline, across the classical, few-shot and true zero-shot settings. The reasoning paradigm is trained with distillation and reinforcement learning recipes. The benefit of reasoning grows with domain shift: negligible in-domain, decisive in the true zero-shot setting. We show that two distinct factors are at work: the reranker's uncertainty over the candidates locates where the paradigms disagree, while shift governs which is right when they do.

</details>

<details>
<summary><span>BibTeX</span></summary>

```bibtex
@inproceedings{haffoudhi2027reasoning,
  title     = {When Does Reasoning Help Entity Disambiguation? Small {LLMs} In-Domain and Under Shift},
  author    = {Haffoudhi, Samy and Suchanek, Fabian M. and Holzenberger, Nils},
  booktitle = {Findings of the Association for Computational Linguistics: {EACL} 2027},
  year      = {2027},
  eprint    = {2611.30334},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  url       = {https://arxiv.org/abs/2611.30334}
}
```

</details>

## 2026

**LELA: An LLM-Based Entity Linking Approach with Zero-Shot Domain Adaptation** \
**Samy Haffoudhi**, Fabian M. Suchanek, Nils Holzenberger \
*The Semantic Web – ISWC 2026, Bari, Italy, LNCS vol. 17127, pages 3–24* \
[paper](https://doi.org/10.1007/978-3-032-42026-8_1) · [arXiv](https://arxiv.org/abs/2601.05192) · [code](https://github.com/dig-team/LELA) · [slides](/lela_slides.pdf)

<details>
<summary><span>Abstract</span></summary>

Entity linking (mapping ambiguous mentions in text to entities in a knowledge base) is a foundational step in tasks such as knowledge graph construction, question-answering, and information extraction. Our method, LELA, is a modular coarse-to-fine approach that leverages the capabilities of large language models (LLMs), and works with different target domains, knowledge bases and LLMs, without any fine-tuning phase. Our experiments across various entity linking settings show that LELA is highly competitive with fine-tuned approaches, and substantially outperforms the non-fine-tuned ones.

</details>

<details>
<summary><span>BibTeX</span></summary>

```bibtex
@inproceedings{haffoudhi2026lela,
  title     = {{LELA}: An {LLM}-Based Entity Linking Approach with Zero-Shot Domain Adaptation},
  author    = {Haffoudhi, Samy and Suchanek, Fabian M. and Holzenberger, Nils},
  booktitle = {The Semantic Web -- {ISWC} 2026},
  series    = {Lecture Notes in Computer Science},
  volume    = {17127},
  pages     = {3--24},
  publisher = {Springer Nature Switzerland},
  address   = {Cham},
  year      = {2026},
  isbn      = {978-3-032-42026-8},
  doi       = {10.1007/978-3-032-42026-8_1},
  url       = {https://doi.org/10.1007/978-3-032-42026-8_1}
}
```

</details>

**LELA: An End-to-end LLM-based Entity Linking Framework with Zero-shot Domain Adaptation** \
**Samy Haffoudhi**, Nikola Dobričić, Fabian M. Suchanek, Nils Holzenberger \
*35th International Joint Conference on Artificial Intelligence (IJCAI-ECAI 2026), Demo Track, Bremen, Germany, pages 8401–8405* \
[paper](https://www.ijcai.org/proceedings/2026/0966.pdf) · [arXiv](https://arxiv.org/abs/2605.26956) · [code](https://github.com/dig-team/LELA)

<details>
<summary><span>Abstract</span></summary>

Entity linking is a key component of many downstream NLP systems, yet existing approaches are often tied to the specific target knowledge bases and domains, limiting their real world application. In this paper, we extend LELA, a modular and domain-agnostic LLM-based entity disambiguation method, into a practical Python library that integrates zero-shot Named Entity Recognition (NER) — thereby providing a complete end-to-end pipeline for entity-linking in real-world usage. We provide experimental results validating LELA's performance and robustness across diverse entity linking settings. In our demo, users can play with the system on their own input texts.

</details>

<details>
<summary><span>BibTeX</span></summary>

```bibtex
@inproceedings{haffoudhi2026lelademo,
  title     = {{LELA}: An End-to-end {LLM}-based Entity Linking Framework with Zero-shot Domain Adaptation},
  author    = {Haffoudhi, Samy and Dobri{\v{c}}i{\'{c}}, Nikola and Suchanek, Fabian and Holzenberger, Nils},
  booktitle = {Proceedings of the Thirty-Fifth International Joint Conference on
               Artificial Intelligence, {IJCAI-26}},
  editor    = {Calvanese, Diego},
  publisher = {International Joint Conferences on Artificial Intelligence Organization},
  pages     = {8401--8405},
  year      = {2026},
  month     = aug,
  note      = {Demo Track},
  doi       = {10.24963/ijcai.2026/966},
  url       = {https://doi.org/10.24963/ijcai.2026/966}
}
```

</details>

## Preprints

**How Does Context Reach the Decision? A Mechanistic Analysis of LLM-based Entity Disambiguation** \
**Samy Haffoudhi** \
*arXiv:2612.18440, 2026* \
[preprint](https://arxiv.org/abs/2612.18440)

<details>
<summary><span>Abstract</span></summary>

LLM rerankers are the state of the art for entity disambiguation (ED), but how they weigh a mention's context against prior knowledge of which entity a name usually denotes is unknown. Using causal interventions on pointwise LLM rerankers, we find that these two cues enter the model separately. The candidate entity's title and description read the context, while the title reads the mention, whose representation already encodes a prior over entities. Both signals are then merged onto a shared direction that determines the score. This overall pattern of information flow recurs across six models and explains the rerankers' errors where the context fails to rule out a more popular entity. Removing the mention's influence fixes many such errors but hurts where the popular reading is correct, because the model's internal prior is weaker than Wikipedia link statistics, yet over-weighted relative to the context. Reweighting it with link counts, without retraining, avoids this trade-off and improves accuracy across benchmarks and models. ED fine-tuning, we find, gains mainly in the mention route. The decision forms well before the final layer, so an early linear readout yields a faster scorer.

</details>

<details>
<summary><span>BibTeX</span></summary>

```bibtex
@misc{haffoudhi2026context,
  title         = {How Does Context Reach the Decision? A Mechanistic Analysis of {LLM}-based Entity Disambiguation},
  author        = {Haffoudhi, Samy},
  year          = {2026},
  eprint        = {2612.18440},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  url           = {https://arxiv.org/abs/2612.18440}
}
```

</details>

**Retrieval-Constrained Decoding Reveals Underestimated Parametric Knowledge in Language Models** \
Rajaa El Hamdani, **Samy Haffoudhi**, Nils Holzenberger, Fabian M. Suchanek, Thomas Bonald, Fragkiskos D. Malliaros \
*arXiv:2509.23417, 2025* \
[preprint](https://arxiv.org/abs/2509.23417) · [code](https://github.com/Rajjaa/disambiguated-LLM)

<details>
<summary><span>Abstract</span></summary>

Language models (LMs) encode substantial factual knowledge, but often produce answers judged as incorrect. We hypothesize that many of these answers are actually correct, but are expressed in alternative surface forms that are dismissed due to an overly strict evaluation, leading to an underestimation of models' parametric knowledge. We propose Retrieval-Constrained Decoding (RCD), a decoding strategy that restricts model outputs to unique surface forms. We introduce YAGO-QA, a dataset of 19,137 general knowledge questions. Evaluating open-source LMs from 135M to 70B parameters, we show that standard decoding undervalues their knowledge. For instance, Llama-3.1-70B scores only 32.3% F1 with vanilla decoding but 46.0% with RCD. Similarly, Llama-3.1-8B reaches 33.0% with RCD, outperforming the larger model under vanilla decoding. We publicly share the code and dataset at [github.com/Rajjaa/disambiguated-LLM](https://github.com/Rajjaa/disambiguated-LLM).

</details>

<details>
<summary><span>BibTeX</span></summary>

```bibtex
@misc{elhamdani2025rcd,
  title         = {Retrieval-Constrained Decoding Reveals Underestimated Parametric Knowledge in Language Models},
  author        = {El Hamdani, Rajaa and Haffoudhi, Samy and Holzenberger, Nils and Suchanek, Fabian M. and Bonald, Thomas and Malliaros, Fragkiskos D.},
  year          = {2025},
  eprint        = {2509.23417},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  url           = {https://arxiv.org/abs/2509.23417}
}
```

</details>
