# Tiền xử lý Dữ liệu: Phân tích Thống kê, Thiết kế Pipeline & Đánh giá Tác động

Chào mừng đến với cuốn **Jupyter Book** tổng hợp toàn bộ quy trình nghiên cứu, cài đặt và đánh giá thực nghiệm cho đồ án **Tiền xử lý dữ liệu** thuộc môn học **Khai phá dữ liệu (Data Mining)**.

---

## Mục tiêu & Triết lý Thiết kế

Tiền xử lý dữ liệu không phải là chuỗi thao tác làm sạch cảm tính mà là một **quy trình kỹ thuật dựa trên bằng chứng thống kê (statistical-driven engineering)**. Mọi quyết định biến đổi dữ liệu trong đồ án này đều tuân thủ chu trình khép kín 3 bước:

1. **Chẩn đoán bằng kiểm định giả thuyết (Hypothesis-Driven Diagnosis):** Sử dụng các kiểm định tham số và phi tham số (D'Agostino-Pearson, Little's MCAR, Mann-Whitney U, Kolmogorov-Smirnov, Levene) để định lượng đặc trưng phân phối và cơ chế nhiễu trước khi can thiệp.
2. **Cài đặt đối chứng có kiểm soát (Controlled Experimentation):** Thiết lập các thí nghiệm so sánh nhiều phương pháp song song (điền khuyết, phát hiện ngoại lai, chuẩn hóa, mã hóa biến phân loại, tách từ, vector hóa) trên cùng một quy chuẩn đánh giá.
3. **Đo lường tác động định lượng (Quantitative Impact Assessment):** Đánh giá chất lượng biến đổi thông qua các thước đo khách quan (RMSE, Jaccard Similarity, VIF, Silhouette Score, Collision Rate, Cross-Validation F1-score, AUC-ROC) và ngăn chặn tuyệt đối rò rỉ dữ liệu (*Data Leakage*).

---

## Cấu trúc Cuốn Book

- **Chương 1 (`01_EDA_tabular`):** Phân tích thống kê khám phá chuyên sâu trên tập dữ liệu khí tượng *Rain in Australia* ($145,460$ bản ghi, $23$ thuộc tính), bao gồm kiểm định phân phối chuẩn, phân tích đa cộng tuyến Pearson/Spearman và kiểm định cơ chế khuyết dữ liệu bằng Little's MCAR test.
- **Chương 2 (`02_preprocessing_tabular`):** Thiết kế và đánh giá định lượng pipeline tiền xử lý dữ liệu bảng: so sánh 5 chiến lược điền khuyết, 4 thuật toán phát hiện ngoại lai, 4 phương pháp chuẩn hóa kèm Levene's test, mã hóa biến phân loại nâng cao kèm VIF, lựa chọn đặc trưng 3 tầng và xử lý mất cân bằng lớp (`[Nâng cao]`).
- **Chương 3 (`03_text_preprocessing`):** Khám phá thống kê ngôn ngữ và pipeline NLP trên tập *IMDB 50K Movie Reviews*, bao gồm kiểm định Mann-Whitney U, phân tích định luật Zipf, chuẩn hóa văn bản từng bước, so sánh 4 chiến lược tokenization (OOV rate), phân tích Mutual Information khi loại bỏ stop words, collision rate của Stemming/Lemmatization, vector hóa (BoW, TF-IDF, Word2Vec) và biểu diễn ngữ nghĩa Sentence Transformer (`[Nâng cao]`).
- **Chương 4 (`report`):** Báo cáo tổng hợp, bảng đối chiếu toàn diện giữa các kỹ thuật, phân tích các bẫy phương pháp luận (*methodological pitfalls*) và đề xuất kiến trúc pipeline tối ưu.
