# Malaria Detection — CNN with Explainable AI

Deep learning classification pipeline trained on the **NIH Malaria Cell Images dataset** to detect parasitized vs. uninfected red blood cells, featuring **Grad-CAM** saliency maps for visual explainability.

## Team (2C18, Jan–May 2026)

- Keshav Aggarwal (`1024030234`)
- Harshine Singh (`1024030232`)
- Simerose Kaur (`1024030248`)
- Harleen Kaur (`1024030249`)

## Dataset

- **Source:** [NIH Malaria Datasets](https://ceb.nlm.nih.gov/repositories/malaria-datasets)
- **Samples:** `27,558` thin blood smear cell images (`13,779` Parasitized, `13,779` Uninfected)
- **Split:** `70%` train / `15%` validation / `15%` test (`1,723` total batches)
- **Preprocessing:** `224 × 224 × 3` RGB resizing, `[0, 1]` normalization, class weights, and augmentation (rotation, zoom, horizontal flip)

## Models Compared

- **MobileNetV2** (transfer learning + fine-tuning)
- **EfficientNet-B0**
- **EfficientNet-B2**

## Highlighted Results (MobileNetV2 — from Project Slides)

- **Validation (fine-tuned):** Accuracy `94.60%`, AUC `0.9903`, Precision `91.94%`, Recall `97.83%`
- **Test set (`4,134` samples):** Accuracy `96%` (Macro F1 `0.96` — Parasitized F1 `0.95`, Uninfected F1 `0.96`)
- **Explainability:** Grad-CAM heatmaps highlight parasite-affected intracellular regions to support clinical review.

## Repository Structure

```text
malaria-detection-cnn-xai/
├── notebooks/
│   ├── Model.ipynb
│   ├── EfficentNetB2PreRun.ipynb
│   ├── MobileNetV2PreRun.ipynb
│   └── Online Run B0 B2.ipynb
├── figures/
│   └── output.png
├── docs/
│   └── presentation.pptx
└── README.md
```

## Trained Weights

Local `.keras` model checkpoints (`~55.6 MB` each) are excluded via `.gitignore` to keep git history lightweight. Upload them via **GitHub Releases** or **Hugging Face Hub** if distributing pre-trained weights.
