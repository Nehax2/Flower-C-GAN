# 🌸 Species-Conditioned Flower Image Generator

![Python](https://img.shields.io/badge/Python-3-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-cGAN-ee4c2c)
![Dataset](https://img.shields.io/badge/Dataset-Oxford%20Flowers%20102-green)

A Conditional GAN built from scratch in PyTorch. Pick a flower class and the model generates new 64×64 images for it.

*Built for a Generative AI jury project (Problem Statement 53).*

## ✨ Highlights
- Class-conditioned generator and discriminator using label embeddings
- Mismatched-label penalty, so the discriminator checks the class as well as realism
- Exploratory data analysis of Oxford Flowers 102
- Interactive `ipywidgets` panel for generating samples

## 🧠 How it works

```mermaid
flowchart LR
    Z[Noise, 100-d] --> G[Generator]
    Y[Class label] --> G
    G --> F[Fake image 64×64]
    F --> D[Discriminator]
    R[Real image] --> D
    Y --> D
    D --> O[Real or fake?]
```

## ⚙️ Training setup

| Setting | Demo run | Full run |
|---|---|---|
| Classes | 5 | 102 |
| Images (all three splits) | 594 | 8,189 |
| Epochs | 15 | 40 |
| Learning rate | 0.0002 | 0.00025 |

Both use 64×64 images, batch size 64, binary cross-entropy with logits and Adam (betas 0.5, 0.999).

## 📊 Results

Samples from the full run, showing the first 5 of the 102 classes. Each row is one class and each column a different noise sample.

![Generated flower grid](images/generated_grid.png)

The classes differ clearly in colour and shape, and samples vary within a class. Fine petal detail is still soft at this resolution.

### Training losses

![Generator and discriminator loss curves](images/loss_curve.png)

The generator loss drops sharply at first. After about epoch 10 it rises while the discriminator loss falls, which suggests the discriminator is gradually gaining the upper hand.

## 🚀 Run it
1. Open `FLOWER_GEN.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Select a GPU runtime.
3. Run the cells in order. The dataset downloads automatically.

The full 102-class training is in the last code cell.

## 🔭 Next steps
- Train for 100+ epochs at a higher resolution
- Improve sample diversity and stability (for example, with DiffAugment or a WGAN-GP loss)
- Measure image quality with FID on held-out data

## 📝 Notes
- The YOLOv8 cells use COCO weights, which have no flower class, so their scores do not measure flower quality.
