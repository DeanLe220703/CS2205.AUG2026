# CS2205.AUG2026

## Kiểm chứng theo cụm bằng mô hình thị giác ngôn ngữ để đếm đối tượng theo truy vấn văn bản trên ảnh đa lớp

*Cluster-Level Verification with Vision-Language Models for Text-Prompted Object Counting in Multi-Class Images*

Đồ án cuối kỳ môn **CS2205, Phương pháp luận nghiên cứu khoa học**, lớp CS2205.AUG2026, Trường Đại học Công nghệ Thông tin, ĐHQG-HCM.

- **Học viên:** Lê Thuận Hiếu
- **Giảng viên:** PGS.TS. Lê Đình Duy

> Repo này chứa **đề cương nghiên cứu**, tức là kế hoạch, chưa phải kết quả. Các con số dưới đây được lấy từ những bài báo đã công bố hoặc là số ước tính để lập kế hoạch.

---

## Tài liệu nộp

| Sản phẩm | Liên kết |
|---|---|
| Đề cương nghiên cứu | [Xem PDF](LeThuanHieu-CS2205.AUG2026.DeCuong.FinalReport.Doc.pdf) |
| Slide thuyết trình | [Xem PDF](LeThuanHieu-CS2205.AUG2026.DeCuong.FinalReport.Slide.pdf) |
| Poster A3 | [Xem PDF](LeThuanHieu-CS2205.AUG2026.DeCuong.FinalReport.Poster.pdf) |
| Video thuyết trình | [Xem trên YouTube](https://www.youtube.com/watch?v=3PHypTk_Hh0) |

---

## Bài toán

**Đếm đối tượng theo truy vấn văn bản** (text-prompted object counting) được nghiên cứu trên ảnh chứa hai loại đối tượng, gọi là hai lớp, trong khi người dùng chỉ yêu cầu đếm một lớp.

- **Đầu vào:** một ảnh và một truy vấn văn bản, tức cụm danh từ tiếng Anh ngắn gọi tên một trong hai lớp, có thể kèm màu sắc, kích thước hoặc tên biến thể. Truy vấn dạng câu đầy đủ hoặc có quan hệ không gian không được xét.
- **Đầu ra:** số lượng và vị trí của các đối tượng thuộc lớp được yêu cầu.

Ví dụ: ảnh có cả nắp chai đỏ lẫn nắp chai xanh, truy vấn là *"red bottle caps"*. Đầu ra là số lượng và vị trí từng nắp **đỏ**. Nắp xanh là đối tượng gây nhiễu, không được đếm.

## Vấn đề

- **Bộ đếm hay đếm nhầm lớp.** PrACo [3] cho thấy khi ảnh chứa hai lớp, nhiều bộ đếm thường đếm lớp chiếm đa số thay vì lớp được yêu cầu.
- **Vấn đề cũng xuất hiện trên ảnh thực tế.** Mỗi ảnh của PairTally [4] chứa hai lớp, khác danh mục (INTER) hoặc cùng danh mục nhưng khác màu sắc, hình dạng hay kích thước (INTRA). Trong 32,9% trường hợp, CountGD [1] (chỉ dùng văn bản) đếm ra số gần tổng cả hai lớp hơn là gần số đúng.
- **Để mô hình thị giác ngôn ngữ (VLM) tự đếm cũng không tốt hơn.** Khi chỉ dùng văn bản trên PairTally, CountGD có sai số tuyệt đối trung bình (MAE) là **50,32**, còn bốn VLM trọng số mở 7-16 tỷ tham số có MAE trong khoảng **54,67-65,15**.

## Research Gaps

Các vị trí mà bộ đếm nghi có đối tượng được gọi là **ứng viên**. Để kiểm tra lại ứng viên, mỗi nghiên cứu trước chủ yếu xét một cấp:

- **từng cụm:** lọc cụm ứng viên bằng CLIP [5];
- **từng ứng viên:** đặt câu hỏi đúng hay sai, trong bài toán tìm đối tượng theo mô tả [6];
- **toàn ảnh:** rà soát toàn ảnh rồi chỉnh khung bao bằng mô hình đa phương thức đóng [7].

Đến tháng 12 năm 2026, chưa ghi nhận nghiên cứu nào so sánh các cấp này trên ảnh đa lớp với cùng tập ứng viên và cùng một VLM trọng số mở.

## Ý tưởng: kiểm chứng theo cụm

![Quy trình kiểm chứng theo cụm (C5)](assets/pipeline.png)

*Hình 1. Kiểm chứng theo cụm (cấu hình C5), minh họa với truy vấn "white poker chips".*

1. **Sinh ứng viên:** CountGD++ [2] chạy ở ngưỡng tin cậy thấp để ít bỏ sót, nên cả hai lớp đều được đề xuất.
2. **Phân cụm:** các ứng viên cùng loại thường trông giống nhau, nên chúng được gom cụm theo đặc trưng thị giác.
3. **Kiểm chứng bằng VLM:** Qwen3-VL-8B [8] được hỏi k đại diện của mỗi cụm (mặc định k = 3) có thuộc lớp được yêu cầu hay không.
4. **Giữ, loại hoặc tách:** cụm được giữ nếu mọi câu trả lời đều là "có", bị loại nếu đều là "không", và được tách nhỏ để kiểm tra tiếp nếu có cả "có" lẫn "không".
5. **Đếm:** số đếm cuối cùng là số ứng viên trong các cụm được giữ.

Không mô hình nào cần huấn luyện thêm. Vì chỉ vài đại diện của mỗi cụm được kiểm chứng, mỗi ảnh ước tính cần khoảng **25** lượt gọi VLM, so với khoảng **160** lượt nếu kiểm chứng từng ứng viên.

Đề tài không đề xuất bộ đếm mới. Đóng góp kỳ vọng là so sánh có kiểm soát giữa các cấp kiểm chứng và phân tích nguồn gốc sai số còn lại.

---

## Câu hỏi nghiên cứu và mục tiêu

| | Câu hỏi | Mục tiêu |
|---|---|---|
| **MT1** | Sai số giảm bao nhiêu khi kiểm chứng theo nhãn thật (đáp án gán sẵn)? | Xây dựng quy trình chẩn đoán lỗi trên PairTally và đo mức giảm sai số khi cụm được giữ hoặc loại theo nhãn thật. |
| **MT2** | Nên kiểm chứng ở cấp nào khi xét cả chi phí? | Xây dựng bước kiểm chứng theo cụm bằng một VLM trọng số mở và so sánh trong điều kiện có kiểm soát với các cấp kiểm chứng khác về sai số và chi phí. |
| **MT3** | Sai số còn lại bắt nguồn từ đâu? | Phân tích nguồn gốc phần sai số còn lại và xác định thành phần cần cải thiện tiếp theo. |

---

## Thiết kế thực nghiệm

**Dữ liệu.** PairTally [4] gồm 681 ảnh và 97 cặp lớp. Mỗi ảnh được truy vấn một lần bằng cụm từ của lớp chính do PairTally chỉ định. Khoảng 100 ảnh được tách làm tập **dev** để cố định mọi ngưỡng và tham số trước khi chạy trên khoảng 580 ảnh **test** còn lại. Các ảnh cùng một cặp lớp luôn nằm trong cùng một tập.

**Các cấu hình.** Mỗi cấu hình đối chứng trả lời một câu hỏi:

| Cấu hình | Mô tả | Câu hỏi được trả lời |
|---|---|---|
| **N** | Luôn đoán một con số cố định lấy từ tập dev | C5 có tốt hơn cách đoán này không? |
| **O** | Bộ kiểm chứng lý tưởng (oracle) giữ hoặc loại theo nhãn thật, ở cấp cụm và cấp từng ứng viên | Kiểm chứng theo nhãn thật giảm được bao nhiêu sai số? |
| **C1** | CountGD và CountGD++ chỉ dùng cụm từ, có chỉnh ngưỡng | Chỉ chỉnh ngưỡng đã đủ chưa? |
| **C2** | Lọc các cụm của C5 theo điểm CLIP, tương tự DAVE [5] | Có cần VLM không? |
| **C3** | VLM xem toàn ảnh có đánh dấu các cụm rồi chọn cụm cần giữ | Xem toàn ảnh có đủ không? |
| **C4** | VLM kiểm chứng từng ứng viên, trên khoảng 100 ảnh test | Gom cụm làm tăng bao nhiêu sai số? |
| **C5** | VLM kiểm chứng vài đại diện mỗi cụm rồi giữ, loại hoặc tách cụm | **Cấu hình đề xuất** |
| **C6** | VLM tự đếm trên toàn ảnh | Có cần đến bộ đếm không? |

C1 còn được báo cáo ở ngưỡng tốt nhất trên chính tập test, cố ý tạo lợi thế cho C1 để so sánh chặt chẽ hơn.

**Cách đánh giá.**

- **Độ đo:** MAE, chênh lệch sai số trên từng ảnh, số lượt gọi VLM và thời gian xử lý mỗi ảnh (giây).
- **X tốt hơn Y** khi MAE của X thấp hơn ít nhất 5% và khoảng tin cậy bootstrap 95% của chênh lệch sai số không chứa 0, tức chênh lệch khó có thể chỉ do ngẫu nhiên.
- **Mốc N** có mặt trong mọi bảng kết quả, vì trong bảng kết quả của [4], mốc đơn giản "Mean Baseline" có MAE thấp hơn mọi mô hình ở nhóm INTER.

**Giả thuyết.**

- **H1:** trên tập test, O ở cấp cụm giảm MAE ít nhất 10% so với C1 tốt nhất (ngưỡng chọn trên tập test).
- **H2:** trên khoảng 100 ảnh có chạy C4, MAE của C5 cao hơn C4 không quá 10% (tính theo cận trên của khoảng tin cậy 95%), trong khi C5 cần ít lượt gọi VLM hơn nhiều. Trên toàn tập test, C5 tốt hơn N, C1 tốt nhất, C2, C3 và C6.
- **H3:** phán đoán sai của VLM gây ra nhiều sai số hơn các cụm bị lẫn hai lớp.

Giả thuyết bị bác bỏ vẫn được báo cáo, vì đó cũng là câu trả lời cho câu hỏi nghiên cứu.

**Phân tích sai số còn lại.** Các ứng viên không khớp với điểm gán nhãn nào và các đối tượng bị bỏ sót được thống kê riêng. Với các ứng viên còn lại, mỗi trường hợp C5 giữ nhầm hoặc loại nhầm được đối chiếu với O ở cấp cụm để tìm nguyên nhân:

| O xử lý ứng viên đó | Các câu trả lời của VLM về cụm | Lỗi được quy cho |
|---|---|---|
| Cũng sai | Không cần xét | Cụm bị lẫn hai lớp |
| Đúng | Có câu trả lời sai | VLM |
| Đúng | Tất cả đều đúng | Việc chọn đại diện, vì các đại diện được chọn không thuộc lớp chiếm đa số trong cụm |

Kết quả được phân tách theo INTER/INTRA, thuộc tính và mật độ đối tượng.

---

## Tính khả thi

- **Tài nguyên:** chỉ chạy suy luận trên hai GPU T4 miễn phí của Kaggle, ước tính 15-25 giờ GPU nếu mỗi lượt gọi VLM mất tối đa một giây.
- **Kế hoạch:** 16 tuần với hai mốc đánh giá.
  - **Tuần 1:** cài đặt môi trường và tái lập kết quả đã công bố.
  - **Tuần 5:** đo mức giảm sai số của O ở cấp cụm so với C1 trên tập dev. Nếu mức giảm dưới 10%, các cấu hình vẫn được chạy theo kế hoạch, nhưng thời gian được ưu tiên cho phần phân tích sai số còn lại.

## Kết quả mong đợi

- **KQ1:** quy trình chẩn đoán lỗi và danh sách công khai các ảnh dev; bảng phân loại lỗi khi tạo ứng viên; bảng so sánh O với bộ đếm gốc và mốc N.
- **KQ2:** mã nguồn bước kiểm chứng theo cụm; bảng so sánh mọi cấu hình, kèm chênh lệch sai số trên từng ảnh; biểu đồ sai số theo chi phí; kết luận cho từng giả thuyết, kể cả các giả thuyết bị bác bỏ.
- **KQ3:** phân tích phần sai số còn lại theo nhóm cặp lớp, thuộc tính và mật độ, kèm khuyến nghị về thành phần cần cải thiện.

## Mục tiêu dài hạn

Đề tài hướng tới bộ đếm chỉ cần một cụm từ ngắn nhưng vẫn đếm đúng đối tượng được yêu cầu giữa nhiều vật thể giống nhau. Ví dụ là đếm tôm giống lẫn tạp chất, hoặc đếm sản phẩm cùng hình dáng nhưng khác màu hay mẫu mã trên kệ hàng.

---

## Tài liệu tham khảo (định dạng DBLP)

1. Niki Amini-Naieni, Tengda Han, Andrew Zisserman: CountGD: Multi-Modal Open-World Counting. NeurIPS 2024
2. Niki Amini-Naieni, Andrew Zisserman: CountGD++: Generalized Prompting for Open-World Counting. CVPR 2026: 37725-37734
3. Luca Ciampi, Nicola Messina, Matteo Pierucci, Giuseppe Amato, Marco Avvenuti, Fabrizio Falchi: Mind the Prompt: A Novel Benchmark for Prompt-Based Class-Agnostic Counting. WACV 2025: 7970-7979
4. Gia Khanh Nguyen, Yifeng Huang, Minh Hoai: Can Current AI Models Count What We Mean, Not What They See? A Benchmark and Systematic Evaluation. DICTA 2025: 1-8
5. Jer Pelhan, Alan Lukezic, Vitjan Zavrtanik, Matej Kristan: DAVE - A Detect-and-Verify Paradigm for Low-Shot Counting. CVPR 2024: 23293-23302
6. Jeffrey Liu, Rongbin Hu: Zero-Shot Referring Expression Comprehension via Visual-Language True/False Verification. CoRR abs/2509.09958 (2025)
7. Niki Amini-Naieni, Ivana Kajić: Agentic Text-Guided Object Counting and Detection. CoRR abs/2612.13047 (2026)
8. Qwen Team: Qwen3-VL Technical Report. CoRR abs/2511.21631 (2025)

## Cấu trúc repo

```
CS2205.AUG2026/
├── README.md
├── LeThuanHieu-CS2205.AUG2026.DeCuong.FinalReport.Doc.pdf       # Đề cương nghiên cứu
├── LeThuanHieu-CS2205.AUG2026.DeCuong.FinalReport.Slide.pdf     # Slide thuyết trình
├── LeThuanHieu-CS2205.AUG2026.DeCuong.FinalReport.Poster.pdf    # Poster A3
└── assets/
    └── pipeline.png      # Hình 1: quy trình kiểm chứng theo cụm
```
