# LAB 21 · LoRA SFT trên Qwen3-0.6B

**Phan Nhật Trường · 2A202603459 · L3A** · **Track** LogiX · **Máy** Colab Tesla T4 · **Adapter** live

**Repo** `K5-L3A-Track3-Day21-PhanNhatTruong-2A202603459-LoRASFT` · **Công cụ AI đã dùng** OpenAI Codex

**Tệp nộp trên Google Drive** [Adapter ZIP](https://drive.google.com/file/d/1rWKQWAU5D3XheoOFRIl6cmGcnmYDcBzB/view?usp=drive_link) · [GGUF Q4_K_M](https://drive.google.com/file/d/1jjuCqO8escF05Oo21UZKOQAtiLy_-2ug/view?usp=drive_link) · [Mã SHA-256](../results/artifact_manifest.json)

**Phiên chạy** [Colab](https://colab.research.google.com/drive/1j_7LbMv3LogtAKOLl9JL_zlRiRqXO26o)

## 1 · Mask audit

Mẫu A-0002 tính loss trên 37/1.194 token, gồm lệnh gọi `assign_vehicle` và token kết thúc lượt. Lịch sử và kết quả tool cung cấp ngữ cảnh để chọn hành động. Mask các token đó giúp model tập trung học phần assistant cần sinh. Tiền tố từ chat template tại inference khớp với text train của dòng này. [Mask audit](mask_audit.md)

## 2 · Dữ liệu và train

Dữ liệu synthetic LogiX lấy từ các trajectory N19. Checker giữ 782/1.058 trajectory, còn 727 sau khử trùng trên cả hai contract. Chỉ lấy contract tool-call để tạo 1.040 dòng, mỗi dòng kết thúc ở một quyết định assistant. Pipeline kiểm tra toàn bộ `task_id` train thuộc tập train. Dev của mỗi contract có 60 task, lấy 20 task đầu để đo.

LoRA `r=16`, `α=32`, `all-linear`, `lr=2e-4`, 1 epoch, seed 21, FP16, batch 2 × tích lũy 4. Train 11,7 phút với 10.092.544 tham số học được. Loss giảm trên các token có nhãn. Checker chạy trên dev mới đo khả năng hoàn thành task. [Số liệu train](../results/train_meta.json)

## 3 · Base và adapted trên cùng 20 task IDs mỗi contract, k = 3

| Run | Prompt | pass³ | Token/lượt PASS |
|---|---|---:|---:|
| Base tool-call | Zero-shot | 0.15 | 9.032 |
| Base tool-call | Few-shot (4 mẫu) | 0.35 | 10.898 |
| Adapted tool-call | Zero-shot | 0.90 | 3.201 |
| Base SQL | Few-shot | 0.15 | 1.679 |
| Adapted SQL | Few-shot | 0.35 | 1.229 |

Trên lát cắt đã đo, adapted tăng 55 điểm phần trăm pass³ so với prompt tốt nhất đã thử cho base, với chi phí token thấp hơn. Cả hai đạt 100% định dạng tool-call, nên vẫn phải chạy tool và chấm hành vi trên SQLite. SQL giữ nguyên prompt giữa hai lần đo và tăng 20 điểm phần trăm pass³. [Kết quả so sánh](../results/summary.md)

## 4 · Export

| Phiên bản | MB | pass³ |
|---|---:|---:|
| Adapted trước export (HF) | — | 0.90 |
| GGUF f16 | 1.198,2 | 0.95 |
| GGUF Q8_0 | 639,4 | 0.95 |
| GGUF Q4_K_M | 396,7 | 0.90 |

Chấm lại trên cùng 20 task và cùng k bằng llama.cpp b12977 với CUDA 12.8. GGUF chứa chat template và server nhận `enable_thinking=false`. Q4_K_M giữ mức pass³ của bản HF. Chênh lệch của hai bản còn lại tương ứng một task, với cả runtime suy luận và biểu diễn trọng số thay đổi. [Kết quả export](../results/export.json)

## 5 · Giới hạn

Kết quả dựa trên 20 task dev đầu mỗi contract, ba lượt mỗi task, một seed train và dữ liệu synthetic. Hai prompt baseline đã thử là zero-shot và few-shot. Kết quả SQL áp dụng cho lát cắt và prompt này.
