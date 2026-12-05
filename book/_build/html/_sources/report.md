# Chương 4: Báo cáo Tổng hợp, Phân tích So sánh & Thảo luận

## 4.1. Tổng kết Quy trình Thực nghiệm

Đồ án đã hoàn thiện quy trình tiền xử lý dữ liệu dựa trên kiểm định thống kê trên hai miền dữ liệu trọng tâm: **Dữ liệu dạng bảng** (*Rain in Australia*, $145,460$ bản ghi, $23$ thuộc tính) và **Dữ liệu văn bản** (*IMDB 50K Movie Reviews*, $50,000$ mẫu bình luận). Toàn bộ quyết định lựa chọn thuật toán ở mỗi công đoạn đều được chứng minh bằng số liệu định lượng và kiểm định giả thuyết thống kê.

---

## 4.2. Bảng Đối chiếu Tổng hợp Các Kỹ thuật Tiền xử lý

| Công đoạn Tiền xử lý | Kỹ thuật Tốt nhất | Bằng chứng Định lượng | Lý giải Chuyên sâu |
| :--- | :--- | :--- | :--- |
| **Điền khuyết (Tabular)** | MICE (`IterativeImputer`) & $k$-NN ($k=10$) | RMSE tái tạo thấp nhất ($\approx 0.54$ vs. $1.00$ của Mean) | Khai thác tương quan vật lý đa biến giữa nhiệt độ, áp suất, độ ẩm thay vì thay bằng hằng số đơn biến làm méo phương sai. |
| **Phát hiện ngoại lai** | Isolation Forest ($c=0.05$) & LOF ($k=20$) | Jaccard $J \approx 0.45$ với IQR/Z-score; KS $D < 0.025$ | IsoForest tách lọc hiệu quả cực trị biên toàn cục; LOF bổ sung khả năng phát hiện bất thường mật độ cục bộ. |
| **Chuẩn hóa dữ liệu** | `RobustScaler` & `QuantileTransformer` | Giảm mạnh thống kê Levene's $W$ trên biến lệch nặng | Kháng ngoại lai trên biến lệch cực đại (`Rainfall` Skewness $9.89$), đồng nhất hóa phương sai giữa các thuộc tính. |
| **Mã hóa phân loại** | Binary Encoding (`Location`) + OOF Target Encoding | Nén $49 \to 6$ cột; $\text{Max VIF} < 1.5$ | Tránh bùng nổ số chiều của One-Hot, tránh bẫy biến giả ($\text{VIF} \to \infty$) và triệt tiêu *target leakage*. |
| **Xử lý mất cân bằng** | SMOTE / Random Under-sampling (trên Train) | Recall lớp thiểu số tăng từ $0.48 \to 0.75$ | Tách Train/Test trước khi resample giúp đánh giá trung thực khả năng tổng quát hóa trên phân phối thực tế. |
| **Tokenization (Text)** | Subword BPE (`vocab_size=10,000`) | $\text{OOV Rate} \approx 0\%$; độ dài trung bình $\sim 275$ | Giải quyết triệt để từ hiếm/lỗi chính tả mà không làm phình độ dài chuỗi như Character-level. |
| **Chuẩn hóa hình thái** | WordNet Lemmatizer | Collision Rate $\approx 15\%$ (thấp hơn Porter $\sim 30\%$) | Quy từ về dạng nguyên thể có nghĩa dựa trên từ điển hình thái, tránh gộp nhầm từ khác nghĩa (*over-stemming*). |
| **Biểu diễn văn bản** | TF-IDF Bigram `(1, 2)` & Sentence Transformer | Silhouette & Linear SVM F1 vượt trội BoW | Bigram bảo toàn cụm phủ định (*"not good"*); Sentence Transformer nắm bắt ngữ nghĩa sâu nhờ Self-Attention. |

---

## 4.3. Thảo luận Các Bẫy Phương pháp luận (Methodological Pitfalls)

1. **Rò rỉ dữ liệu (Data Leakage) trong Pipeline:** Mọi tham số thống kê (trung vị, độ lệch chuẩn, mô hình hồi quy MICE, từ điển BPE/TF-IDF, và đặc biệt là thuật toán nội suy SMOTE/ADASYN) đều phải được ước lượng **chỉ trên tập huấn luyện (`Train`)** sau khi đã tách riêng tập kiểm tra (`Test`). Việc áp dụng SMOTE trước `train_test_split` tạo ra các cặp điểm láng giềng nội suy xuyên ranh giới Train–Test, làm sai lệch kết quả đánh giá.
2. **Xóa mù quáng Stop Words trong Phân tích Cảm xúc:** Các bộ stop words mặc định chứa nhiều từ phủ định (`not`, `no`, `never`, `didn't`). Loại bỏ chúng làm đảo ngược cực tính ngữ nghĩa của câu, do đó cần giữ lại nhóm từ phủ định kết hợp với $n$-gram bậc 2.
3. **Đánh đổi giữa Tính diễn giải và Năng lực Ngữ nghĩa:** Các biểu diễn thưa như TF-IDF Bigram có chi phí tính toán thấp và cho phép truy xuất trực tiếp trọng số từng từ khóa đóng góp vào quyết định phân loại, trong khi Dense Embedding từ Sentence Transformer (`all-MiniLM-L6-v2`) vượt trội về khả năng hiểu ngữ cảnh đồng nghĩa nhưng đòi hỏi tài nguyên tính toán cao hơn.
