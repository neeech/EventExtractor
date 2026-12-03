# Event Extractor

[Versión en español](README.es.md)

This thesis explores how well language models recognize events in historical documents and identify who was involved. It compares Gemini 2.5 Flash and three Gemma 3 models on the same 52 Spanish-language documents from Mexico's Angelus project.

## Evaluation

Each model identifies captures and killings and records the date, place, victims and perpetrators for each event. A document can describe several events, so the evaluation pairs predictions with reference events one to one. Only pairs of the same type can earn credit. Precision, recall and F1 measure how well the four fields match. [Scoring code](evaluar.py)

## Results

**Gemini 2.5 Flash had the highest overall F1 (0.748).** Larger Gemma 3 models scored higher than smaller ones. These results cover two event types in a single collection.

A meeting report from Monterrey illustrates one false positive. Participants called for missing people to be accounted for, and Gemini counted the appeal itself as a capture. [Meeting report](data/1.json) · [Gemini prediction](resultados/gemini-2.5-flash/1.json)

### Overall comparison

![F1 Score Comparison](resultados/charts/f1_score_comparison.png)

### F1 by field

<div style="display: flex; flex-wrap: wrap; gap: 10px;">
  <img src="resultados/charts/f1_score_FECHA.png" width="45%" />
  <img src="resultados/charts/f1_score_LUGAR.png" width="45%" />
  <img src="resultados/charts/f1_score_VICTIMAS.png" width="45%" />
  <img src="resultados/charts/f1_score_VICTIMARIOS.png" width="45%" />
</div>

## Reproduce the scores

From the repository root, run the following commands to score the saved Gemini predictions. For another model, use its directory name under `resultados/`.

```sh
python -m pip install numpy scipy
python evaluar.py --modelo gemini-2.5-flash
```
