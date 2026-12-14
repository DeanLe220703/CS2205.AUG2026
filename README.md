# CS2205.AUG2026

## Kiểm chứng theo cụm bằng mô hình thị giác–ngôn ngữ để đếm đối tượng theo câu mô tả trên ảnh đa lớp

*Cluster-Level Verification with Vision-Language Models for Text-Prompted Object Counting in Multi-Class Images*

Đồ án cuối kỳ môn **CS2205 – Phương pháp luận nghiên cứu khoa học**, lớp CS2205.AUG2026, Trường Đại học Công nghệ Thông tin – ĐHQG-HCM.

- **Học viên:** Lê Thuận Hiếu
- **Giảng viên:** PGS.TS. Lê Đình Duy

> Repo này chứa **đề cương nghiên cứu**, tức là kế hoạch, chưa phải kết quả. Các con số dưới đây lấy từ những bài đã công bố, hoặc là số ước tính để lập kế hoạch.

---

## Tài liệu nộp

| Sản phẩm | Trạng thái |
|---|---|
| Đề cương nghiên cứu (PDF) | Đang hoàn thiện |
| Slide thuyết trình (PDF) | Đang hoàn thiện |
| Poster A3 (PDF) | Đang hoàn thiện |
| Video thuyết trình trên YouTube (tối đa 5 phút) | Đang hoàn thiện |

Link từng tài liệu sẽ được thêm vào bảng khi tải lên.

---

## Bài toán

**Đếm đối tượng theo câu mô tả** (text-prompted object counting): đưa vào một bức ảnh và một cụm từ mô tả loại cần đếm. Mô hình trả về **số lượng** và **vị trí** của đúng loại đó, kể cả loại mô hình chưa gặp khi huấn luyện.

Ví dụ: ảnh có cả nắp chai đỏ lẫn nắp chai xanh, câu mô tả là *"red bottle caps"*. Kết quả đúng là số nắp chai **đỏ**. Nắp chai xanh là loại gây nhiễu, không được đếm.

## Vấn đề

- Nhiều bộ đếm theo câu mô tả chưa bám sát câu mô tả. Khi ảnh có hai loại, chúng hay đếm theo loại chiếm đa số thay vì loại được hỏi (PrACo [3]).
- Benchmark **PairTally** [4] đưa vấn đề này về ảnh thật: mỗi ảnh có hai loại cùng xuất hiện. Hai loại có thể khác nhóm (INTER), hoặc cùng nhóm nhưng khác màu, hình dạng hay kích thước (INTRA).
  - Trong các mô hình trọng số mở chỉ nhận câu mô tả, MAE thấp nhất trên PairTally là **50,32**, của CountGD [1].
  - Bốn VLM trọng số mở cỡ 7–16 tỉ tham số, khi đếm trực tiếp, có MAE **54,67–65,15**.
- Đã có nghiên cứu kiểm tra lại các vị trí bộ đếm đề xuất (gọi là ứng viên), mỗi nghiên cứu ở một mức riêng:
  - theo cụm, bằng CLIP [5];
  - từng ứng viên, bằng câu hỏi đúng/sai [6];
  - toàn ảnh, bằng một mô hình đa phương thức đóng [7].

  Theo những gì đề tài tìm được, đến tháng 12/2026 chưa có nghiên cứu nào so sánh ba mức này **trong cùng điều kiện**: cùng bộ ứng viên, cùng một VLM trọng số mở.

## Ý tưởng: kiểm chứng theo cụm

![Pipeline kiểm chứng theo cụm](assets/pipeline.png)

1. **Sinh ứng viên:** CountGD++ [2] chỉ dùng câu mô tả, chạy ở ngưỡng thấp để không bỏ sót, nên trúng cả loại được hỏi lẫn loại gây nhiễu.
2. **Gom cụm:** ứng viên cùng loại thường trông giống nhau, nên được gom cụm theo đặc trưng ảnh.
3. **VLM kiểm:** Qwen3-VL-8B [8] trả lời *có / không* trên k mẫu đại diện mỗi cụm (mặc định k = 3). Các câu trả lời thống nhất thì cả cụm được giữ hoặc loại. Các câu trả lời bất đồng thì cụm được tách nhỏ.
4. **Đếm:** số đếm là số ứng viên trong các cụm được giữ.

Không mô hình nào được huấn luyện thêm. Vì VLM chỉ cần xem vài mẫu mỗi cụm thay vì từng ứng viên, số lần gọi VLM ước tính khoảng **25 mỗi ảnh**, so với khoảng **160** nếu hỏi từng ứng viên.

Đề tài **không đề xuất bộ đếm mới**. Đóng góp dự kiến là phép so sánh có kiểm soát nói trên, kèm phân tích xem sai số còn lại đến từ đâu.

---

## Câu hỏi nghiên cứu

Với ứng viên của một bộ đếm theo câu mô tả không huấn luyện thêm, bước kiểm chứng bằng một VLM trọng số mở:

1. có dư địa giảm sai số đến đâu,
2. nên đặt ở mức nào khi tính cả chi phí,
3. và sai số còn lại đến từ đâu?

## Mục tiêu

