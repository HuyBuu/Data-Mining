# Đồ án Thực hành Khai phá Dữ liệu: Tiền xử lý Dữ liệu (Data Preprocessing)

## 1. Thông tin Sinh viên
- **Họ và tên:** [Nhập Họ và Tên của bạn]
- **MSSV:** [Nhập MSSV của bạn]
- **Lớp:** [Nhập Mã lớp học phần]
- **Môn học:** Khai phá dữ liệu (Data Mining) — Bộ môn Khoa học Máy tính, Trường ĐH Khoa học Tự nhiên, ĐHQG-HCM
- **Link Jupyter Book (GitHub Pages):** `https://<username>.github.io/<repo-name>/`

---

## 2. Tổng quan Đồ án & Lựa chọn Dữ liệu

Đồ án thực hiện quy trình phân tích thống kê khám phá (EDA), thiết kế pipeline tiền xử lý có kiểm soát và đánh giá tác động định lượng qua các kiểm định giả thuyết thống kê trên hai loại dữ liệu:

### Phần (a): Dữ liệu dạng bảng — *Rain in Australia (`weatherAUS`)*
- **Nguồn dữ liệu công khai:**
  - Kaggle: [Weather Dataset Rattle Package](https://www.kaggle.com/datasets/jsphyg/weather-dataset-rattle-package)
  - Hugging Face Mirror: [jlh/weather-aus](https://huggingface.co/datasets/jlh/weather-aus)
- **Đặc điểm tập dữ liệu:**
  - **Số lượng mẫu:** 145,460 bản ghi ($\ge 10,000$ bản ghi).
  - **Số lượng thuộc tính:** 23 thuộc tính ($\ge 10$ thuộc tính), kết hợp 16 thuộc tính số (`MinTemp`, `MaxTemp`, `Rainfall`, `Evaporation`, `Sunshine`, `Pressure9am`,...) và 6 thuộc tính phân loại (`Location` với 49 thành phố — thỏa mãn điều kiện *high-cardinality* $> 20$ giá trị cho Binary Encoding; `WindGustDir`, `WindDir9am`, `WindDir3pm`, `RainToday`) cùng biến mục tiêu `RainTomorrow` (mất cân bằng lớp ~77.6% No / ~22.4% Yes).
  - **Tỉ lệ giá trị thiếu:** Nhiều thuộc tính có tỉ lệ khuyết $\ge 5\%$ như `Sunshine` (~48.0%), `Evaporation` (~43.2%), `Cloud3pm` (~40.8%), `Cloud9am` (~38.4%), `Pressure9am` (~10.3%).

### Phần (b): Dữ liệu văn bản — *IMDB Dataset of 50K Movie Reviews*
- **Nguồn dữ liệu công khai:**
  - Hugging Face Datasets: [stanfordnlp/imdb](https://huggingface.co/datasets/stanfordnlp/imdb)
  - Kaggle: [IMDB Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews)
- **Đặc điểm tập dữ liệu:**
  - **Số lượng mẫu:** 50,000 bình luận phim ($\ge 10,000$ mẫu), cân bằng 2 nhãn cảm xúc (`pos`: 25,000; `neg`: 25,000).
  - **Đặc trưng ngôn ngữ:** Chứa nhiễu thực tế từ web (thẻ HTML `<br />`, URL, ký tự đặc biệt), cấu trúc phủ định phức tạp và phân phối từ vựng tuân theo định luật Zipf.

---

## 3. Cấu trúc Thư mục Dự án

```text
MSSV/
├── .github/workflows/deploy-book.yml   # Tự động hóa build & deploy lên GitHub Pages
├── README.md                           # Tổng quan, thông tin sinh viên, hướng dẫn cài đặt & build
├── requirements.txt                    # Danh sách thư viện và phiên bản cụ thể
├── book/                               # Mã nguồn cuốn Jupyter Book
│   ├── _config.yml                     # Cấu hình Jupyter Book
│   ├── _toc.yml                        # Cấu trúc mục lục cuốn sách
│   ├── index.md                        # Trang mở đầu giới thiệu toàn bộ đồ án
│   ├── 01_EDA_tabular.ipynb            # Phần (a): EDA chuyên sâu & Kiểm định thống kê dữ liệu bảng
│   ├── 02_preprocessing_tabular.ipynb  # Phần (a): Pipeline tiền xử lý & Đánh giá định lượng dữ liệu bảng
│   ├── 03_text_preprocessing.ipynb     # Phần (b): Text EDA, Pipeline NLP & Đánh giá biểu diễn văn bản
│   └── report.md                       # Báo cáo tổng hợp: Phân tích so sánh, thảo luận & kết luận
└── data/
    ├── raw/                            # Dữ liệu thô tự động tải từ Hugging Face/Mirror (không push lên Git)
    └── processed/                      # Dữ liệu sau tiền xử lý
```

---

## 4. Hướng dẫn Cài đặt Môi trường & Build Jupyter Book

### Bước 1: Tạo môi trường ảo và cài đặt thư viện
```bash
python -m venv venv
source venv/bin/activate        # Trên Windows: venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

### Bước 2: Chạy kiểm tra toàn bộ Notebook (đảm bảo không lỗi runtime)
Dữ liệu sẽ được tự động tải về thư mục `data/raw/` khi chạy cell đầu tiên của mỗi notebook. Bạn có thể thực thi toàn bộ notebook bằng lệnh:
```bash
jupyter nbconvert --to notebook --execute --inplace book/01_EDA_tabular.ipynb
jupyter nbconvert --to notebook --execute --inplace book/02_preprocessing_tabular.ipynb
jupyter nbconvert --to notebook --execute --inplace book/03_text_preprocessing.ipynb
```

### Bước 3: Build cuốn Jupyter Book
```bash
jupyter-book build book/
```
Kết quả HTML tĩnh sẽ được sinh tại `book/_build/html/index.html`.

### Bước 4: Xuất bản lên GitHub Pages
1. Đẩy toàn bộ mã nguồn (trừ dữ liệu thô lớn trong `data/raw/`) lên repository GitHub cá nhân.
2. Chạy lệnh xuất bản thủ công bằng `ghp-import`:
   ```bash
   ghp-import -n -p -f book/_build/html
   ```
   *(Hoặc bật **GitHub Actions** trong mục Settings $\rightarrow$ Pages $\rightarrow$ Source: GitHub Actions để workflow `.github/workflows/deploy-book.yml` tự động build và deploy mỗi khi push code).*
