---
layout: post
title: Emotion Decoder - Understanding Emotions Through Data
image: https://assets.openbase.cloud/media/project_screenshots/Zero_onboarding_o9999Jn.png
tags:
  - emotion detection
  - biometrics
  - machine learning
  - NLP
  - mental wellbeing
  - mindful technology
author: Yuchan
type: Mindful Makers project
organization: Mindful Makers
location: Cambridge, MA
comments: true
---

## Description
Time: March 2026

Emotion Decoder helps people understand the hidden emotions behind their behavior. Behind everyday actions, such as procrastinating on a task or withdrawing from friends, there are often emotions we don't consciously recognize. The project draws on large-scale data and machine learning to name those emotions, helping people understand themselves, work through overwhelming feelings, and ultimately know themselves better.

The team built two MVPs: one that reads emotions from biometric sensor data, and one that analyzes the behaviors users describe in their own words.

The team: Zoe L., Hari Kishan M., Devin D., Mavi P., Ganatra, and me.

## My Role
I came up with the project's core idea: using large-scale data to uncover the hidden emotions behind a behavior. I then built the behavior-analysis MVP end to end. I coded the model pipeline and vibe coded the web page.

## Highlights
- Finding the right model  
The biggest challenge was that I couldn't find a ready-to-use dataset or trained model that maps behaviors to the emotions behind them. Instead of collecting and labeling data from scratch, I reframed the problem as zero-shot classification and used Facebook's [BART-large-MNLI](https://huggingface.co/facebook/bart-large-mnli) model through Hugging Face Transformers. It scores a free-text description of a behavior against a set of emotional patterns without needing task-specific training data.
- Model pipeline  
I built the pipeline as a Python FastAPI service. A user describes a behavior in their own words, and the service runs it through the zero-shot classifier and returns the most likely emotional patterns, each with a confidence score and strength level.
- Results page  
The web page presents the detected patterns, such as avoidance coping, uncertainty anxiety, or shame reaction, along with a short explanation and a confidence bar for each one, so users can reflect on what might be driving their behavior.
![Behavior onboarding](https://assets.openbase.cloud/media/project_screenshots/Zero_onboarding_o9999Jn.png)
![Behavior results](https://assets.openbase.cloud/media/project_screenshots/Zero_results_Reo1Ypn.png)
- Biometrics MVP (teammates)  
The team's second MVP classifies emotional state from biometric sensor data (WESAD dataset).
![Biometrics onboarding](https://assets.openbase.cloud/media/project_screenshots/WESAD_onboarding_a48m3iw.png)
![Biometrics result](https://assets.openbase.cloud/media/project_screenshots/WESAD_result_kzfodQN.png)
![Biometrics result 2](https://assets.openbase.cloud/media/project_screenshots/WESAD_result2_y79LriV.png)
![Biometrics network](https://assets.openbase.cloud/media/project_screenshots/WESAD_bosnetwork_Ndr2h3U.png)

## Outcome
Emotion Decoder was showcased as a Mindful Makers creation.  
[Try it live](https://catapplesofa.github.io/emotiondecoder/) · [View source code](https://github.com/catapplesofa/emotiondecoder)

The live demo runs entirely in your browser, so your words never leave your device. The first visit downloads a small model (about 96 MB).
