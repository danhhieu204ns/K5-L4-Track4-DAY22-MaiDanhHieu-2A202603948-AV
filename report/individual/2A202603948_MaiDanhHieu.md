# Báo cáo Day 22 · Nhánh AV · Mai Danh Hieu · 2A202603948

Môi trường: Python 3.10.0, NumPy 2.2.6, Intel Core i7-7700HQ 2.80 GHz. Đã chạy `python run_all.py all`, `python run_all.py select` và `python verify.py --rerun`. Dữ liệu mặc định là chuỗi ONCE tổng hợp, không phải dữ liệu xe thật.

## 1. Giai đoạn gây nhiều lỗi nhất

FN theo giai đoạn và FP theo loại, seed 0–4 (`results.json["failures"]`):

| Mức | FN ground | FN cluster | FN size_filter | FN box_or_merge | FP near_object | FP clutter |
|---|---:|---:|---:|---:|---:|---:|
| easy | 0 | 2 | 0 | 40 | 105 | 2710 |
| hard | 0 | 4 | 20 | 125 | 215 | 4351 |

Lỗi bỏ sót chủ yếu nằm ở bước tạo hộp hoặc gộp đối tượng, đặc biệt ở hard. Precision thấp dù recall cao vì rất nhiều cụm nhiễu cũng vượt qua lọc kích thước và thành box dự đoán: riêng easy có 2710 FP clutter so với 105 FP near_object.

## 2. Ngưỡng mặt đường và khoảng cách gom cụm

Trung bình seed 0–4 ở easy, grid (từ `results.json["sweep"]["mean_over_seeds"]`):

| Cell (m) | Ground dist (m) | P | R | mean IoU | ms/frame |
|---:|---:|---:|---:|---:|---:|
| 0,3 | 0,08 | 0,069275 | 0,830319 | 0,628443 | 114,68 |
| 0,3 | 0,15 | 0,069116 | 0,830319 | 0,628134 | 106,30 |
| 0,3 | 0,30 | 0,069329 | 0,830319 | 0,626957 | 135,38 |
| 0,2 | 0,15 | 0,046224 | 0,874750 | 0,413000 | 132,39 |
| 0,5 | 0,15 | 0,085031 | 0,760448 | 0,825332 | 76,72 |

Trong lưới này, khoảng cách gom cụm tác động mạnh hơn ngưỡng mặt đường: giữ cell 0,3 m thì R gần như không đổi khi ground dist đổi 0,08–0,30 m, còn đổi cell 0,2 sang 0,5 m làm R giảm từ 0,875 xuống 0,760. Cell nhỏ chia một vật thành nhiều cụm và box nhiễu, làm precision và IoU thấp; cell lớn có thể nối các vật gần nhau hoặc nuốt cụm nhỏ, làm recall giảm dù box khớp tốt hơn với các cặp còn được ghép.

## 3. Grid và DBSCAN

So cùng khoảng cách 0,5 m và ground dist 0,15 m trên easy, trung bình seed 0–4:

| Thuật toán | Khoảng cách (m) | P | R | mean IoU | ms/frame |
|---|---:|---:|---:|---:|---:|
| grid | 0,5 | 0,085031 | 0,760448 | 0,825332 | 76,72 |
| dbscan | 0,5 | 0,075121 | 0,822871 | 0,673657 | 457,66 |

DBSCAN giữ được nhiều đối tượng hơn ở khoảng cách này, nhưng tạo nhiều dự đoán sai hơn và chạy chậm khoảng 6 lần. Grid phù hợp hơn nếu giới hạn độ trễ là ưu tiên; kết quả phụ thuộc mạnh vào kích thước ô.

## 4. L-shape và hộp thẳng trục (AABB)

| Mức | mean IoU L-shape | mean IoU AABB |
|---|---:|---:|
| easy | 0,629511 | 0,607528 |
| hard | 0,483848 | 0,483875 |

L-shape giúp nhẹ ở easy nhưng không giúp trên hard. Khi điểm thưa, nhiễu, bị che khuất hoặc hai vật bị gộp vào một cụm, cạnh chữ L không còn mô tả đúng một vật; tối ưu hướng hộp không giải quyết được lỗi cụm đầu vào.

## 5. Lỗi cảm biến

