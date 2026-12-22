<h2 align="center">Nathan Sankaran</h2>

<p align="center">
Data scientist and ML engineer · MS in Data Science, University at Buffalo (December 2026)<br>
I build ML systems and check whether their results actually hold up.<br>
Open to data science, ML engineering and AI engineering roles.
</p>

<p align="center">
<a href="https://www.swaminathansankaran.com">Website</a> ·
<a href="https://www.linkedin.com/in/swaminathan-sankaran-02643524b/">LinkedIn</a> ·
<a href="https://www.swaminathansankaran.com/assets/swaminathan_resume.pdf">Résumé (PDF)</a>
</p>

---

Most of my projects end with the same question: does the result still hold up under a fair test, in a later year, or after a closer look at the data?

## Selected projects

### [Who actually sees the ad?](https://github.com/jinnn11/criteo-exposure-uplift)

Ad-targeting models are meant to find the people an ad will persuade. On Criteo's 14-million-user ad experiment, I found they mostly find the people who will actually be shown an ad: a simple model that predicts only that gets about 84% of the best model's gain. I also showed that a common "correction" to the ad's measured lift may be removing real effect. [Live demo](https://jinnn11.github.io/criteo-exposure-uplift/)

`Python` `LightGBM` `Causal inference` `A/B testing`

### [Honest price ranges for a home-value model](https://github.com/jinnn11/cook-county-avm-conformal)

I built a home-value model on about 397,000 Cook County sales and tested whether its 90% price ranges held up on the following year's sales. On average they did. For the cheapest tenth of homes, though, the sale price landed inside the range only 61% of the time, against 97% for the priciest. [Live demo](https://jinnn11.github.io/cook-county-avm-conformal/)

`Python` `LightGBM` `Conformal prediction` `Model validation`

### [Can LLMs read an earnings release without mistakes?](https://github.com/jinnn11/sec-earnings-bench)

A benchmark that grades nine LLMs on pulling revenue, net income and EPS out of earnings releases, checked against what each company filed with the SEC. Open models mostly slipped on units, and a simple change to the reply format cut their errors by 65%. A small open model I fine-tuned went from 89% to 99% correct on companies it had never seen.

`Python` `PyTorch` `LoRA fine-tuning` `vLLM` `LLM evaluation`

### [An LLM agent for SEC earnings releases](https://github.com/jinnn11/sec-filings-agent)

An agent that answers questions like "how much did net income change between two quarters?" by searching, reading and calculating across 4,711 earnings releases. It got 99% of 1,000 test questions right, against 58% for the usual one-search approach (RAG) with the same model. [Live demo](https://jinnn11.github.io/sec-filings-agent/)

`Python` `LLM agents` `Tool calling` `Hybrid search`

### [Two-stage video recommender](https://github.com/jinnn11/kuairec-two-stage)

A recommender built on KuaiRec, a rare dataset in which 1,411 users watched nearly every one of 3,327 videos, so you can check how recommenders are usually tested. The usual test on logged data picked the wrong model and overstated the ranking model's gain more than 13-fold.

`Python` `PyTorch` `LightGBM` `FastAPI` `Recommender systems`

### [When should a model be retrained?](https://github.com/jinnn11/drift-aware-mlops-pipeline)

I replayed 36 months of Lending Club loans, with outcomes arriving one to six months late. Retraining every quarter kept about as much value as retraining every month, with a third of the retrains, while drift alarms fired almost every month and added nothing. The repo also has the serving and retraining pipeline I built.

`Python` `XGBoost` `FastAPI` `Airflow` `MLflow` `Evidently` `Docker`

### [Are US electricity demand forecasts getting worse?](https://github.com/jinnn11/grid-forecast-audit)

A ten-year audit of EIA-930, the standard public source of hourly US grid data. Most of the apparent decline in forecast accuracy came from three errors in the data, which I confirmed against the grid operators' own records. Corrected, the trend is flat.

`Python` `pandas` `Time series` `Data quality`

### [Do segmentation models understand "not" and "left of"?](https://github.com/jinnn11/compositional-grounding-probes)

A two-person course project: we built 914 hand-checked test cases for open-vocabulary segmentation models. When a look-alike object was in the picture, Grounding DINO + SAM got negation right only 21% of the time, and in 152 of its 273 misses it picked the very object the prompt ruled out.

`Python` `PyTorch` `Computer vision` `Vision-language models`

## Earlier work

- [CT scan tamper detection](https://github.com/jinnn11/ct-tamper-classification): a two-person project classifying 3D lung CT patches as real or GAN-tampered.
- [Molecular similarity](https://github.com/jinnn11/molecular-similarity-prediction): molecule embeddings learned from about 292,000 drug-like molecules, compared with similarity ratings on 200 molecule pairs.
