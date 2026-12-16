# helixco-evo - Tái thực nghiệm và mở rộng HELIX

Kho mã nguồn, cấu hình, patch và dữ liệu máy đọc được của phần tái thực nghiệm và mở rộng bài báo HELIX do nhóm tự chạy. Repo chỉ giữ phần kĩ thuật để chạy lại và kiểm tra số liệu: không có ảnh, slide, kịch bản thuyết trình, ghi chú văn bản hay lịch trình. Bản đầy đủ trước khi dọn nằm ở nhánh `archive/truoc-khi-don-2026-12-09`.

**Nhóm thực hiện:** Lê Quốc Triệu (24022750) và Nguyễn Sỹ Việt (24022758), Nhóm 19, Trường Đại học Công nghệ, ĐHQGHN (VNU-UET). Bài tập môn học dưới sự hướng dẫn của PGS.TS Hà Quang Thụy.

## Tóm tắt

HELIX (Fan và Huang, 2026) đề xuất vòng lặp tự cải tiến trong đó mô hình và harness (khung điều phối agent) cùng tiến hóa: harness sinh bản ghi sibling, mô hình học từ các bản ghi đó, rồi harness được viết lại. Bài báo dừng ở chỗ sinh bản ghi sibling mà chưa huấn luyện mô hình thật trên dữ liệu của vòng lặp.

Nhóm làm hai phần:

- **Tái thực nghiệm:** chạy lại các hiện vật của tác giả gồm lắp ghép harness bằng CLI của tác giả, giao diện Builder và các lượt chạy harness thật. Bộ đo chuẩn 6.500 lượt chạy của tác giả **chưa được chạy lại**; nhóm nói rõ giới hạn này ngay từ đầu.
- **Mở rộng:** đóng vòng lặp của bài báo bằng huấn luyện LoRA thật trên dữ liệu do vòng lặp sinh ra, rồi đo lại bằng cùng giao thức và thước đo Pass@1. Giả thuyết trung tâm: mô hình học từ quỹ đạo có lời gọi tool thật sẽ gọi tool thay vì trả lời bằng chữ, và thắng mô hình gốc trên bài chưa từng thấy.