Recall trên dữ liệu tổng hợp (`results.json["faults"]`): sạch 0,833333; nhiễu 0,05/0,10/0,20 m lần lượt 0,821429 / 0,797619 / 0,623016; dropout 25%/50%/75% lần lượt 0,829365 / 0,738095 / 0,424603; che sector 90° là 0,607143.

Dropout 75% làm recall giảm mạnh nhất, 0,408730 điểm so với dữ liệu sạch. Mất nhiều điểm khiến cụm không đạt ngưỡng điểm hoặc hình học box sai. Che sector 90° cũng làm mất hoàn toàn quan sát ở một vùng, giảm recall 0,226190 điểm.

## 6. Đề xuất cấu hình và rủi ro còn lại

- Tiêu chí chọn: F1 tính từ P và R trung bình trên **seed 0–2**, nếu hòa chọn recall cao hơn. Không dùng seed 3–4 để chọn.
- Cấu hình chọn: easy dùng DBSCAN eps 0,8 m, ground dist 0,15 m; hard dùng grid cell 0,5 m, ground dist 0,30 m.
- Held-out seed 3–4: easy P 0,094060 / R 0,815422 / F1 0,168664 / mean IoU 0,821965; hard P 0,071250 / R 0,500000 / F1 0,124726 / mean IoU 0,681258.
- Rủi ro trên xe thật: precision vẫn rất thấp, đặc biệt FP từ clutter. Xe có thể phản ứng với vật không tồn tại. Kết quả trên dữ liệu tổng hợp chưa chứng minh tính ổn định với LiDAR thật, thời tiết và ngoại tham số thay đổi.

## 7. Lệch ngoại tham số camera

Tính tay ở 30 m với yaw 2°: độ lệch ngang là `30 × tan(2°) = 1,048 m` (xấp xỉ `30 × 2π/180 = 1,047 m` theo góc nhỏ).

- Kết quả tính tay (m): 1,048 m.
- Số đo thực nghiệm: easy 0,1 m / 2° có lệch trung vị 39,865080 px, IoU 2D 0,439167, recall 0,528455, precision 0,783133; easy 0,2 m / 5° có 97,084782 px, IoU 0,165041, recall 0,268293, precision 0,417722.

Easy, `results/extrinsic.csv`:

| Tịnh tiến | Yaw | Lệch pixel trung vị | IoU 2D | Recall sau fusion | Precision sau fusion |
|---:|---:|---:|---:|---:|---:|
| 0,1 m | 2° | 39,865080 | 0,439167 | 0,528455 | 0,783133 |
| 0,2 m | 5° | 97,084782 | 0,165041 | 0,268293 | 0,417722 |

Đối chứng tịnh tiến thuần 0,1 m, 0° chỉ lệch trung vị 4,837068 px; 0,2 m, 0° là 9,679236 px. Yaw 2° không tịnh tiến đã lệch 34,985280 px. Quay camera đổi hướng mọi tia nhìn nên lỗi chiếu tăng theo khoảng cách, còn tịnh tiến 0,1–0,2 m chỉ gây dịch nhỏ trên các vật ở xa.

## 8. Hợp nhất camera và LiDAR

Trong tầm nhìn camera (`results/fusion.csv`): easy P 0,087175 → 0,923077, R 0,845528 → 0,780488; hard P 0,096311 → 0,916667, R 0,743083 → 0,608696. Fusion loại rất nhiều FP nhưng cũng bỏ một phần TP. Camera là detector giả lập từ nhãn thật, có nhiễu pixel và tỉ lệ bỏ sót nhưng không tạo box ảo; mức tăng precision này lạc quan so với camera thật.

Độ trễ p50 / p95 ms mỗi frame (`results.json["latency"]`): easy grid 138,28 / 182,36, DBSCAN 456,27 / 542,11; hard grid 184,64 / 229,11, DBSCAN 609,45 / 688,55. Đây là wall-clock trên CPU nêu trên, không phải đo trên phần cứng xe.

## Ghi nhận hỗ trợ

Đã dùng Codex để triển khai các TODO, chạy test và thí nghiệm, tổng hợp số liệu và soạn báo cáo. Người nộp cần kiểm tra, hiểu và có thể giải thích toàn bộ mã và kết quả trước khi nộp theo quy định của Key Coach.
