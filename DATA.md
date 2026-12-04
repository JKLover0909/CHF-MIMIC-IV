# Dữ liệu

Repo **không** chứa dữ liệu bệnh nhân. Mọi dữ liệu dẫn xuất từ [MIMIC-IV](https://physionet.org/content/mimiciv/)
chịu điều khoản PhysioNet Credentialed Health Data License / Data Use Agreement: chỉ người đã được cấp quyền
mới được dùng, và không được chia sẻ lại (kể cả bản đã bỏ cột `ID`). Các CSV từng nằm trong repo đã được gỡ
khỏi bản hiện tại (2026-12) và bị `.gitignore` chặn.

## 1. Xin quyền truy cập MIMIC-IV

1. Tạo tài khoản PhysioNet, hoàn thành khóa CITI "Data or Specimens Only Research".
2. Xin quyền *credentialed* và ký DUA cho MIMIC-IV.
3. Tải MIMIC-IV (hoặc dùng bản trên BigQuery) và dựng các bảng khái niệm (concepts) từ
   [MIT-LCP/mimic-code](https://github.com/MIT-LCP/mimic-code) (`sofa`, `sapsii`, `lods`, `bg`, `gcs`,
   `urine_output`, `complete_blood_count`, `chemistry`, `coagulation`, `enzyme`, `cardiac_marker`, `vitalsign`...).

## 2. Tạo `final_data_first.csv`

Bước trích xuất cohort không có trong repo. Mỗi dòng là một bệnh nhân suy tim (CHF) ở lần nhập ICU đầu tiên,
lấy giá trị đầu tiên/24 giờ đầu của các chỉ số. File gồm 78 cột theo đúng thứ tự:

```
ID, pao2, paco2, spo2, pao2fio2ratio, totalco2, bicarbonate, baseexcess, ph, lactatebg,
sepsis, hepatitis, liver_cirrhosis, ventricular_arrhythmia, atrial_fibrillation, pneumonia, ami, omi,
pleural_effusion, valvular_disease, hypertension, anemia, ckd, stroke, copd, diabetes, aki, pe,
angina_pectoris, age_at_admission, target, bmi, duration, gcs_min, gcs_unable, ntprobnp, ck_mb_lab,
troponin_t, hematocrit, hemoglobin, platelet, wbc, rbc, aniongap, creatinine, bun, glucose, sodium,
potassium, calcium, magnesium, chloride, inr, pt, ptt, basophils_abs, eosinophils_abs, lymphocytes_abs,
monocytes_abs, neutrophils_abs, alt, alp, ast, bilirubin_total, sofa_24hours, sapsii, lods, urineoutput,
heart_rate, resp_rate, temperature, gender_F, race_grouped_AMERICAN_INDIAN, race_grouped_ASIAN,
race_grouped_BLACK/AFRICAN, race_grouped_HISPANIC, race_grouped_OTHER, race_grouped_WHITE
```

- `ID`: mã bệnh nhân/lần nhập viện trong MIMIC-IV.
- `target`: nhãn tử vong (1 = tử vong, 0 = sống).
- Các cột bệnh nền (`sepsis` ... `angina_pectoris`) là cờ 0/1 lấy từ mã chẩn đoán ICD.
- `gender_F` và `race_grouped_*` là cột one-hot.

## 3. Tạo các file còn lại bằng `Code.ipynb`

Sửa đường dẫn `/home/ubuntu/1/BTL_Mining/...` trong notebook cho khớp máy mình, rồi chạy lần lượt:

| Ô | Đầu vào | Đầu ra |
|---|---|---|
| Chia 80/10/10 (`random_state=42`) | `final_data_first.csv` | `data_80.csv`, `data_10_1.csv`, `data_10_2.csv` |
| KNNImputer | `data_80.csv` | `data_80_imputed.csv` |
| K-Means 2 cụm | `data_80_imputed.csv` | `data_80_clustered.csv`, `cluster_0.csv`, `cluster_1.csv` |

`retrain.py` và `Infer.py` còn cần `data_80_imputed_no_id.csv`, tức `data_80_imputed.csv` đã bỏ cột `ID`:

```python
import pandas as pd
pd.read_csv("data_80_imputed.csv").drop(columns=["ID"]).to_csv("data_80_imputed_no_id.csv", index=False)
```

Giữ các file trên ở máy local. `.gitignore` đã chặn chúng; đừng dùng `git add -f`.
