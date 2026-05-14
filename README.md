# Self-Attention cGAN ile Dermoskopik Görüntü Sentezi ve Melanom Sınıflandırması

## Proje Hakkında
ISIC 2018 Task 3 veri setindeki sınıf dengesizliği problemini ele almak amacıyla 
Self-Attention mekanizmalı Conditional GAN (cGAN) kullanılarak azınlık sınıflar için 
sentetik dermoskopik görüntüler üretilmiş ve sınıflandırma performansına etkisi değerlendirilmiştir.

## Grup Bilgisi
- **Grup No:** 9
- Bilgisayar Mühendisliği, Eskişehir Osmangazi Üniversitesi

## Yöntem
- Baseline: ResNet50 (20 epoch, weighted cross entropy loss)
- cGAN: Self-Attention mekanizmalı, 50 epoch, 64x64 çözünürlük
- GAN-Augmented V1: Baseline fine-tune (lr=1e-5, 10 epoch)
- GAN-Augmented V2: Weighted loss + layer4+fc fine-tune

## Sonuçlar

| Model | Accuracy | Macro F1 | AUC-ROC |
|-------|----------|----------|---------|
| Baseline ResNet50 | 0.863 | 0.804 | 0.976 |
| GAN-Augmented V1 | **0.883** | **0.823** | **0.976** |
| GAN-Augmented V2 | 0.824 | 0.767 | 0.974 |

## Veri Seti
ISIC 2018 Task 3 — 10.015 dermoskopik görüntü, 7 sınıf

## Teknolojiler
- Python, PyTorch, torchvision
- ResNet50, Conditional GAN, Self-Attention
- Google Colab, Tesla T4 GPU

## Klasör Yapısı
├── notebooks/         # Colab notebook
├── outputs/           # Grafikler ve görseller
├── report/            # IEEE raporu
└── README.md
