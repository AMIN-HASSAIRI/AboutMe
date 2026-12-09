---
title: 'Cross-lingual Transfer Learning Experiments for Arabic ASR'

# Authors
# If you created a profile for a user (e.g. the default `admin` user), write the username (folder name) here
# and it will be replaced with their full name and linked to their profile.
authors:
  - A. Hassairi
  - P. Mihajlik

# Author notes (optional)
author_notes:
  - 'Equal contribution'
  - 'Equal contribution'

date: '2025-11-26T00:00:00Z'
doi: ''

# Schedule page publish date (NOT publication's date).
publishDate: '2025-11-26T00:00:00Z'

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ['conference-paper']

# Publication name and optional abbreviated publication name.
publication: International Conference on Speech Technology and Human-Computer Dialogue (SpeD), 2025*
publication_short: International Conference on Speech Technology and Human-Computer Dialogue (SpeD), 2025*

abstract: Automatic Speech Recognition (ASR) for low-resource languages such as Arabic remains a challenging task due to the scarcity of annotated data and linguistic diversity. This paper explores the development of Arabic ASR models using the Mozilla Common Voice 11.0 Arabic dataset. We train models from scratch and investigate cross-lingual transfer learning using pretrained Conformer models trained on high-resource languages, specifically English and French. Through a series of experiments involving language and domain adaptation, we evaluate the performance gains from leveraging pretrained models versus training from scratch. Our findings demonstrate that transfer learning significantly improves model performance, especially in scenarios with limited Arabic training data. Word Error Rate (WER) comparisons reveal that models initialized with English pretrained weights yield better generalization and lower WERs compared to both scratch-trained and French-initialized models, highlighting the importance of source language selection in cross-lingual ASR. This work contributes to the understanding of eﬀicient transfer strategies for Arabic ASR and underscores the potential of multilingual pretraining for low-resource language modeling.

# Summary. An optional shortened abstract.
summary: The paper explores the use of cross-lingual transfer learning to improve Automatic Speech Recognition (ASR) for Arabic, a low-resource language with limited annotated speech data. Using the Mozilla Common Voice 11.0 Arabic dataset, the authors compare models trained from scratch with pretrained Conformer models originally trained on English and French. They evaluate different architectures, including Conformer-CTC, Fast Conformer-CTC, and Fast Conformer-Transducer. To adapt the pretrained models to Arabic, they replace the original tokenizers and embedding layers with Arabic Byte-Pair Encoding (BPE) tokenizers. The experimental results demonstrate that transfer learning significantly improves recognition accuracy compared with training from scratch. English-pretrained models consistently outperform French-pretrained models, highlighting the importance of source language selection. Among all evaluated models, the English-pretrained Fast Conformer-Transducer achieves the best performance, with a Word Error Rate (WER) of 24.46% and a Character Error Rate (CER) of 9.56% on the test set. The findings also show that larger models and Transducer decoders provide better recognition accuracy and faster convergence, although they introduce additional computational complexity. Overall, the study demonstrates that cross-lingual transfer learning is an effective approach for improving Arabic ASR performance, particularly when using pretrained English models and efficient Conformer architectures.

tags:
  - ARABIC ASR, LOW-RESOURCE LANGUAGES, TRANSFER LEARNING, CONFORMER MODELS, CROSS-LINGUAL, MOZILLA COMMON VOICE

# Display this page in the Featured widget?
featured: true

# Custom links (uncomment lines below)
# links:
# - name: Custom Link
#   url: http://example.org

url_pdf: 'https://doi.org/10.1109/SpeD67700.2025.11252407'
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder.
image:
  caption: ''
  focal_point: ''
  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects:
  - example

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: example
---
<!--
{{% callout note %}}
Click the _Cite_ button above to demo the feature to enable visitors to import publication metadata into their reference management software.
{{% /callout %}}

{{% callout note %}}
Create your slides in Markdown - click the _Slides_ button to check out the example.
{{% /callout %}}

Add the publication's **full text** or **supplementary notes** here. You can use rich formatting such as including [code, math, and images](https://docs.hugoblox.com/content/writing-markdown-latex/).
-->