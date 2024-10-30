# Enhancing Legal Question Answering with Data Generation and Knowledge Distillation from Large Language Models

## Overview

This repository hosts the code and resources for the paper ["Enhancing Legal Question Answering with Data Generation and Knowledge Distillation from Large Language Models"](ace_attorney_ai_law.pdf). This paper presents Ace-Attorney, a novel approach for distilling Large Language Models tailored for developing high-quality Legal Question Answering data and models without human annotation. Ace-Attorney leverages a large, frozen LLM to generate synthetic examples from textual prompts, enabling the training of smaller, efficient Student Language Models with significantly fewer parameters.

<p align="center">
  <img src="images/ace_attorney.png" width="500">
  <br>
  <em>Ace-Attorney overview</em>
</p>


Extensive experiments demonstrate the effectiveness and efficiency of distilled models on Syn-LeQA, our human-free synthetic dataset, and PrivacyQA_gen a public expert-annotated corpus. Notably, by using only a few dozen training samples, our best SLM achieves LLM-comparable performance with ≈1200% less CO2 emissions.

<p align="center">
  <img src="images/results.png" width="600">
  <br>
  <em>Performance–efficiency relation. Top: Syn-LeQA; bottom: PrivacyQA_gen. The size of bubbles refers to the number of model parameters</em>
</p>

## 🚧 Code Availability

The code for this project will be available soon.

## 🔎 Paper

Read our [paper](ace_attorney_ai_law.pdf)

<!-------------------------------------------------------------------------------->

## ✉ Contacts

* Paolo Italiani, [paolo.italiani[at]studio.unibo.it](mailto:paolo.italiani@unibo.it)
* Gianluca Moro, [gianluca.moro[at]unibo.it](mailto:gianluca.moro@unibo.it)
* Luca Ragazzi, [l.ragazzi[at]unibo.it](mailto:l.ragazzi@unibo.it)

<!-------------------------------------------------------------------------------->

## License

This project is released under the CC-BY-NC-SA 4.0 license (see `LICENSE`).


<!-------------------------------------------------------------------------------->