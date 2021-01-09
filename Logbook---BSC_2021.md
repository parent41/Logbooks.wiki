
## 07-01-2020
### Rerun CIVET for ADB to get CT files smoothed at 20mm instead of 30mm
CIVET joblist
```
for file in input/*t1.mnc; do
echo CIVET_Processing_Pipeline -sourcedir input -targetdir output -lsq12 -mean-curvature \
  -mask-hippocampus -resample-surfaces -N3-distance 0 -correct-pve -surface-atlas AAL -interp sinc -template 0.50 -thickness tlaplace 0:20 -area-fwhm 0:40 -volume-fwhm 0:40 -granular -run $(basename $file _t1.mnc)
done > joblist
```
## 09-01-2020
### HA : process BSC
Copy-paste directory structure
```
rsync -a -f"+ */" -f"- *" ./ADB_all/ ./HA/
```
Copy-paste files needed
```
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/final/*tal* /data/chamal/projects/paroli/BSC_validation/HA/BSC_and_GWC/scans/
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/surfaces/*white_surface_left* /data/chamal/projects/paroli/BSC_validation/HA/BSC_and_GWC/surfaces/WM_0_surfaces/
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/surfaces/*white_surface_right* /data/chamal/projects/paroli/BSC_validation/HA/BSC_and_GWC/surfaces/WM_0_surfaces/
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/surfaces/*mid_surface_left* /data/chamal/projects/paroli/BSC_validation/HA/BSC_and_GWC/surfaces/GM_50_surfaces/
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/surfaces/*mid_surface_right* /data/chamal/projects/paroli/BSC_validation/HA/BSC_and_GWC/surfaces/GM_50_surfaces/
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/transforms/surfreg/* /data/chamal/projects/paroli/BSC_validation/HA/BSC_and_GWC/surf_map/
```
Rename t1s
```
rename -n 's/(.*).{4}(\.mnc)/$1$2/' *
```
Rename white_surfaces
```
rename -n 's/(.*).{6}(\.obj)/$1$2/' *
rename -n s/white_surface\.// *
rename -n s/left.obj$/WM_0_surface_left.obj/ *
rename -n s/right.obj$/WM_0_surface_right.obj/ *
```
Rename mid_surfaces
```
rename -n 's/(.*).{6}(\.obj)/$1$2/' *
rename -n s/mid_surface\.// *
rename -n s/left.obj$/GM_50_surface_left.obj/ *
rename -n s/right.obj$/GM_50_surface_right.obj/ *
```
Process BSC
```
module load minc-toolkit/1.9.16 R/3.4.0 R-extras/3.4.0 RMINC/1.5.1.0^minc-toolkit-1.9.16^R-3.4.0 mni.cortical.statistics/0.9.4 qbatch/2.2

# Generate new gray matter surfaces
./methods/generate_gray_surfaces.sh 0 50 25
qbatch joblist_GM_25
./methods/generate_gray_surfaces.sh 0 25 12_5
qbatch joblist_GM_12_5
./methods/generate_gray_surfaces.sh 0 12_5 6_25
qbatch joblist_GM_6_25
./methods/generate_gray_surfaces.sh 12_5 25 18_75
qbatch joblist_GM_18_75

# Generate new white matter surfaces
./methods/generate_white_surfaces.sh
qbatch joblist_WM

# Sample surfaces
module unload minc-toolkit/1.9.16
module load CIVET/1.1.12

./methods/sample_surfaces.sh GM_50
./methods/sample_surfaces.sh GM_25
./methods/sample_surfaces.sh GM_18_75
./methods/sample_surfaces.sh GM_12_5
./methods/sample_surfaces.sh GM_6_25
./methods/sample_surfaces.sh WM_0
./methods/sample_surfaces.sh WM_6_25
./methods/sample_surfaces.sh WM_12_5
./methods/sample_surfaces.sh WM_18_75
./methods/sample_surfaces.sh WM_25
qbatch -N BSC_sample ./methods/joblist_sample

# Fit unsmoothed sigmoid curve
module unload CIVET/1.1.12
module load minc-toolkit/1.9.16

./methods/run_sigmoid_unsmoothed.sh
cd ./methods
qbatch -N BSC_unsmoothed joblist_unsmoothed
cd ..
```

### HA : cortical thickness
Copy-paste files
```
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/thickness/*native_rms_tlaplace_20mm* /data/chamal/projects/paroli/BSC_validation/HA/cortical_thickness/20mm/
```

### HA : process t1/t2 ratio
Copy-paste files needed
```
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/transforms/linear/*_t1_tal.xfm /data/chamal/projects/paroli/BSC_validation/HA/t1w-t2w_ratio/civet_transforms
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/surfaces/*mid_surface_left* /data/chamal/projects/paroli/BSC_validation/HA/t1w-t2w_ratio/mid_surface
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/surfaces/*mid_surface_right* /data/chamal/projects/paroli/BSC_validation/HA/t1w-t2w_ratio/mid_surface
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/transforms/surfreg/* /data/chamal/projects/paroli/BSC_validation/HA/t1w-t2w_ratio/surf_maps
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/native/*_t1.mnc /data/chamal/projects/paroli/BSC_validation/HA/t1w-t2w_ratio/t1w_civet_input
scp /data/chamal/projects/aurelie/HA_data/raw_data/T1/*.mnc /data/chamal/projects/paroli/BSC_validation/HA/t1w-t2w_ratio/T1w_raw
scp /data/chamal/projects/aurelie/HA_data/raw_data/T2/*.mnc /data/chamal/projects/paroli/BSC_validation/HA/t1w-t2w_ratio/T2w_raw
```