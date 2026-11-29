# Transfer Learning dengan VGG16 dan ResNet50

Tugas Big Data dan AI, Fathan Fardian Sanum (103012330106).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Fansaa/bigdata-ai-transfer-learning/blob/main/Tugas_Transfer_Learning.ipynb)

Klasifikasi CIFAR-10 memakai VGG16 dan ResNet50 pretrained ImageNet. Setelah baseline ada lima eksperimen, masing-masing mengubah satu variabel.

| Eksperimen | Variabel yang diubah |
|---|---|
| 1 | Preprocessing input dengan `preprocess_input` |
| 2 | Ukuran gambar dari 32x32 ke 96x96 |
| 3 | Augmentasi flip horizontal dan geser acak |
| 4 | Dropout 0.5 di head |
| 5 | Fine-tuning blok terakhir backbone |

## Isi repo

| File | Isi |
|---|---|
| `Tugas_Transfer_Learning.ipynb` | Notebook beserta output hasil run |
| `requirements.txt` | Library untuk run di komputer sendiri |

## Cara run di Google Colab

1. Klik tombol **Open in Colab** di atas.
2. Pilih **Runtime > Change runtime type > T4 GPU**, lalu **Save**.
3. Pilih **Runtime > Run all**.

Dataset CIFAR-10 dan bobot ImageNet otomatis diunduh oleh Keras. Pastikan output sel Setup menampilkan GPU. Kalau isinya kosong, runtime belum memakai GPU.

## Cara run di komputer sendiri

Butuh Python 3.10 sampai 3.12. Tanpa GPU training akan jauh lebih lama.

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook Tugas_Transfer_Learning.ipynb
```

Di Linux atau macOS, aktifkan env dengan `source .venv/bin/activate`. Setelah itu jalankan semua sel dari atas.
