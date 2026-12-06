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
Time: March 2026 (team project), continued independently through December 2026

Emotion Decoder helps people understand the hidden emotions behind their behavior. Behind everyday actions, such as procrastinating on a task or withdrawing from friends, there are often emotions we don't consciously recognize. The project draws on large-scale data and machine learning to name those emotions, helping people understand themselves, work through overwhelming feelings, and ultimately know themselves better.

The team built two MVPs: one that reads emotions from biometric sensor data, and one that analyzes the behaviors users describe in their own words.

The team: Zoe L., Hari Kishan M., Devin D., Mavi P., Ganatra, and me.

## My Role
I came up with the project's core idea: using large-scale data to uncover the hidden emotions behind a behavior. I then built the behavior-analysis MVP end to end. I coded the model pipeline and vibe coded the web page.

After the showcase, I continued on my own: I turned the prototype into a working, tested MVP, then ran an independent study of how accurate it really is and why it fails.

## Highlights
- Finding the right model  
The biggest challenge was that I couldn't find a ready-to-use dataset or trained model that maps behaviors to the emotions behind them. Instead of collecting and labeling data from scratch, I reframed the problem as zero-shot classification and used Facebook's [BART-large-MNLI](https://huggingface.co/facebook/bart-large-mnli) model through Hugging Face Transformers. It scores a free-text description of a behavior against a set of emotional patterns without needing task-specific training data.
- Model pipeline  
I built the pipeline as a Python FastAPI service. A user describes a behavior in their own words, and the service runs it through the zero-shot classifier and returns the most likely emotional patterns, each with a confidence score and strength level.
- Results page  
The prototype's web page presents the detected patterns, such as avoidance coping, uncertainty anxiety, or shame reaction, along with a short explanation and a confidence bar for each one, so users can reflect on what might be driving their behavior.
![Behavior onboarding](https://assets.openbase.cloud/media/project_screenshots/Zero_onboarding_o9999Jn.png)
![Behavior results](https://assets.openbase.cloud/media/project_screenshots/Zero_results_Reo1Ypn.png)
- Biometrics MVP (teammates)  
The team's second MVP classifies emotional state from biometric sensor data (WESAD dataset).
![Biometrics onboarding](https://assets.openbase.cloud/media/project_screenshots/WESAD_onboarding_a48m3iw.png)
![Biometrics result](https://assets.openbase.cloud/media/project_screenshots/WESAD_result_kzfodQN.png)
![Biometrics result 2](https://assets.openbase.cloud/media/project_screenshots/WESAD_result2_y79LriV.png)
![Biometrics network](https://assets.openbase.cloud/media/project_screenshots/WESAD_bosnetwork_Ndr2h3U.png)

## MVP Development (independent)
I turned the prototype into an app anyone can use, with tests and automatic deployment.
- Reliable backend  
I hardened the FastAPI service: the model loads in the background behind a health check, and requests get time limits, a cap on concurrent analyses, clear error messages and restricted cross-origin access. The text people type is never logged.
- Free, private public site  
Hosting BART needs a server with about 3 GB of memory running around the clock, and free hosting no longer covers it. So the public site runs a smaller zero-shot model (DeBERTa-v3-xsmall, 8-bit) in the visitor's browser with transformers.js. It costs nothing, and the text never leaves the device. The trade-off is accuracy, which I measured later.
- From insight to action  
For the top two patterns, the app suggests a reflective question and a two-minute practice, each based on an established technique from CBT, DBT, ACT or self-compassion research, with a link to learn more. A "Did this help?" vote records only the pattern and the answer.
- Safety first  
Before any analysis, the text is checked for crisis language. If it's found, the app skips the analysis and shows support resources instead.
- Tests and deployment  
Python and JavaScript tests run on every change with GitHub Actions, using shared test cases so the browser and server versions can't drift apart. Each change to the page deploys to GitHub Pages automatically.

## Independent Research
Next I asked: how accurate is the app, and why does it fail? Nobody had measured it.
- Building an evaluation set  
I created 208 behavior descriptions labeled with the patterns behind them, plus a labeling guide that defines each pattern and how it differs from its neighbors. They're split into a development set for choosing settings and a test set checked only once, so the results aren't tuned to the test.
- Comparing approaches  
I built an experiment harness that runs in a free Colab notebook. It compares random and keyword baselines, four zero-shot models, sentence embeddings and LLM prompting on the same metrics, with bootstrap confidence intervals.
- A fix that shipped  
Zero-shot models favor some labels whatever the text: BART rated *avoidance coping* highly even for "I bought groceries on the way home." Subtracting each label's usual score on everyday sentences raised BART's top-3 accuracy from 45% to 71%, with no labeled data needed. The app now uses this correction and shows a ranked top 3 instead of misleading percentages.
- Error analysis  
Reading every miss showed that most errors come from the labels rather than the models. A catch-all label defined by exclusion can't work for a zero-shot model, and models label the visible reaction rather than the hidden driver: "I ghosted the recruiter right after they said I was their top candidate" comes back as *withdrawal*, not *self-sabotage*.
- LLM comparison  
An open 4B-parameter LLM (Qwen3) prompted with my labeling guide reached 54% top-1 and 76% top-3 accuracy, the best first guess of any approach. The same model with one-line definitions scored 10 points lower on top-3, so better label definitions mattered more than a bigger model.
- Honest limits  
The free in-browser model is about 24 points less accurate than BART on top-3. The dataset is small and began as an LLM draft, and it hasn't been reviewed by mental-health professionals. My next steps are redesigning the labels, collecting more human-written examples, and hosting the full model.

[Read the full research report](https://github.com/catapplesofa/emotiondecoder/blob/main/eval/REPORT.md)

## Outcome
Emotion Decoder was showcased as a Mindful Makers creation.  
[Try it live](https://catapplesofa.github.io/emotiondecoder/) · [View source code](https://github.com/catapplesofa/emotiondecoder)

The live demo runs entirely in your browser, so your words never leave your device. The first visit downloads a small model (about 96 MB).
