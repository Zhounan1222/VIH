# VIH
Visually Irrelevant Hallucinations in Medical Vision-Language Models

## Overview

Medical vision-language models (VLMs) have shown strong capabilities in radiology report generation (RRG) and medical visual question answering (Med-VQA), generating free-form clinical descriptions and answers from medical images. However, these models may generate clinically meaningful statements that are irrelevant to the visual evidence present in the input image. Such statements may lack sufficient visual grounding or contradict the observed image content. We refer to these errors as **visually irrelevant hallucinations (VIHs)** and investigate them at the phrase level.

To detect these hallucinations, we propose **CLEAR** (**C**ounterfactual **L**ocalized **E**valuation of **A**lignment and **R**esponse), a model-agnostic post-hoc framework for phrase-level hallucination risk estimation.

CLEAR decomposes a generated response into visually assessable clinical phrases. For each phrase, phrase-conditioned grounding identifies a candidate visual region as an auditing target, which is selectively perturbed through localized counterfactual intervention. CLEAR then analyzes how the intervention affects both the generated response and image-phrase alignment to estimate phrase-level hallucination risk.

Across four datasets spanning RRG and Med-VQA, CLEAR consistently outperforms state-of-the-art hallucination detection baselines across multiple medical and general-purpose VLMs. On MIMIC-CXR, CLEAR improves AUPRC from **85.10%** to **90.23%**.

## Motivation

Response-level evaluation may obscure localized factual errors. A generated response can be largely correct while still containing one clinically meaningful phrase that lacks sufficient visual support.

CLEAR therefore treats the **visually assessable clinical phrase** as the basic unit of analysis and asks:

> Does the evaluated model respond to a localized change in visual evidence in a manner consistent with the phrase it generated?

This counterfactual perspective makes it possible to audit the model's reliance on image evidence without accessing its internal parameters or retraining it.

## Framework

CLEAR consists of five main stages:

1. **Phrase Decomposition**

   Decompose the generated response into sentence-level, visually assessable clinical phrases.

2. **Phrase-Conditioned Grounding**

   Identify a candidate image region associated with each phrase. The grounded region is treated as an auditing target rather than definitive evidence that the phrase is correct.

3. **Localized Counterfactual Intervention**

   Selectively perturb the candidate region while preserving the remainder of the medical image as much as possible.

4. **Counterfactual Evidence Auditing**

   Re-query the same VLM using the counterfactually modified image and characterize the intervention using two complementary groups of auditing cues:

   - **Response cues:** capture semantic persistence and clinically meaningful changes in the regenerated response.
   - **Alignment cues:** measure changes in image-phrase compatibility before and after the intervention.

5. **Hallucination Risk Estimation**

   Normalize and jointly model the response and alignment cues to estimate the hallucination risk of each clinical phrase.