Mã nguồn gốc của bài báo: [HKUDS/HELIX](https://github.com/HKUDS/HELIX). Repo này không chứa mã nguồn HELIX của tác giả; phần chạy được của nhóm nằm ở `closed-loop/` và các thư mục vòng chạy dưới `logs/`.

## Câu hỏi nghiên cứu

1. **RQ1 - Hiệu năng cố định:** vòng lặp có giữ và cải thiện được hiệu năng trên cùng bộ bài không?
2. **RQ2 - Độ rộng danh mục:** cải thiện có lan sang harness và bài toán khác không, hay chỉ nằm ở một harness?
3. **RQ3 - Mở rộng LoRA (giả thuyết hành vi):** huấn luyện mô hình trên dữ liệu của vòng lặp có sửa được hành vi dùng tool không?

## Phương pháp

- **Mô hình gốc:** Qwen2.5-Coder-7B-Instruct, phục vụ qua vLLM trên Modal (GPU A100 cho huấn luyện, A10G cho đánh giá).
- **Huấn luyện:** QLoRA (r = 16, alpha = 32, 3 epoch), SFT rồi DPO bằng Unsloth và TRL. Mọi adapter chỉ train trên bài train, không chạm bài đo, trừ bản sửa bằng trace thật được ghi rõ caveat ở bảng kết quả.
- **Harness:** pi-mono, opencode, hermes-agent và minimal (bốn harness lắp ghép bằng CLI của tác giả, kiểm chứng 96/96 cổng, mã định danh khớp Builder).
- **Bộ bài:** 65 bài tự viết (bài train, bài sibling, bài held-out và bài mới), cùng giao thức đo cho mọi vòng.
- **Thước đo:** Pass@1 theo từng harness; so sánh cặp bằng kiểm định McNemar; kết quả không có ý nghĩa thống kê được ghi rõ là chưa có ý nghĩa, không trình bày như cải thiện đã chứng minh.

## Lộ trình vòng lặp 5 bước

| Bước | Nội dung | Mã nguồn và dữ liệu |
| --- | --- | --- |
| 1. Chọn điểm yếu | Tìm nhóm bài hỏng có nguyên nhân rõ, ví dụ bài sibling hỏng mà mô hình chỉ dùng 0-3 lượt gọi tool | `closed-loop/notebooks/` (phân tích vòng 1-2), `closed-loop/data/analysis_round*.json` |
| 2. Viết harness mới | Chỉnh harness nhắm đúng một điểm yếu mỗi vòng | `closed-loop/configs/harnesses.json`, patch `.diff` trong từng thư mục vòng dưới `logs/` |
| 3. Chạy đánh giá | Chạy harness trên bộ bài, thu trace thật | `closed-loop/scripts/01_modal_vllm.py`, `closed-loop/scripts/02_run_helix_eval.py`, `closed-loop/data/raw_traces/` (660 trace JSON) |
| 4. Lọc và trích dữ liệu | Chỉ giữ bản ghi pass/fail thật, loại trường hợp không dùng tool, trích cặp SFT/DPO | `closed-loop/scripts/03_extract_pairs.py`, `closed-loop/data/processed/` |
| 5. Huấn luyện lại | Train LoRA bằng SFT rồi DPO, đo lại, quay về bước 1 | `closed-loop/scripts/04_train_lora.py`, `closed-loop/configs/lora_config.yaml`, `closed-loop/data/training_runs/` |

Các vòng mở rộng (kiểm chứng 6 bước, adapter sạch, adapter đa harness) dùng code, patch và dữ liệu trong thư mục vòng tương ứng dưới `logs/`; code phân tích của từng vòng là các file `analyze*.py` và `compute_stats*.py` trong cùng thư mục.

## Kết quả chính

| Hạng mục | Kết quả | Ghi chú |
| --- | --- | --- |
| Vòng 2, bài sibling | BUILD2 60/80 lên REBUILD2 66/80, p = 0,0703 | Chưa có ý nghĩa thống kê |
| Vòng 2, bài held-out | Mô hình gốc 50/60, LoRA 53/60, p = 0,4531 | Chưa có ý nghĩa thống kê |
| Vòng 2, harness thật | Mô hình gốc 25/35, LoRA 15/35, p = 0,0063 | LoRA thua rõ; 14/35 lượt không dùng tool |
| Sửa bằng trace thật (realtool) | pi-mono 28/35 so với 15/35 của bản cũ, p = 0,001; trả lời bằng chữ 0/35 | Train trên trace của chính 35 bài đo, không khái quát hóa |
| Adapter sạch (pi-mono, bài chưa thấy) | Gộp 3 lần chạy 77/89 so với mô hình gốc 65/90 | Từng lần p = 0,4531 / 0,0625 / 0,0625, chưa có ý nghĩa |
| Kiểm chứng tiến hóa 6 bước | Bài mới gộp n = 30: 26/30 so với 17/30, p = 0,0039 | Mức tăng gồm 71% hành vi, 29% chất lượng |
| Adapter đa harness 2 | pi-mono 51/60, opencode 31/60, hermes 35/60 | So với mô hình gốc p <= 0,0015 ở opencode và hermes, cả 2 lần lặp |
| Đa harness 2 so với đa harness 1 | opencode p = 0,0059; hermes p = 0,2153 | hermes chưa có ý nghĩa thống kê |
| Không dùng tool, opencode (đa harness 2) | 14/60 |  |
| Tổng lượt chạy harness thật | 3.116 |  |

Số liệu chi tiết nằm ở các file `summary.json`, `*_summary.json` và `charts_data/*.csv` trong từng thư mục vòng chạy dưới `logs/`, cùng dữ liệu phân tích dưới `closed-loop/data/` và `results/`.

## Cấu trúc repo

```text
.
|-- LICENSE
|-- README.md
|-- closed-loop/            # pipeline chính
|   |-- configs/            # harnesses.json, lora_config.yaml
|   |-- data/               # bài toán, raw_traces (660 trace JSON), processed (SFT/DPO), training_runs
|   |-- notebooks/          # code phân tích vòng 1-2
|   |-- scripts/            # 01 deploy vLLM, 02 chạy đánh giá, 03 trích SFT/DPO, 04 train LoRA
|   |-- tests/              # test pipeline
|   |-- requirements.txt
|   `-- .env.template
|-- logs/                   # code, patch và dữ liệu từng vòng mở rộng
|   |-- extension-complete-2026-12-02/
|   |-- extension-round3-2026-12-02/
|   |-- extension-round3b-2026-12-02/
|   |-- extension-round3c-2026-12-02/
|   |-- improvement-6usd-2026-11-20/   # o1-repeats, o2-clean-retrain, o3-opencode-prompt, o5-v6-probe
|   `-- r3-repeat-2026-11-25/
|-- results/                # code kiểm tra và dữ liệu máy đọc được của các đợt audit/bổ sung
`-- scripts/                # check_fixture_symlinks.py, run-offline.ps1
```

Một file `.md` được giữ lại là `results/2026-11-15-hang2-hang5/JUDGE_PROMPT.md` vì `run_judge.py` đọc trực tiếp file này khi chạy.

## Cách chạy lại

Test offline (không cần GPU):

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r closed-loop/requirements.txt
cd closed-loop
python -m unittest discover -s tests
```

Chạy live (cần tài khoản Modal và GPU):

1. Sao `closed-loop/.env.template` thành `.env` và điền endpoint sau khi deploy. Không commit secret hay token.
2. Deploy vLLM bằng `closed-loop/scripts/01_modal_vllm.py`.
3. Thu trace và đánh giá bằng `closed-loop/scripts/02_run_helix_eval.py`.
4. Trích dữ liệu SFT/DPO bằng `closed-loop/scripts/03_extract_pairs.py`.
5. Train LoRA bằng `closed-loop/scripts/04_train_lora.py` với cấu hình ở `closed-loop/configs/lora_config.yaml`.

Trọng số LoRA không nằm trong repo; chúng được lưu trên volume `helix-adapters` của Modal.

## Hạn chế

- Quy mô nhỏ hơn nhiều so với bài báo: 65 bài tự viết và 3.116 lượt chạy, so với bộ đo chuẩn 6.500 lượt chạy của tác giả chưa được chạy lại.
- Nhiều kết quả ở mức biên hoặc chưa có ý nghĩa thống kê (bài sibling p = 0,0703; bài held-out p = 0,4531; adapter sạch từng lần chưa có ý nghĩa). Nhóm không khẳng định các cải thiện này đã được chứng minh.
- Bản sửa bằng trace thật train trên trace của chính 35 bài đo nên chỉ chứng minh cơ chế hành vi, không chứng minh khả năng khái quát hóa.
- Hành vi dùng tool chưa chuyển sang bài sửa lỗi (bộ bài v6).
- Kết quả phụ thuộc harness: cải thiện mạnh ở harness mà tool là nút thắt, yếu hoặc không có ở harness khác.

## Trích dẫn

Bài báo gốc:

```bibtex
@article{fan2026helix,
  title   = {HELIX: Model-Harness Co-evolution},
  author  = {Fan and Huang},
  journal = {arXiv preprint arXiv:2608.13951},
  year    = {2026}
}
```

Repo này: Lê Quốc Triệu và Nguyễn Sỹ Việt (2026), *helixco-evo - Tái thực nghiệm và mở rộng HELIX*, https://github.com/letrieu728/helixco-evo

## Giấy phép

MIT, xem `LICENSE`.
