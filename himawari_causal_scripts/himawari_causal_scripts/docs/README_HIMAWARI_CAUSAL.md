# Himawari causal training scripts

这些脚本用于最终 Himawari 消融实验。它们采用严格超短期预测协议：

```text
预测时刻 T 的历史功率、站点气象、ERA5、Himawari 特征  ->  T+h 的光伏功率
```

这样可以避免使用目标时刻 T+h 的卫星图像或 ERA5 变量造成信息泄漏。

## 单站训练

```powershell
.\.venv\Scripts\python.exe src\train_baseline_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f6 --filter day --require_himawari --out_dir results\himawari_causal_f6_new
```

## 九站点训练

```powershell
.\.venv\Scripts\python.exe src\train_baseline_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f1 --filter day --require_himawari --out_dir results\himawari_causal_f1_new
.\.venv\Scripts\python.exe src\train_baseline_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f2 --filter day --require_himawari --out_dir results\himawari_causal_f2_new
.\.venv\Scripts\python.exe src\train_baseline_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f3 --filter day --require_himawari --out_dir results\himawari_causal_f3_new
.\.venv\Scripts\python.exe src\train_baseline_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f4 --filter day --require_himawari --out_dir results\himawari_causal_f4_new
.\.venv\Scripts\python.exe src\train_baseline_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f5 --filter day --require_himawari --out_dir results\himawari_causal_f5_new
.\.venv\Scripts\python.exe src\train_baseline_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f6 --filter day --require_himawari --out_dir results\himawari_causal_f6_new
.\.venv\Scripts\python.exe src\train_baseline_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f7 --filter day --require_himawari --out_dir results\himawari_causal_f7_new
.\.venv\Scripts\python.exe src\train_baseline_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f8 --filter day --require_himawari --out_dir results\himawari_causal_f8_new
.\.venv\Scripts\python.exe src\train_baseline_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f9 --filter day --require_himawari --out_dir results\himawari_causal_f9_new
```

## 汇总

```powershell
.\.venv\Scripts\python.exe src\summarize_himawari_causal_results.py
```
