# Rhythm · CVNSS4.0 Research Preview 0.1
Hai nhánh: rPPG không tiếp xúc (RhythmJEPA tham chiếu) và Silent Speech tiếng Việt (UCLA patch tham chiếu). [Trang nghiên cứu](https://xulytiengviet.github.io/Rhythm/) sau khi bật Pages. [Đề cương](docs/research.md).
## Chạy
Node.js 22+: `node test.mjs`, `node benchmark.mjs`. Website tĩnh, dùng HTTP server. Không dependency runtime. 
## Đã triển khai
Baseline dự đoán latent theo chu kỳ tự giám sát (fixed features, không phải JEPA neural), synthetic SSR nearest centroid 24 âm tiết, FP32/INT8/Trit, đóng gói trit, Base27 và CRT 108, giao diện mô phỏng hai nhánh, tùy chọn nhập map CVNSS4.0 chưa xác thực, voice Việt local và liên kết Bila-TTS.
## Chưa triển khai
Camera thật, patch thật, neural JEPA/CRSP/DOM, codec chính thức, CTC, ESP32, API Bila-TTS. Không tuyên bố chẩn đoán hoặc đo sinh lý người thật. Không phân phối converter độc quyền. Không sao chép code hoặc weights bài báo. Kết quả chỉ synthetic. 
Nguồn: https://arxiv.org/abs/2606.31736 ; https://doi.org/10.1038/s41467-024-45915-7
