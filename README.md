# Automatyczna delineacja pól uprawnych z wykorzystaniem SAM 2

Projekt z pracy inżynierskiej poświęcony automatycznej delineacji (wydzielaniu granic) pól uprawnych na zobrazowaniach satelitarnych i lotniczych przy użyciu modelu **Segment Anything Model 2 (SAM 2)**.

## Opis projektu

Celem projektu było zbadanie skuteczności modelu SAM 2 w automatycznym wyznaczaniu granic pól uprawnych oraz ocena wpływu:
- dotrenowania modelu na zbiorze **Fields of The World**,
- rozmiaru modelu (Tiny, Small, Base+, Large),
- rozdzielczości przestrzennej zobrazowań.


## Dane wykorzystane w analizie

| Źródło danych       | Rozdzielczość | Typ                |
|---------------------|---------------|--------------------|
| NAIP                | 0.6 m         | Lotnicze (RGBN)    |
| Sentinel-2          | 10 m          | Satelitarne        |
| Landsat 8           | 30 m          | Satelitarne        |
| ESA WorldCereal     | 10 m          | Dane referencyjne  |
| Fields of The World | -             | Dane treningowe    |

## Metodyka
![Workflow](images/workflow.png)

1. Dotrenowanie (fine-tuning) modeli SAM 2 na zbiorze Fields of The World
2. Segmentacja zobrazowań przy użyciu modeli podstawowych i dotrenowanych
3. Porównanie wyników z danymi referencyjnymi ESA WorldCereal
4. Ocena dokładności za pomocą metryki **IoU (Intersection over Union)**
   ![IoU](images/IoU.png)
6. Analiza wpływu rozdzielczości i rozmiaru modelu na dokładność oraz czas przetwarzania



## Główne wyniki

- Dotrenowane modele osiągały wyraźnie wyższą dokładność niż wersje podstawowe (szczególnie na Sentinel-2 – ok. 95% IoU).
- Modele dotrenowane generowały spójniejsze poligony (mniej wewnętrznych podziałów pól).
- Wyższa rozdzielczość (NAIP) dawała lepszą szczegółowość, ale znacząco zwiększała czas obliczeń.
- Najlepszy kompromis dokładność/czas uzyskano na danych Sentinel-2 przy dotrenowanych modelach.

## Przykładowe wyniki dla Sentinel-2

![Porównanie segmentacji Sentinel-2](images/comparison_sentinel.png)

![Dokładność IoU Sentinel-2](images/accuracy.png)

## Technologie
![Technologie](images/technologies.png)

- **Model:** Segment Anything Model 2 (SAM 2)
- **Biblioteki:** `samgeo`, `geemap`, PyTorch
- **Platforma:** Google Earth Engine
- **Język:** Python

