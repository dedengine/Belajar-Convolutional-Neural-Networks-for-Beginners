# Belajar Convolutional Neural Networks for Beginners

Project ini berisi kumpulan notebook pembelajaran dasar neural network dan Convolutional Neural Network (CNN) menggunakan TensorFlow/Keras. Materinya dimulai dari model linear paling sederhana, lalu naik ke klasifikasi gambar Fashion MNIST dengan dense neural network dan CNN.

## Isi Project

| File | Deskripsi |
| --- | --- |
| `model_sederhana.ipynb` | Contoh model neural network sederhana untuk mempelajari relasi linear `y = 2x - 1`. |
| `cnn1.ipynb` | Baseline klasifikasi Fashion MNIST menggunakan layer `Flatten` dan `Dense`. |
| `cnn2.ipynb` | Model CNN untuk Fashion MNIST menggunakan `Conv2D`, `MaxPooling2D`, dan visualisasi aktivasi layer. |

## Teknologi yang Digunakan

- Python 3.10.11
- TensorFlow 2.10.0
- NumPy 1.26.4
- Matplotlib 3.10.9
- Jupyter Notebook / JupyterLab

## Dataset

Notebook `cnn1.ipynb` dan `cnn2.ipynb` menggunakan dataset Fashion MNIST dari `tf.keras.datasets.fashion_mnist`.

Dataset ini berisi gambar grayscale berukuran 28x28 piksel dengan 10 kelas:

- T-shirt/top
- Trouser
- Pullover
- Dress
- Coat
- Sandal
- Shirt
- Sneaker
- Bag
- Ankle boot

Dataset akan diunduh otomatis saat cell `fmnist.load_data()` dijalankan pertama kali.

## Cara Menjalankan

### 1. Clone atau buka folder project

Masuk ke folder project:

```powershell
cd "C:\Users\LOQ\Desktop\Belajar\python\Belajar Convolutional Neural Networks for Beginners"
```

### 2. Aktifkan virtual environment

Project ini sudah memiliki folder `.venv`. Untuk mengaktifkannya di PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Jika ingin membuat environment baru:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install tensorflow==2.10.0 numpy matplotlib jupyter
```

### 3. Jalankan Jupyter

```powershell
jupyter notebook
```

atau:

```powershell
jupyter lab
```

Setelah Jupyter terbuka, jalankan notebook sesuai urutan pembelajaran:

1. `model_sederhana.ipynb`
2. `cnn1.ipynb`
3. `cnn2.ipynb`

## Ringkasan Pembelajaran

### `model_sederhana.ipynb`

Notebook ini memperkenalkan konsep dasar neural network dengan model satu input dan satu output. Model dilatih menggunakan data kecil untuk mempelajari pola linear sederhana.

Topik utama:

- Membuat model `tf.keras.Sequential`
- Menambahkan layer `Dense`
- Compile model dengan optimizer `sgd`
- Training model dengan `model.fit`
- Prediksi nilai baru dengan `model.predict`

### `cnn1.ipynb`

Notebook ini menggunakan Fashion MNIST untuk klasifikasi gambar pakaian dengan neural network sederhana.

Topik utama:

- Load dataset Fashion MNIST
- Menampilkan array piksel dan gambar
- Normalisasi nilai piksel dari 0-255 menjadi 0-1
- Membuat model klasifikasi dengan `Flatten` dan `Dense`
- Training dan evaluasi akurasi model
- Melakukan prediksi pada data test

### `cnn2.ipynb`

Notebook ini melanjutkan eksperimen Fashion MNIST dengan arsitektur CNN.

Topik utama:

- Membuat model dengan `Conv2D`
- Menggunakan `MaxPooling2D` untuk mengurangi dimensi fitur
- Menggabungkan convolutional layer dengan dense layer
- Evaluasi model CNN
- Visualisasi aktivasi layer untuk melihat fitur yang dipelajari model

## Catatan

- Training dilakukan langsung di notebook dan model belum disimpan ke file.
- Hasil akurasi bisa berbeda tergantung environment dan proses training.
- Jika menjalankan notebook dari awal, pastikan semua cell dijalankan berurutan agar variabel seperti `training_images`, `test_images`, `labels`, dan `model` tersedia.
- Folder `.venv` adalah virtual environment lokal dan biasanya tidak perlu diunggah ke repository.

## Struktur Project

```text
.
├── cnn1.ipynb
├── cnn2.ipynb
├── model_sederhana.ipynb
└── README.md
```

