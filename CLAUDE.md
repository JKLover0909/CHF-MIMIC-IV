# CLAUDE.md

## Tổng quan
CHF-MIMIC-IV là bài tập lớn môn Data Mining: dự đoán nguy cơ tử vong (`target`) ở bệnh nhân suy tim (CHF) từ dữ liệu cận lâm sàng/bệnh nền dẫn xuất từ **MIMIC-IV**. Quy trình: KNNImputer điền thiếu → K-Means chia 2 cụm → huấn luyện **một mô hình CatBoost cho mỗi cụm** → suy luận bằng cách gán bệnh nhân mới vào cụm gần nhất rồi dùng mô hình của cụm đó.

## Cấu trúc
- `Code.ipynb` — pipeline đầy đủ (chia 80/20, KNNImputer, Elbow/Silhouette chọn 2 cụm, huấn luyện CatBoost).
- `retrain.py` — huấn luyện lại 2 mô hình từ một CSV mới, ghi `retrain_log.txt` và `catboost_model_cluster_{0,1}.cbm`.
- `Infer.py` — suy luận một dòng CSV: `python Infer.py <file.csv> <chỉ_số_dòng_từ_0>`.
- `Infer_GUI.py` (Tkinter) và `web_app.py` (Flask) — giao diện chạy suy luận trên file CSV mẫu.
- `catboost_model_cluster_*.cbm`, `top_features_cluster_*.csv` — 2 mô hình CatBoost và danh sách đặc trưng của từng cụm (được giữ trong repo).
- `DATA.md` — cách tự tạo lại dữ liệu. Các CSV mức bệnh nhân (`final_data_first.csv`, `data_10_*.csv`, `data_80_imputed_no_id.csv`, `cluster_*.csv`, `data/*.csv`) **đã gỡ khỏi repo (2026-12)** và bị `.gitignore` chặn; `retrain.py`, `Infer.py`, `web_app.py` cần các file này nên phải tạo lại trước khi chạy.
- `.github/workflows/retrain_model.yaml` — CI "Check scripts": chạy khi bấm tay hoặc khi đổi `*.py`/`requirements.txt`; chỉ cài dependency và `py_compile` các script, KHÔNG huấn luyện lại, không commit, không cần secret (từ 2026-12, vì dữ liệu đã gỡ khỏi repo). Secret `GH_TOKEN` cũ không còn dùng.

## Môi trường
Python 3.8+ (CI dùng 3.10): `pandas numpy scikit-learn catboost flask` (xem `requirements.txt`). Các script đang trỏ đường dẫn dạng `BTL_Mining/...`, tức chạy từ thư mục cha của thư mục repo (đổi tên/clone thành `BTL_Mining`) — cần chỉnh nếu muốn chạy từ gốc repo.

## Quy tắc khi làm việc
- **Dữ liệu y tế:** mọi CSV mức bệnh nhân dẫn xuất từ MIMIC-IV (kể cả bản đã bỏ cột `ID`) thuộc điều khoản PhysioNet (Data Use Agreement), không được phân phối lại. KHÔNG commit lại các file đó vào repo public; giữ chúng ở máy local (đã có trong `.gitignore`). Các file này vẫn còn trong lịch sử git cũ.
- `*.cbm` và `retrain_log.txt` do `retrain.py` sinh ra; huấn luyện lại ở máy local (cần dữ liệu tạo theo `DATA.md`) rồi mới commit, không sửa tay.
- Không commit `nohup.out`, `logout.txt`, `catboost_info/` (đã có trong `.gitignore`), cũng như token/khóa.
- Mô hình chỉ phục vụ học tập, không phải công cụ chẩn đoán lâm sàng; kết quả hiện có recall thấp ở lớp dương (xem `retrain_log.txt`/notebook).