| | Mục tiêu | Nội dung chính |
|---|---|---|
| **MT1** | Xây dựng giao thức chẩn đoán lỗi trên PairTally. Đo mức giảm sai số khi giữ hoặc loại cụm một cách hoàn hảo bằng nhãn thật. | Phân rã lỗi của bộ đếm: đúng loại, nhầm loại, không khớp chú thích, bỏ sót. Đo mức giảm của trọng tài nhãn thật. |
| **MT2** | Xây dựng bước kiểm chứng theo cụm bằng VLM trọng số mở. So sánh có kiểm soát với các mức kiểm khác về sai số và chi phí. | So 8 cấu hình trên cùng ứng viên, cùng cụm và cùng VLM. |
| **MT3** | Phân tích nguồn gốc của sai số còn lại, chỉ ra thành phần nên cải thiện tiếp theo. | Tách lỗi do VLM phán sai và lỗi do cụm bị lẫn hai loại. Chia theo nhóm cặp, thuộc tính và mật độ. |

---

## Thiết kế thí nghiệm

**Dữ liệu.** Chỉ dùng PairTally [4]: 681 ảnh, 97 cặp loại, mỗi ảnh hỏi một lần. Khoảng 100 ảnh được tách làm tập **dev**, chia theo nhóm cặp loại. Mọi ngưỡng và tham số được cố định trên dev trước khi chạy trên khoảng 580 ảnh **test**.

**Các cấu hình so sánh.** Mỗi cấu hình đối chứng trả lời một câu hỏi:

| Cấu hình | Mô tả | Trả lời câu hỏi |
|---|---|---|
| **N** | Đoán bằng một hằng số lấy từ tập dev | Có hơn một con số đoán sẵn không? |
| **O** | Trọng tài dùng nhãn thật, theo cụm và từng ứng viên | Kiểm hoàn hảo giảm được bao nhiêu? |
| **C1** | CountGD, CountGD++ chỉ dùng câu mô tả, đã chỉnh ngưỡng | Chỉnh ngưỡng đã đủ chưa? |
| **C2** | Lọc bằng điểm CLIP trên cùng các cụm, gần DAVE [5] | Có cần VLM không? |
| **C3** | VLM xem toàn ảnh, các cụm được đánh dấu | Kiểm toàn ảnh có đủ không? |
| **C4** | VLM hỏi từng ứng viên, trên khoảng 100 ảnh test | Gộp cụm mất bao nhiêu? |
| **C5** | **Cấu hình chính:** VLM hỏi vài mẫu đại diện mỗi cụm | — |
| **C6** | VLM tự đếm cả ảnh | Có cần bộ đếm không? |

Bộ đếm gốc C1 còn được báo ở ngưỡng tốt nhất trên chính tập test. So sánh này bất lợi cho đề tài, và là chủ ý.

**Cách đo.**
- **Độ chính xác và chi phí:** MAE, hiệu sai số ghép cặp theo từng ảnh, số lần gọi VLM và số giây mỗi ảnh.
- **Tiêu chí "X hơn Y":** khoảng tin cậy bootstrap 95% của hiệu sai số nằm hẳn về phía X, **và** MAE của X thấp hơn ít nhất 5%.
- **Dòng mốc N:** bảng nào cũng có. Ở nhóm INTER của PairTally, mốc đoán trung bình (Mean Baseline) đã thấp hơn MAE của mọi mô hình trong cùng bảng [4].

**Giả thuyết.**
- **H1:** trọng tài O theo cụm giảm MAE ít nhất 10% so với bộ đếm tốt nhất trong C1.
- **H2:** trên tập con của C4, cận trên khoảng tin cậy 95% của MAE(C5) − MAE(C4) không vượt quá 10% MAE của C4, trong khi C5 gọi VLM ít hơn nhiều. Trên tập test, C5 hơn C1, N, C2, C3 và C6.
- **H3:** lỗi do VLM phán sai chiếm phần lớn hơn lỗi do cụm bị lẫn hai loại.

Giả thuyết nào bị bác bỏ cũng vẫn được báo cáo, vì đó cũng là câu trả lời cho câu hỏi nghiên cứu.

---

## Tài nguyên và tiến độ

- **Tính toán:** chỉ chạy suy luận trên 2 GPU T4 miễn phí của Kaggle. Ước tính 15–25 giờ GPU nếu mỗi lần gọi VLM không quá 1 giây.
- **Kế hoạch:** 16 tuần, có hai điểm kiểm tra:
  - **Tuần 1:** cài đặt và tái lập các số đã công bố.
  - **Tuần 5:** đo mức giảm của trọng tài trên tập dev.

## Kết quả mong đợi

- **KQ1:** giao thức chẩn đoán và danh sách ảnh dev công khai; bảng phân rã lỗi; bảng so sánh trọng tài với bộ đếm gốc và mốc hằng số.
- **KQ2:** mã nguồn bước kiểm chứng theo cụm; bảng so sánh các cấu hình; đồ thị sai số theo chi phí; kết luận cho từng giả thuyết.
- **KQ3:** phân tích nguồn gốc sai số còn lại, kèm khuyến nghị thành phần nên cải thiện.

## Hướng xa hơn

Đề tài hướng tới những bộ đếm chỉ cần một câu mô tả mà vẫn đếm đúng thứ được hỏi, giữa nhiều thứ trông giống nhau. Ví dụ: đếm tôm giống lẫn tạp vật, hay kiểm hàng cùng mẫu khác màu trên kệ.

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
└── assets/
    └── pipeline.png      # Hình 1: pipeline kiểm chứng theo cụm
```

Đề cương, slide và poster (PDF) sẽ được thêm vào thư mục gốc khi hoàn thiện.
