# Phân loại Động vật (Animal Classification) - 10 loài

Dự án này sử dụng Deep Learning để phân loại 10 loài động vật khác nhau dựa trên bộ dữ liệu **Animals-10**. Mô hình được xây dựng trên nền tảng TensorFlow/Keras và tối ưu hóa để chạy trên Google Colab.

## 1. Bộ dữ liệu (Dataset)
Bộ dữ liệu được sử dụng là **Animals-10** từ Kaggle: [Kaggle Animals-10 Dataset](https://www.kaggle.com/datasets/alessiocorrado99/animals10).

Bộ dữ liệu bao gồm 10 lớp động vật:
* Chó (cane), Ngựa (cavallo), Voi (elefante), Bướm (farfalla), Gà (gallina), Mèo (gatto), Bò (mucca), Cừu (pecora), Sóc (scoiattolo), Nhện (ragno).

## 2. Yêu cầu hệ thống
* Tài khoản Google để sử dụng Google Colab.
* GPU (Khuyên dùng để huấn luyện nhanh hơn).
* Thư viện Python: `numpy`, `pandas`, `opencv-python`, `matplotlib`, `tensorflow`, `scikit-learn`, `tqdm`.

## 3. Hướng dẫn cài đặt và sử dụng

### Bước 1: Chuẩn bị dữ liệu trên Google Drive
1. Tải bộ dữ liệu từ Kaggle về máy tính.
2. Giải nén và tải thư mục `raw-img` lên Google Drive của bạn theo đường dẫn:
   `MyDrive/Animal_Classification/raw-img`
   *(Lưu ý: Bạn có thể thay đổi đường dẫn này trong code tại biến `base_path`)*.

### Bước 2: Chạy Notebook trên Google Colab
1. Mở file `animal_classification.ipynb` bằng Google Colab.
2. Thực hiện kết nối với Google Drive bằng cách chạy cell đầu tiên:
   ```python
   from google.colab import drive
   drive.mount('/content/gdrive')
