# ERA5 time-series CSV 到训练实验的下一步

## 1. 先检查 ERA5 文件是否真的按不同站点下载
运行：

```bash
python - << "PY"
import pandas as pd, glob, os
for f in sorted(glob.glob('data/era5_timeseries/era5_timeseries_f*.csv')):
    df = pd.read_csv(f, usecols=['latitude','longitude'])
    print(os.path.basename(f), df['latitude'].unique()[:3], df['longitude'].unique()[:3])
PY
```

如果 9 个文件的网格点全部相同，而你要做九站点实验，请重新下载；如果只做 f6 主实验，可先继续。

## 2. 合并 ERA5

```bash
python src/merge_era5_timeseries.py --processed_csv data/processed/processed_all_stations.csv --era5_dir data/era5_timeseries --out_csv data/processed/processed_all_stations_era5_timeseries.csv
```

## 3. 训练带 ERA5 的 baseline

```bash
python src/train_baseline_era5.py --processed_csv data/processed/processed_all_stations_era5_timeseries.csv --user f6 --filter day --out_dir results/era5_timeseries_f6
```

## 4. 如果要重新按基本信息表下载九站点 ERA5

```bash
python src/download_era5_timeseries_from_info.py --info_csv data/raw/A榜-训练集_分布式光伏发电预测_基本信息.csv --site f6 --out_dir data/era5_timeseries_new
```

确认 f6 成功后再运行：

```bash
python src/download_era5_timeseries_from_info.py --info_csv data/raw/A榜-训练集_分布式光伏发电预测_基本信息.csv --site all --out_dir data/era5_timeseries_new
```
