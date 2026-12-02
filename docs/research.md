# Rhythm — hai nhánh nghiên cứu

## Nhánh A: rPPG không tiếp xúc
Video khuôn mặt ghi các dao động phản xạ ánh sáng cực nhỏ do thể tích máu thay đổi. Tách vùng da, chuẩn hóa RGB, giảm nhiễu chuyển động/ánh sáng, học token không gian và thời gian. Không đồng nghĩa đo ECG, SpO2 hay chẩn đoán bệnh. Miếng dán quang học đặt trên da vẫn là cảm biến tiếp xúc; đầu đọc RF/quang từ xa không có nghĩa miếng dán không chạm da. Camera là phương án không tiếp xúc thực sự.

RhythmJEPA (Nguyen et al., arXiv:2606.31736, 30/06/2026) dùng teacher EMA nhận video đầy đủ, student nhận video bị che, predictor dự đoán embedding teacher tại vùng che; không reconstruct RGB. Teacher stop-gradient, EMA momentum 0.996, mask 70% trong bài gốc. Sau tiền huấn luyện tự giám sát, fine-tune với waveform rPPG tham chiếu. SPM trộn vùng không gian; CRSP dùng dynamic programming với ngữ pháp trạng thái tuần hoàn, cycle/state-balance loss; DOM kết hợp quét thời gian và quét theo trạng thái nhịp, sau đó phục hồi thứ tự. 4 trạng thái tiềm ẩn, không nhất thiết tương ứng pha sinh lý đã biết. So sánh PURE, UBFC-rPPG, MMPD. Nguồn https://arxiv.org/abs/2606.31736.

L_JEPA = mean ||P(E_student(mask(X))) - stopgrad(E_teacher(X))||² tại vị trí che (minh họa khái niệm, không khẳng định đúng nguyên văn loss bài báo). Teacher ← m teacher + (1−m) student. Tách thành phần tuần hoàn và không tuần hoàn; không ép tín hiệu nhịp bất thường thành nhịp đều.

### Baseline v0.1 chạy thật
Synthetic pulse 300 mẫu, 30 Hz giả định, chu kỳ 25 mẫu; train seed 1, test seed 2. Học lag bằng sai số dự đoán trên chuỗi train, học hệ số tuyến tính dự đoán latent cố định [x, Δx] qua chu kỳ. Che khối test, chỉ dùng lag quan sát được hoặc giữ giá trị cuối trước khối; không truy cập mục tiêu bị che trong dự đoán. Đối chứng giữ giá trị cuối, MSE trên 2 đặc trưng tại vị trí che. Đây là self-supervised masked prediction đơn giản, KHÔNG phải tái lập JEPA, không có neural teacher, không dùng video thật. Mục tiêu là kiểm chứng lợi ích prior chu kỳ ở mô phỏng. Không báo cáo BPM người thật.

## Nhánh B: Silent Speech / Bila-SSR
UCLA 2024 (Che et al., Nature Communications, DOI 10.1038/s41467-024-45915-7): patch từ–đàn hồi tiếp xúc da đo chuyển động cổ họng, V=-N dΦ/dt, nhận dạng tập câu giới hạn (94,68% theo bài gốc), phát lời nói tương ứng. Không phải rPPG, không phải hội thoại tự do.
Môi/hàm/cổ họng → DSP → latent JEPA (đề xuất) → FP32/INT8/Trit → CTC âm đầu/vần/thanh (đề xuất) → CVNSS4.0-CIR → B27-G2P → Student → Bila-TTS. Không ép cấu âm tuần hoàn: cho phép self-loop, skip, blank, ngắt và đồng cấu âm. V0.1 baseline centroid trên 24 âm tiết nhân tạo, không có codec CVNSS4.0 chính thức; bản đồ mã phải xuất từ converter được phép sử dụng. Không đồng nhất mã Base27 cảm biến và mã ngôn ngữ.
Ba trit ↔ b=9(t1+1)+3(t2+1)+(t3+1); r=(81p+28b)%108, p=r%4,b=r%27. 5 trit/byte. Lượng tử hóa liên tục mất thông tin. Không giả định vòng 108 tự tăng độ chính xác.

## Giao thức nghiệm thu
rPPG: so sánh POS/CHROM và mô hình học; split theo người/dataset; ground truth PPG/ECG đồng bộ; MAE/RMSE BPM, waveform correlation, coverage/rejection, ánh sáng/chuyển động/màu da. SSR: 5 câu, 10 người × 3 phiên × 10 lần/câu; sau đó 24 âm tiết sáu thanh và câu mới. Thêm nghỉ/nhai/nuốt/quay đầu; mic chỉ xác nhận im lặng. Holdout người, phiên và câu; đo macro-F1, CER/WER, tone accuracy, false activation, latency p95, RAM và năng lượng. Ablation: có/không prior nhịp, JEPA, ring, QAT, ngữ cảnh; FP32/INT8/Trit trên cùng dữ liệu. Mục tiêu SSR đề xuất 90% macro-F1 tập 5 câu, 80% tone, WER ≤15% câu ngắn; chưa đạt thực tế.
Phê duyệt đạo đức, đồng ý tự nguyện, bảo vệ sinh trắc học; đánh giá an toàn trước thử patch trên da. Không thiết bị y tế, không đọc suy nghĩ. Không dùng kết quả để ra quyết định lâm sàng hoặc điều khiển an toàn trọng yếu.

## Roadmap
v0.2 camera ROI + POS baseline, dữ liệu công khai; v0.3 masked neural teacher/EMA + CRSP + DOM và benchmark thật; v0.4 patch thử trên phantom, sau đó protocol được phê duyệt; v0.5 ESP32-S3/ Rust/WASM, QAT; v0.6 CVNSS4.0 codec roundtrip và TTS; Stable chỉ sau kiểm định độc lập.
