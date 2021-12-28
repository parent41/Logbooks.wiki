## 2021-11-29
### Copy-pastes raw scans
```
scp /data/chamal/projects/ad-biomarkers/subject_scans/*/*/minc/*T1_Images* /data/chamal/projects/paroli/raw_data/ADB/MP2RAGE
mv /data/chamal/projects/paroli/WMH_AD/raw_data/T1/ADB* /data/chamal/projects/paroli/raw_data/ADB/T1w
mv /data/chamal/projects/paroli/WMH_AD/raw_data/T2/ADB* /data/chamal/projects/paroli/raw_data/ADB/T2w
mv /data/chamal/projects/paroli/WMH_AD/raw_data/FLAIR/ADB* /data/chamal/projects/paroli/raw_data/ADB/FLAIR

mv /data/chamal/projects/paroli/WMH_AD/raw_data/T1/* /data/chamal/projects/paroli/raw_data/prevent_AD/T1w
mv /data/chamal/projects/paroli/WMH_AD/raw_data/T2/* /data/chamal/projects/paroli/raw_data/prevent_AD/T2w
mv /data/chamal/projects/paroli/WMH_AD/raw_data/FLAIR/* /data/chamal/projects/paroli/raw_data/prevent_AD/FLAIR
```

## 2021-12-28
### Copy-pastes
```
scp /data/chamal/projects/ad-biomarkers/subject_scans/*/*/minc/*MPRAGE* /data/chamal/projects/paroli/raw_data/ADB/T1w_new
```