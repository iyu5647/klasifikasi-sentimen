# klasifikasi-sentimen# Tugas 3: Klasifikasi Sentimen Ulasan E-Commerce

**Nama :** Hafizh Akramullah
**NIM  :** 24146054

Klasifikasi sentimen dengan TF-IDF, pembagian data 80:20, dan tiga model: Multinomial Naive Bayes, Logistic Regression, dan SVM (linear).

Dataset: [dipawidia/ecommerce-product-reviews-sentiment](https://huggingface.co/datasets/dipawidia/ecommerce-product-reviews-sentiment), dengan preprocessing yang sama seperti Tugas 2.

## Hasil
| Model | Accuracy | F1-Score |
|---|---|---|
| Naive Bayes | 87,17% | 86,84% |
| Logistic Regression | 88,67% | 88,45% |
| **SVM (Linear)** | **88,93%** | **88,90%** |

## Cara Menjalankan
Buka `Klasifikasi_Sentimen_Ecommerce.ipynb` di Google Colab. Unggah `hasil_preprocessing_sentimen.csv` dari Tugas 2 (opsional, agar lebih cepat), lalu pilih `Runtime > Run all`.
