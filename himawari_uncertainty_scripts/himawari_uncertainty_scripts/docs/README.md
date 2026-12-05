# Himawari + ERA5 causal quantile forecasting scripts

Use these scripts after you have generated:

`data/processed/processed_all_stations_era5_himawari_202303_202304_b13_full.csv`

Main workflow:

1. Train one site:

```powershell
.\.venv\Scripts\python.exe src\train_quantile_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304_b13_full.csv --user f6 --filter day --require_himawari --out_dir results\quantile_himawari_causal_f6_new
```

2. Train all sites:

```powershell
foreach ($i in 1..9) {
    $site = "f$i"
    .\.venv\Scripts\python.exe src\train_quantile_himawari_causal.py --processed_csv data\processed\processed_all_stations_era5_himawari_202303_202304_b13_full.csv --user $site --filter day --require_himawari --out_dir "results\quantile_himawari_causal_${site}_new"
}
```

3. Summarize:

```powershell
.\.venv\Scripts\python.exe src\summarize_quantile_himawari_causal_results.py
```

4. Plot one case:

```powershell
.\.venv\Scripts\python.exe src\plot_quantile_himawari_day.py --pred_csv results\quantile_himawari_causal_f6_new\quantile_predictions_himawari_causal_f6_day.csv --site f6 --horizon 60 --normalize
```
