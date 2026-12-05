# Himawari Stage 2 scripts

这些脚本用于把 `himawari_features_sample.csv` 进一步加工为可训练数据集，并在扩大 Himawari 日期前检查特征有效性。

## 推荐顺序

1. 重新构建合并数据，保留卫星匹配时间和卫星年龄：

```powershell
.\.venv\Scripts\python.exe src\build_himawari_dataset_v2.py --processed_csv data\processed\processed_all_stations_era5_timeseries_new.csv --himawari_csv data\processed\himawari_features_sample.csv --out_csv data\processed\processed_all_stations_era5_himawari_sample_v2.csv --matched_csv data\processed\processed_himawari_matched_only_sample_v2.csv --tolerance_min 75
```

2. 检查样例日特征覆盖和相关性：

```powershell
.\.venv\Scripts\python.exe src\analyze_himawari_sample.py --merged_csv data\processed\processed_himawari_matched_only_sample_v2.csv --out_dir results\himawari_analysis
```

3. 画多特征对比图：

```powershell
.\.venv\Scripts\python.exe src\plot_himawari_multi_features_day.py --merged_csv data\processed\processed_himawari_matched_only_sample_v2.csv --site f6 --date 2023-04-15 --features sat_b13_inv_mean sat_b13_std sat_b13_grad_mean sat_b13_cold_ratio_273
```

4. 生成 2023-03-01 至 2023-04-30 批量下载命令，先 dry run：

```powershell
.\.venv\Scripts\python.exe src\make_himawari_batch_commands.py --start 2023-03-01 --end 2023-04-30 --bands B13 --step 60 --dry_run
```

5. 扩大到 1-2 个月后，再训练 Himawari 消融模型：

```powershell
.\.venv\Scripts\python.exe src\train_baseline_himawari.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304.csv --user f6 --filter day --only_himawari --out_dir results\himawari_f6
```

当前 3 天样本太少，`train_baseline_himawari.py` 只能用于检查流程，不建议把结果写进论文。
