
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

# Smooth curves
module unload minc-toolkit/1.9.16
module load CIVET/1.1.12

./methods/smooth_sigmoid.sh
qbatch -N BSC_smoothed ./methods/joblist_smoothed

# Resample
./methods/resample.sh
qbatch joblist_resample
```

### HA : cortical thickness
Copy-paste files
```
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/thickness/*native_rms_tlaplace_20mm* /data/chamal/projects/paroli/BSC_validation/HA/cortical_thickness/20mm/
```
Copy-paste on local computer
```
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/HA/cortical_thickness/20mm/* .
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
Rename raw T1s
```
rename -n 's/.{11}(.*)/$1/' *
rename -n s/-10-MPRAGEADNI_iPAT2_\.// *
rename -n s/-t1_\.// *
rename -n 's/\.mnc$/t1_raw.mnc/' *
```
Rename raw T2s
```
rename -n 's/.{11}(.*)/$1/' *
rename -n s/-t2_av\.// *
rename -n s/-9-T2w_space_\.// *
rename -n 's/\.mnc$/t2_raw.mnc/' *
```
Errors
```
HA0226_2.mnc
```
Process t1w/t2w mid-thickness values
```
module list
Currently Loaded Modulefiles:
  1) quarantine                                  4) mni.cortical.statistics/0.9.4               7) minc-toolkit/1.9.16
  2) R-extras/3.4.0                              5) qbatch/2.2
  3) RMINC/1.5.1.0^minc-toolkit-1.9.16^R-3.4.0   6) R/3.4.0

#Register T2w to T1 using rigid body transformation : transformation
for file in ./T2w_raw/*;
do
echo bestlinreg_g -nmi -lsq6 ./T2w_raw/$(basename $file _t2_raw.mnc)_t2_raw.mnc ./T1w_raw/$(basename $file _t2_raw.mnc)_t1_raw.mnc ./transforms/$(basename $file _t2_raw.mnc)_transform.xfm
done > ./joblist_transform

#Register T2w to T1 using rigid body transformation : resample

for file in ./T2w_raw/*;
do
echo mincresample -like ./T1w_raw/$(basename $file _t2_raw.mnc)_t1_raw.mnc -sinc -short -unsigned -transform ./transforms/$(basename $file _t2_raw.mnc)_transform.xfm ./T2w_raw/$(basename $file _t2_raw.mnc)_t2_raw.mnc ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc
done > ./joblist_resample

#Create T1w/T2w images
for file in ./T2w_raw/*;
do
echo minccalc -expression "(A[0]>0.05*$(mincstats -quiet -max ./T1w_raw/$(basename $file _t2_raw.mnc)_t1_raw.mnc) && A[1]>0.05*$(mincstats -quiet -max ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc))?A[0]/A[1]:0" ./T1w_raw/$(basename $file _t2_raw.mnc)_t1_raw.mnc ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc ./T1w-T2w_volume/$(basename $file _t2_raw.mnc)_ratio.mnc
done > ./joblist_t1t2_volume

#Align your T1 scan with ratio scan
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-stuffs/0.1.24^minc-toolkit-1.9.17 
for file in ./t1w_civet_input/*;
do
echo bestlinreg_g -nmi -lsq6 -close ./t1w_civet_input/$(basename $file _t1.mnc)_t1.mnc ./T1w-T2w_volume/$(basename $file _t1.mnc)_ratio.mnc ./transform_sampling/$(basename $file _t1.mnc)_transform_t1_to_ratio.xfm  
done > ./joblist_transform_sampling

#Get the inverse of the linear transform from CIVET
for file in ./civet_transforms/*;
do
echo xfminvert ./civet_transforms/$(basename $file _t1_tal.xfm)_t1_tal.xfm ./transform_inverse/$(basename $file _t1_tal.xfm)_t1_tal_invert.xfm
done > ./joblist_transform_inverse

#Combine transforms
for file in ./transform_inverse/*;
do
echo xfmconcat ./transform_inverse/$(basename $file _t1_tal_invert.xfm)_t1_tal_invert.xfm ./transform_sampling/$(basename $file _t1_tal_invert.xfm)_transform_t1_to_ratio.xfm ./transform_combined/$(basename $file _t1_tal_invert.xfm)_combined.xfm
done > ./joblist_transform_combine

#Apply transforms to mid_surface
for file in ./transform_combined/*;
do
echo transform_objects ./mid_surface/$(basename $file _combined.xfm)_mid_surface_left_81920.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./mid-surface_transformed/$(basename $file _combined.xfm)_transformed_left.obj 
echo transform_objects ./mid_surface/$(basename $file _combined.xfm)_mid_surface_right_81920.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./mid-surface_transformed/$(basename $file _combined.xfm)_transformed_right.obj 
done > ./joblist_transform_mid-surface

# Evaluate scan values on the mid surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./mid-surface_transformed/$(basename $file _ratio.mnc)_transformed_left.obj ./results/unsmoothed/$(basename $file _ratio.mnc)_mid-thickness_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./mid-surface_transformed/$(basename $file _ratio.mnc)_transformed_right.obj ./results/unsmoothed/$(basename $file _ratio.mnc)_mid-thickness_unsmoothed_right.txt
done > ./joblist_mid-thickness_unsmoothed

# Smooth values
module unload minc-toolkit/1.9.17
module load CIVET/1.1.12
for file in ./results/unsmoothed/*left*;
do
echo depth_potential -smooth 28.28 ./results/unsmoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_unsmoothed_left.txt ./mid-surface_transformed/$(basename $file _mid-thickness_unsmoothed_left.txt)_transformed_left.obj  ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_left.txt
echo depth_potential -smooth 28.28 ./results/unsmoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_unsmoothed_right.txt ./mid-surface_transformed/$(basename $file _mid-thickness_unsmoothed_left.txt)_transformed_right.obj  ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_right.txt
done > ./joblist_mid-thickness_smoothed

# Resample into RSL space
for file in ./results/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./mid_surface/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid_surface_left_81920.obj ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_left.txt ./surf_maps/$(basename $file _mid-thickness_unsmoothed_left.txt)_left_surfmap.sm ./results/resampled/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./mid_surface/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid_surface_right_81920.obj ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_right.txt ./surf_maps/$(basename $file _mid-thickness_unsmoothed_left.txt)_right_surfmap.sm ./results/resampled/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_rsl_right.txt
done > ./joblist_mid-thickness_resampled
```
Copy-paste resuls on local computer
```
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/HA/t1w-t2w_ratio/results/resampled/* .
```

## 12-01-2021
### Make HA_master excel file
Subjects with scans but without demographic info (removed from master excel file for now)
```
HA0038
HA0056
HA0065
```

## 22-01-2021
### CIVET for ADB used the wrong inputs, so use aurélie's correct CIVET output
Copy-paste
```
scp -r /data/chamal/projects/aurelie/CIVET/Output-ADB/* /data/chamal/projects/paroli/CIVET_ADB_aurelie
```
Rerun BSC
```
rsync -a -f"+ */" -f"- *" ./ADB_all/ ./ADB_CIVET_aurelie/
scp /data/chamal/projects/paroli/CIVET_ADB_aurelie/*/final/*_t1_tal.mnc /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/BSC_and_GWC/scans
scp /data/chamal/projects/paroli/CIVET_ADB_aurelie/*/surfaces/*_white_surface_*_81920.obj /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/BSC_and_GWC/surfaces/WM_0_surfaces
scp /data/chamal/projects/paroli/CIVET_ADB_aurelie/*/surfaces/*_mid_surface_left_81920.obj /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/BSC_and_GWC/surfaces/GM_50_surfaces
scp /data/chamal/projects/paroli/CIVET_ADB_aurelie/*/surfaces/*_mid_surface_right_81920.obj /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/BSC_and_GWC/surfaces/GM_50_surfaces
scp /data/chamal/projects/paroli/CIVET_ADB_aurelie/*/transforms/surfreg/*_surfmap.sm /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/BSC_and_GWC/surf_map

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

# Smooth curves
module unload minc-toolkit/1.9.16
module load CIVET/1.1.12

./methods/smooth_sigmoid.sh
qbatch -N BSC_smoothed ./methods/joblist_smoothed

# Resample
./methods/resample.sh
qbatch joblist_resample
```
Rerun t1t2_ratio
```
scp /data/chamal/projects/paroli/CIVET_ADB_aurelie/*/transforms/linear/*_t1_tal.xfm /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/civet_transforms
scp /data/chamal/projects/paroli/CIVET_ADB_aurelie/*/surfaces/*_mid_surface_left_81920.obj /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/mid_surface
scp /data/chamal/projects/paroli/CIVET_ADB_aurelie/*/surfaces/*_mid_surface_right_81920.obj /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/mid_surface
scp /data/chamal/projects/paroli/CIVET_ADB_aurelie/*/transforms/surfreg/*_surfmap.sm /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/surf_maps
scp /data/chamal/projects/paroli/CIVET_ADB_aurelie/*/native/*_t1.mnc /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/t1w_civet_input
mv /data/chamal/projects/paroli/BSC_validation/ADB_all/t1w-t2w_ratio/T1w_raw/* /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/T1w_raw
mv /data/chamal/projects/paroli/BSC_validation/ADB_all/t1w-t2w_ratio/T2w_raw/* /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/T2w_raw

#Register T2w to T1 using rigid body transformation : transformation

module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-stuffs/0.1.24^minc-toolkit-1.9.17 

for file in ./T2w_raw/*;
do
echo bestlinreg_g -nmi -lsq6 ./T2w_raw/$(basename $file _t2_raw.mnc)_t2_raw.mnc ./T1w_raw/$(basename $file _t2_raw.mnc)_t1_raw.mnc ./transforms/$(basename $file _t2_raw.mnc)_transform.xfm
done > ./joblist_transform

#Register T2w to T1 using rigid body transformation : resample

for file in ./T2w_raw/*;
do
echo mincresample -like ./T1w_raw/$(basename $file _t2_raw.mnc)_t1_raw.mnc -sinc -short -unsigned -transform ./transforms/$(basename $file _t2_raw.mnc)_transform.xfm ./T2w_raw/$(basename $file _t2_raw.mnc)_t2_raw.mnc ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc
done > ./joblist_resample

#Create T1w/T2w images
for file in ./T2w_raw/*;
do
echo minccalc -expression "(A[0]>0.05*$(mincstats -quiet -max ./T1w_raw/$(basename $file _t2_raw.mnc)_t1_raw.mnc) && A[1]>0.05*$(mincstats -quiet -max ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc))?A[0]/A[1]:0" ./T1w_raw/$(basename $file _t2_raw.mnc)_t1_raw.mnc ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc ./T1w-T2w_volume/$(basename $file _t2_raw.mnc)_ratio.mnc
done > ./joblist_t1t2_volume

#Align your T1 scan with ratio scan
for file in ./t1w_civet_input/*;
do
echo bestlinreg_g -nmi -lsq6 -close ./t1w_civet_input/$(basename $file _t1.mnc)_t1.mnc ./T1w-T2w_volume/$(basename $file _t1.mnc)_ratio.mnc ./transform_sampling/$(basename $file _t1.mnc)_transform_t1_to_ratio.xfm  
done > ./joblist_transform_sampling

#Get the inverse of the linear transform from CIVET
for file in ./civet_transforms/*;
do
echo xfminvert ./civet_transforms/$(basename $file _t1_tal.xfm)_t1_tal.xfm ./transform_inverse/$(basename $file _t1_tal.xfm)_t1_tal_invert.xfm
done > ./joblist_transform_inverse

#Combine transforms
for file in ./transform_inverse/*;
do
echo xfmconcat ./transform_inverse/$(basename $file _t1_tal_invert.xfm)_t1_tal_invert.xfm ./transform_sampling/$(basename $file _t1_tal_invert.xfm)_transform_t1_to_ratio.xfm ./transform_combined/$(basename $file _t1_tal_invert.xfm)_combined.xfm
done > ./joblist_transform_combine

#Apply transforms to mid_surface
for file in ./transform_combined/*;
do
echo transform_objects ./mid_surface/$(basename $file _combined.xfm)_mid_surface_left_81920.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./mid-surface_transformed/$(basename $file _combined.xfm)_transformed_left.obj 
echo transform_objects ./mid_surface/$(basename $file _combined.xfm)_mid_surface_right_81920.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./mid-surface_transformed/$(basename $file _combined.xfm)_transformed_right.obj 
done > ./joblist_transform_mid-surface

# Evaluate scan values on the mid surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./mid-surface_transformed/$(basename $file _ratio.mnc)_transformed_left.obj ./results/unsmoothed/$(basename $file _ratio.mnc)_mid-thickness_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./mid-surface_transformed/$(basename $file _ratio.mnc)_transformed_right.obj ./results/unsmoothed/$(basename $file _ratio.mnc)_mid-thickness_unsmoothed_right.txt
done > ./joblist_mid-thickness_unsmoothed

# Smooth values

module unload anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-stuffs/0.1.24^minc-toolkit-1.9.17
module load anaconda/2.3 CIVET/1.1.12

for file in ./results/unsmoothed/*left*;
do
echo depth_potential -smooth 28.28 ./results/unsmoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_unsmoothed_left.txt ./mid-surface_transformed/$(basename $file _mid-thickness_unsmoothed_left.txt)_transformed_left.obj  ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_left.txt
echo depth_potential -smooth 28.28 ./results/unsmoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_unsmoothed_right.txt ./mid-surface_transformed/$(basename $file _mid-thickness_unsmoothed_left.txt)_transformed_right.obj  ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_right.txt
done > ./joblist_mid-thickness_smoothed

# Resample into RSL space
for file in ./results/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./mid_surface/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid_surface_left_81920.obj ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_left.txt ./surf_maps/$(basename $file _mid-thickness_unsmoothed_left.txt)_left_surfmap.sm ./results/resampled/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./mid_surface/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid_surface_right_81920.obj ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_right.txt ./surf_maps/$(basename $file _mid-thickness_unsmoothed_left.txt)_right_surfmap.sm ./results/resampled/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_rsl_right.txt
done > ./joblist_mid-thickness_resampled
```
Rerun R1
```
mv /data/chamal/projects/paroli/BSC_validation/ADB_all/R1/qT1_raw/* /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/R1/qT1_raw

#Align your T1w scan with qT1 scan

module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-stuffs/0.1.24^minc-toolkit-1.9.17 

for file in ./qT1_raw/*;
do
echo bestlinreg_g -nmi -lsq6 -close /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/t1w_civet_input/$(basename $file _qt1_raw.mnc)_t1.mnc ./qT1_raw/$(basename $file _qt1_raw.mnc)_qt1_raw.mnc ./transform_align/$(basename $file _qt1_raw.mnc)_transform_align.xfm  
done > ./joblist_transform_align

#Get the inverse of the linear transform from CIVET
for file in /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/civet_transforms/*;
do
echo xfminvert /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/civet_transforms/$(basename $file _t1_tal.xfm)_t1_tal.xfm ./transform_inverse/$(basename $file _t1_tal.xfm)_transform_inverse.xfm
done > ./joblist_transform_inverse

#Combine transforms
for file in ./transform_align/*;
do
echo xfmconcat ./transform_inverse/$(basename $file _transform_align.xfm)_transform_inverse.xfm ./transform_align/$(basename $file _transform_align.xfm)_transform_align.xfm ./transform_combined/$(basename $file _transform_align.xfm)_combined.xfm
done > ./joblist_transform_combine

#Apply transforms to mid_surface
for file in ./transform_combined/*;
do
echo transform_objects /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/mid_surface/$(basename $file _combined.xfm)_mid_surface_left_81920.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./mid-surface_transformed/$(basename $file _combined.xfm)_transformed_left.obj 
echo transform_objects /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/mid_surface/$(basename $file _combined.xfm)_mid_surface_right_81920.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./mid-surface_transformed/$(basename $file _combined.xfm)_transformed_right.obj 
done > ./joblist_transform_mid-surface

# Evaluate scan values on the mid surface - unsmoothed
for file in ./qT1_raw/*;
do
echo volume_object_evaluate ./qT1_raw/$(basename $file _qt1_raw.mnc)_qt1_raw.mnc ./mid-surface_transformed/$(basename $file _qt1_raw.mnc)_transformed_left.obj ./results/unsmoothed/$(basename $file _qt1_raw.mnc)_mid-thickness_unsmoothed_left.txt 
echo volume_object_evaluate ./qT1_raw/$(basename $file _qt1_raw.mnc)_qt1_raw.mnc ./mid-surface_transformed/$(basename $file _qt1_raw.mnc)_transformed_right.obj ./results/unsmoothed/$(basename $file _qt1_raw.mnc)_mid-thickness_unsmoothed_right.txt
done > ./joblist_mid-thickness_unsmoothed

# Smooth values

module unload anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-stuffs/0.1.24^minc-toolkit-1.9.17
module load anaconda/2.3 CIVET/1.1.12

for file in ./results/unsmoothed/*left*;
do
echo depth_potential -smooth 28.28 ./results/unsmoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_unsmoothed_left.txt ./mid-surface_transformed/$(basename $file _mid-thickness_unsmoothed_left.txt)_transformed_left.obj  ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_left.txt
echo depth_potential -smooth 28.28 ./results/unsmoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_unsmoothed_right.txt ./mid-surface_transformed/$(basename $file _mid-thickness_unsmoothed_left.txt)_transformed_right.obj  ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_right.txt
done > ./joblist_mid-thickness_smoothed

# Resample into RSL space
for file in ./results/unsmoothed/*left*; 
do
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/mid_surface/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid_surface_left_81920.obj ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_left.txt /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/surf_maps/$(basename $file _mid-thickness_unsmoothed_left.txt)_left_surfmap.sm ./results/resampled/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/mid_surface/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid_surface_right_81920.obj ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_right.txt /data/chamal/projects/paroli/BSC_validation/ADB_CIVET_aurelie/t1w-t2w_ratio/surf_maps/$(basename $file _mid-thickness_unsmoothed_left.txt)_right_surfmap.sm ./results/resampled/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_rsl_right.txt
done > ./joblist_mid-thickness_resampled

# Compute inverse of resampled values
for file in ./results/resampled/*left*;
do
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results/resampled/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_left.txt ./results/rsl_inverse/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_inv_left.txt
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results/resampled/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_right.txt ./results/rsl_inverse/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_inv_right.txt
done > ./joblist_mid-thickness_rsl_inverse
```

## 2021-03-02
### Sample t1w/t2w values at 25% of CT for all cohorts
For all cohorts
```
####### REDO WITH SURFACES AT 25% OF CT #########

#Create surface at 25% of CT
mkdir 25_surface
mkdir gray_surface
mkdir 25_surface_transformed
mkdir results_25
cd results_25
mkdir unsmoothed
mkdir smoothed
mkdir resampled
cd ..

scp /data/lepage/LAM/data/processed/civet/2.1.0/batch1/output/LAM_7*/surfaces/*_gray_surface_left_81920.obj /data/chamal/projects/paroli/BSC_validation/LAM_controls/t1t2_ratio/gray_surface
scp /data/lepage/LAM/data/processed/civet/2.1.0/batch1/output/LAM_7*/surfaces/*_gray_surface_right_81920.obj /data/chamal/projects/paroli/BSC_validation/LAM_controls/t1t2_ratio/gray_surface

scp /data/lepage/LAM/data/processed/civet/2.1.0/batch1/output/LAM_7*/thickness/*_native_mc_20mm_white_left.txt /data/chamal/projects/paroli/BSC_validation/LAM_controls/curvature
scp /data/lepage/LAM/data/processed/civet/2.1.0/batch1/output/LAM_7*/thickness/*_native_mc_20mm_white_right.txt /data/chamal/projects/paroli/BSC_validation/LAM_controls/curvature

rename -n 's/.{4}(.*)/$1/' *
rename -n 's/^/ADB/' *

for file in ./gray_surface/*left*
        do
                echo average_surfaces ./25_surface/$(basename $file _gray_surface_left_81920.obj)_25_surface_left.obj none none 1 $file ./mid_surface/$(basename $file _gray_surface_left_81920.obj)_mid_surface_left_81920.obj
        done > joblist_25_surface
for file in ./gray_surface/*right*
        do
                echo average_surfaces ./25_surface/$(basename $file _gray_surface_right_81920.obj)_25_surface_right.obj none none 1 $file ./mid_surface/$(basename $file _gray_surface_right_81920.obj)_mid_surface_right_81920.obj
        done >> joblist_25_surface

#Apply transforms to 25_surface
for file in ./transform_combined/*;
do
echo transform_objects ./25_surface/$(basename $file _combined.xfm)_25_surface_left.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_surface_transformed/$(basename $file _combined.xfm)_transformed_left.obj 
echo transform_objects ./25_surface/$(basename $file _combined.xfm)_25_surface_right.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_surface_transformed/$(basename $file _combined.xfm)_transformed_right.obj 
done > ./joblist_transform_25_surface

# Evaluate scan values on the 25_surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_transformed_left.obj ./results_25/unsmoothed/$(basename $file _ratio.mnc)_25_CT_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_transformed_right.obj ./results_25/unsmoothed/$(basename $file _ratio.mnc)_25_CT_unsmoothed_right.txt
done > ./joblist_25_CT_unsmoothed

# Smooth values

module unload anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-stuffs/0.1.24^minc-toolkit-1.9.17
module load anaconda/2.3 CIVET/1.1.12

for file in ./results_25/unsmoothed/*left*;
do
echo depth_potential -smooth 28.28 ./results_25/unsmoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_unsmoothed_left.txt ./25_surface_transformed/$(basename $file _25_CT_unsmoothed_left.txt)_transformed_left.obj  ./results_25/smoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_smoothed_left.txt
echo depth_potential -smooth 28.28 ./results_25/unsmoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_unsmoothed_right.txt ./25_surface_transformed/$(basename $file _25_CT_unsmoothed_left.txt)_transformed_right.obj  ./results_25/smoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_smoothed_right.txt
done > ./joblist_25_CT_smoothed

# Resample into RSL space
for file in ./results_25/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./25_surface/$(basename $file _25_CT_unsmoothed_left.txt)_25_surface_left.obj ./results_25/smoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_smoothed_left.txt ./surf_maps/$(basename $file _25_CT_unsmoothed_left.txt)_left_surfmap.sm ./results_25/resampled/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./25_surface/$(basename $file _25_CT_unsmoothed_left.txt)_25_surface_right.obj ./results_25/smoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_smoothed_right.txt ./surf_maps/$(basename $file _25_CT_unsmoothed_left.txt)_right_surfmap.sm ./results_25/resampled/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_rsl_right.txt
done > ./joblist_25_CT_resampled
```

### Rerun CIVET for ADB and HA to get mean-curvature values
Processing
```
for file in input/*t1.mnc; do
echo CIVET_Processing_Pipeline -sourcedir input -targetdir output -lsq12 -mean-curvature \
  -mask-hippocampus -resample-surfaces -N3-distance 0 -correct-pve -surface-atlas AAL -interp sinc -template 0.50 -thickness tlaplace 0:20 -area-fwhm 0:40 -volume-fwhm 0:40 -granular -run $(basename $file _t1.mnc)
done > joblist
```

## 18-03-2021
### Used wrong CIVET version for all the markers... So have to rerun every marker for every cohort
### BSC and GWC
```
rsync -a -f"+ */" -f"- *" ./BSC_and_GWC ./BSC_and_GWC_new/
scp ./BSC_and_GWC/methods/* ./BSC_and_GWC_new/methods
mv ./BSC_and_GWC/scans/* ./BSC_and_GWC_new/scans
mv ./BSC_and_GWC/surfaces/WM_0_surfaces/* ./BSC_and_GWC_new//surfaces/WM_0_surfaces
mv ./BSC_and_GWC/surfaces/GM_50_surfaces/* ./BSC_and_GWC_new//surfaces/GM_50_surfaces
mv ./BSC_and_GWC/surf_map/* ./BSC_and_GWC_new/surf_map

module load anaconda/5.1.0-python3 minc-toolkit/1.9.16 R/3.4.0 R-extras/3.4.0 rstudio/1.1.463 RMINC/1.5.1.0^minc-toolkit-1.9.16^R-3.4.0 mni.cortical.statistics/0.9.4 qbatch/2.2
module unload minc-toolkit/1.9.16
module load CIVET/2.1.0

./methods/generate_gray_surfaces.sh 0 50 25
qbatch -N ADB joblist_GM_25
./methods/generate_gray_surfaces.sh 0 25 12_5
qbatch -N ADB joblist_GM_12_5
./methods/generate_gray_surfaces.sh 0 12_5 6_25
qbatch -N ADB joblist_GM_6_25
./methods/generate_gray_surfaces.sh 12_5 25 18_75
qbatch -N ADB joblist_GM_18_75

module unload CIVET/2.1.0
module load minc-toolkit/1.9.16 
./methods/generate_white_surfaces.sh
qbatch -N ADB joblist_WM

module unload minc-toolkit/1.9.16
module load CIVET/2.1.0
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
qbatch -N ADB ./methods/joblist_sample

module unload CIVET/2.1.0
module load minc-toolkit/1.9.16 
./methods/run_sigmoid_unsmoothed.sh
cd ./methods
qbatch -N ADB joblist_unsmoothed
cd ..

module unload minc-toolkit/1.9.16
module load CIVET/2.1.0
./methods/smooth_sigmoid.sh
qbatch -N ADB ./methods/joblist_smoothed

./methods/resample.sh
qbatch -N ADB joblist_resample
```
Copy-pastes for analyses
```
scp /data/chamal/projects/paroli/BSC_validation/ADB_all/BSC_and_GWC_new/sigmoid_fit/resampled/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/ADB_results_BSC
scp /data/chamal/projects/paroli/BSC_validation/HA/BSC_and_GWC_new/sigmoid_fit/resampled/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/HA_results_BSC
scp /data/chamal/projects/paroli/BSC_validation/LAM_controls/BSC_and_GWC_new/sigmoid_fit/resampled/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/LAM_results_BSC

scp /data/chamal/projects/paroli/BSC_validation/Analysis/analysis_civet_1.1.12/pipeline_outputs/ADB_results_CT/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/ADB_results_CT
scp /data/chamal/projects/paroli/BSC_validation/Analysis/analysis_civet_1.1.12/pipeline_outputs/HA_results_CT/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/HA_results_CT
scp /data/chamal/projects/paroli/BSC_validation/Analysis/analysis_civet_1.1.12/pipeline_outputs/LAM_results_CT/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/LAM_results_CT

scp /data/chamal/projects/paroli/BSC_validation/Analysis/analysis_civet_1.1.12/pipeline_outputs/ADB_curvature/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/ADB_curvature
scp /data/chamal/projects/paroli/BSC_validation/Analysis/analysis_civet_1.1.12/pipeline_outputs/HA_curvature/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/HA_curvature
scp /data/chamal/projects/paroli/BSC_validation/Analysis/analysis_civet_1.1.12/pipeline_outputs/LAM_curvature/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/LAM_curvature
```
### t1t2_ratio
Processing
```
rm ./results_25/smoothed/*
rm ./results_25/resampled/*

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25/unsmoothed/*left*;
do
echo depth_potential -smooth 28.28 ./results_25/unsmoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_unsmoothed_left.txt ./25_surface_transformed/$(basename $file _25_CT_unsmoothed_left.txt)_transformed_left.obj  ./results_25/smoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_smoothed_left.txt
echo depth_potential -smooth 28.28 ./results_25/unsmoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_unsmoothed_right.txt ./25_surface_transformed/$(basename $file _25_CT_unsmoothed_left.txt)_transformed_right.obj  ./results_25/smoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_smoothed_right.txt
done > ./joblist_25_CT_smoothed
qbatch -N ADB joblist_25_CT_smoothed

for file in ./results_25/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_surface/$(basename $file _25_CT_unsmoothed_left.txt)_25_surface_left.obj ./results_25/smoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_smoothed_left.txt ./surf_maps/$(basename $file _25_CT_unsmoothed_left.txt)_left_surfmap.sm ./results_25/resampled/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_surface/$(basename $file _25_CT_unsmoothed_left.txt)_25_surface_right.obj ./results_25/smoothed/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_smoothed_right.txt ./surf_maps/$(basename $file _25_CT_unsmoothed_left.txt)_right_surfmap.sm ./results_25/resampled/$(basename $file _25_CT_unsmoothed_left.txt)_25_CT_rsl_right.txt
done > ./joblist_25_CT_resampled
qbatch -N ADB joblist_25_CT_resampled
```
copy-pastes for analyses
```
scp /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/results_25/resampled/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/ADB_results_t1t2_ratio
scp /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/results_25/resampled/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/HA_results_t1t2_ratio
scp /data/chamal/projects/paroli/BSC_validation/LAM_controls/t1t2_ratio/results_25/resampled/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/LAM_results_t1t2_ratio
```
### R1
Processing
```
rm ./results/smoothed/*
rm ./results/resampled/*

for file in ./results/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results/unsmoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_unsmoothed_left.txt ./mid-surface_transformed/$(basename $file _mid-thickness_unsmoothed_left.txt)_transformed_left.obj  ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_left.txt
echo depth_potential -smooth 20 ./results/unsmoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_unsmoothed_right.txt ./mid-surface_transformed/$(basename $file _mid-thickness_unsmoothed_left.txt)_transformed_right.obj  ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_right.txt
done > ./joblist_mid-thickness_smoothed
qbatch -N LAM joblist_mid-thickness_smoothed

for file in ./results/unsmoothed/*left*; 
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj /data/chamal/projects/paroli/BSC_validation/ADB_HC/t1w-t2w_ratio/mid_surface/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid_surface_left_81920.obj ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_left.txt /data/chamal/projects/paroli/BSC_validation/ADB_HC/t1w-t2w_ratio/surf_maps/$(basename $file _mid-thickness_unsmoothed_left.txt)_left_surfmap.sm ./results/resampled/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj /data/chamal/projects/paroli/BSC_validation/ADB_HC/t1w-t2w_ratio/mid_surface/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid_surface_right_81920.obj ./results/smoothed/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_smoothed_right.txt /data/chamal/projects/paroli/BSC_validation/ADB_HC/t1w-t2w_ratio/surf_maps/$(basename $file _mid-thickness_unsmoothed_left.txt)_right_surfmap.sm ./results/resampled/$(basename $file _mid-thickness_unsmoothed_left.txt)_mid-thickness_rsl_right.txt
done > ./joblist_mid-thickness_resampled
qbatch -N LAM joblist_mid-thickness_resampled

for file in ./results/resampled/*left*;
do
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results/resampled/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_left.txt ./results/rsl_inverse/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_inv_left.txt
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results/resampled/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_right.txt ./results/rsl_inverse/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_inv_right.txt
done > ./joblist_mid-thickness_rsl_inverse
qbatch -N ADB joblist_mid-thickness_rsl_inverse

```
Copy-pastes for analyses
```
scp /data/chamal/projects/paroli/BSC_validation/ADB_all/R1/results/resampled/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/ADB_results_R1
scp /data/chamal/projects/paroli/BSC_validation/LAM_controls/R1/results/resampled/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/LAM_results_R1
```
## 17-05-2021
### Error : t1t2 ratio was sampled at 75% of CT, not at 25% of CT...
### So redo t1t2 ratio at 25% of CT
### Copy-pastes
```
scp /data/chamal/projects/aurelie/CIVET/Output-ADB/*/surfaces/*_white_surface_left_81920.obj /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/white_surface
scp /data/chamal/projects/aurelie/CIVET/Output-ADB/*/surfaces/*_white_surface_right_81920.obj /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/white_surface

scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/surfaces/*_white_surface_left_81920.obj /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/white_surface
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/surfaces/*_white_surface_right_81920.obj /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/white_surface

scp /data/lepage/LAM/data/processed/civet/2.1.0/batch1/output/LAM_7*/surfaces/*_white_surface_left_81920.obj /data/chamal/projects/paroli/BSC_validation/LAM_controls/t1t2_ratio/white_surface
scp /data/lepage/LAM/data/processed/civet/2.1.0/batch1/output/LAM_7*/surfaces/*_white_surface_right_81920.obj /data/chamal/projects/paroli/BSC_validation/LAM_controls/t1t2_ratio/white_surface
```
### Processing t1t2_ratio (for ADB, HA and LAM)
```
# Upsample T1w to 0.64mm isotropic

module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch

for file in ./T1w_raw/*;
do
echo autocrop -isostep 0.64 $file ./T1w_raw_upsampled/$(basename $file _t1_raw.mnc)_t1w_raw_upsampled.mnc
done > joblist_upsample

#Register T2w to T1w using rigid body transformation : transformation

for file in ./T2w_raw/*;
do
echo bestlinreg_g -nmi -lsq6 ./T2w_raw/$(basename $file _t2_raw.mnc)_t2_raw.mnc ./T1w_raw_upsampled/$(basename $file _t2_raw.mnc)_t1w_raw_upsampled.mnc ./transforms/$(basename $file _t2_raw.mnc)_transform.xfm
done > ./joblist_transform

#Register T2w to T1 using rigid body transformation : resample

for file in ./T2w_raw/*;
do
echo mincresample -like ./T1w_raw_upsampled/$(basename $file _t2_raw.mnc)_t1w_raw_upsampled.mnc -sinc -short -unsigned -transform ./transforms/$(basename $file _t2_raw.mnc)_transform.xfm $file ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc
done > ./joblist_resample

#Create T1w/T2w images
for file in ./T2w_raw/*;
do
echo minccalc -expression "(A[0]>0.05*$(mincstats -quiet -max ./T1w_raw_upsampled/$(basename $file _t2_raw.mnc)_t1w_raw_upsampled.mnc) && A[1]>0.05*$(mincstats -quiet -max ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc))?A[0]/A[1]:0" ./T1w_raw_upsampled/$(basename $file _t2_raw.mnc)_t1w_raw_upsampled.mnc ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc ./T1w-T2w_volume/$(basename $file _t2_raw.mnc)_ratio.mnc
done > ./joblist_t1t2_volume

#Align your T1 scan with ratio scan
for file in ./t1w_civet_input/*;
do
echo bestlinreg_g -nmi -lsq6 -close ./t1w_civet_input/$(basename $file _t1.mnc)_t1.mnc ./T1w-T2w_volume/$(basename $file _t1.mnc)_ratio.mnc ./transform_sampling/$(basename $file _t1.mnc)_transform_t1_to_ratio.xfm  
done > ./joblist_transform_sampling

#Get the inverse of the linear transform from CIVET
for file in ./civet_transforms/*;
do
echo xfminvert ./civet_transforms/$(basename $file _t1_tal.xfm)_t1_tal.xfm ./transform_inverse/$(basename $file _t1_tal.xfm)_t1_tal_invert.xfm
done > ./joblist_transform_inverse

#Combine transforms
for file in ./transform_inverse/*;
do
echo xfmconcat ./transform_inverse/$(basename $file _t1_tal_invert.xfm)_t1_tal_invert.xfm ./transform_sampling/$(basename $file _t1_tal_invert.xfm)_transform_t1_to_ratio.xfm ./transform_combined/$(basename $file _t1_tal_invert.xfm)_combined.xfm
done > ./joblist_transform_combine

# Generate 25% CT surfaces
for file in ./white_surface/*left*
        do
                echo average_surfaces ./25_surface/$(basename $file _white_surface_left_81920.obj)_25_surface_left.obj none none 1 $file ./mid_surface/$(basename $file _white_surface_left_81920.obj)_mid_surface_left_81920.obj
        done > joblist_25_surface
for file in ./white_surface/*right*
        do
                echo average_surfaces ./25_surface/$(basename $file _white_surface_right_81920.obj)_25_surface_right.obj none none 1 $file ./mid_surface/$(basename $file _white_surface_right_81920.obj)_mid_surface_right_81920.obj
        done >> joblist_25_surface

#Apply transforms to 25 GM surfaces
for file in ./transform_combined/*;
do
echo transform_objects ./25_surface/$(basename $file _combined.xfm)_25_surface_left.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_surface_transformed/$(basename $file _combined.xfm)_25_GM_transformed_left.obj 
echo transform_objects ./25_surface/$(basename $file _combined.xfm)_25_surface_right.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_surface_transformed/$(basename $file _combined.xfm)_25_GM_transformed_right.obj 
done > ./joblist_transform_25_GM

# Evaluate scan values on the mid surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_25_GM_transformed_left.obj ./results_25/unsmoothed/$(basename $file _ratio.mnc)_25_GM_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_25_GM_transformed_right.obj ./results_25/unsmoothed/$(basename $file _ratio.mnc)_25_GM_unsmoothed_right.txt
done > ./joblist_25_GM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_left.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_left.obj  ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_right.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_right.obj  ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt
done > ./joblist_25_GM_smoothed

# Resample into RSL space
for file in ./results_25/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_left.obj ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_25/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_right.obj ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_25/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_right.txt
done > ./joblist_25_GM_resampled
```
## 21-05-2021
### Reprocess R1 at 25% of CT in GM
```
#!/bin/bash
# Create R1 images

#Align your T1w scan with qT1 scan

module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch

for file in ./qT1_raw/*;
do
echo bestlinreg_g -nmi -lsq6 -close /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/t1w_civet_input/$(basename $file _qt1_raw.mnc)_t1.mnc $file ./transform_align/$(basename $file _qt1_raw.mnc)_transform_align.xfm  
done > ./joblist_transform_align

#Get the inverse of the linear transform from CIVET
for file in /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/civet_transforms/*;
do
echo xfminvert $file ./transform_inverse/$(basename $file _t1_tal.xfm)_transform_inverse.xfm
done > ./joblist_transform_inverse

#Combine transforms
for file in ./transform_align/*;
do
echo xfmconcat ./transform_inverse/$(basename $file _transform_align.xfm)_transform_inverse.xfm $file ./transform_combined/$(basename $file _transform_align.xfm)_combined.xfm
done > ./joblist_transform_combine

#Apply transforms to 25_surface
for file in ./transform_combined/*;
do
echo transform_objects /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/25_surface/$(basename $file _combined.xfm)_25_surface_left.obj $file ./25_surface_transformed/$(basename $file _combined.xfm)_25_GM_transformed_left.obj 
echo transform_objects /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/25_surface/$(basename $file _combined.xfm)_25_surface_right.obj $file ./25_surface_transformed/$(basename $file _combined.xfm)_25_GM_transformed_right.obj 
done > ./joblist_transform_25_surface

# Evaluate scan values on the 25_surface - unsmoothed
for file in ./qT1_raw/*;
do
echo volume_object_evaluate $file ./25_surface_transformed/$(basename $file _qt1_raw.mnc)_25_GM_transformed_left.obj ./results_25/unsmoothed/$(basename $file _qt1_raw.mnc)_25_GM_unsmoothed_left.txt 
echo volume_object_evaluate $file ./25_surface_transformed/$(basename $file _qt1_raw.mnc)_25_GM_transformed_right.obj ./results_25/unsmoothed/$(basename $file _qt1_raw.mnc)_25_GM_unsmoothed_right.txt
done > ./joblist_25_GM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_left.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_left.obj  ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_right.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_right.obj  ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt
done > ./joblist_25_GM_smoothed

# Resample into RSL space
for file in ./results_25/unsmoothed/*left*; 
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_left.obj ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_25/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_right.obj ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_25/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_right.txt
done > ./joblist_25_GM_resampled

# Compute inverse of resampled values
for file in ./results_25/resampled/*left*;
do
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results_25/resampled/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_left.txt ./results_25/rsl_inverse/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_inv_left.txt
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results_25/resampled/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_right.txt ./results_25/rsl_inverse/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_inv_right.txt
done > ./joblist_25_GM_rsl_inverse
```
## 25-05-2021
### Process R1 for HA
copy-pastes
```
scp /data/chamal/projects/healthy-aging/subjects/*/mri/minc/*/*T1_Images* /data/chamal/projects/paroli/BSC_validation/HA/R1/qT1_raw
```
Processing
```
#Align your T1w scan with qT1 scan

module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch

for file in ./qT1_raw/*;
do
echo bestlinreg_g -nmi -lsq6 -close /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/t1w_civet_input/$(basename $file _qt1_raw.mnc)_t1.mnc $file ./transform_align/$(basename $file _qt1_raw.mnc)_transform_align.xfm  
done > ./joblist_transform_align

#Get the inverse of the linear transform from CIVET
for file in /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/civet_transforms/*;
do
echo xfminvert $file ./transform_inverse/$(basename $file _t1_tal.xfm)_transform_inverse.xfm
done > ./joblist_transform_inverse

#Combine transforms
for file in ./transform_align/*;
do
echo xfmconcat ./transform_inverse/$(basename $file _transform_align.xfm)_transform_inverse.xfm $file ./transform_combined/$(basename $file _transform_align.xfm)_combined.xfm
done > ./joblist_transform_combine

#Apply transforms to 25_surface
for file in ./transform_combined/*;
do
echo transform_objects /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/25_surface/$(basename $file _combined.xfm)_25_surface_left.obj $file ./25_surface_transformed/$(basename $file _combined.xfm)_25_GM_transformed_left.obj 
echo transform_objects /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/25_surface/$(basename $file _combined.xfm)_25_surface_right.obj $file ./25_surface_transformed/$(basename $file _combined.xfm)_25_GM_transformed_right.obj 
done > ./joblist_transform_25_surface

# Evaluate scan values on the 25_surface - unsmoothed
for file in ./qT1_raw/*;
do
echo volume_object_evaluate $file ./25_surface_transformed/$(basename $file _qt1_raw.mnc)_25_GM_transformed_left.obj ./results_25/unsmoothed/$(basename $file _qt1_raw.mnc)_25_GM_unsmoothed_left.txt 
echo volume_object_evaluate $file ./25_surface_transformed/$(basename $file _qt1_raw.mnc)_25_GM_transformed_right.obj ./results_25/unsmoothed/$(basename $file _qt1_raw.mnc)_25_GM_unsmoothed_right.txt
done > ./joblist_25_GM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_left.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_left.obj  ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_right.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_right.obj  ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt
done > ./joblist_25_GM_smoothed

# Resample into RSL space
for file in ./results_25/unsmoothed/*left*; 
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_left.obj ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_25/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_right.obj ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_25/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_right.txt
done > ./joblist_25_GM_resampled

# Compute inverse of resampled values
for file in ./results_25/resampled/*left*;
do
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results_25/resampled/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_left.txt ./results_25/rsl_inverse/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_inv_left.txt
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results_25/resampled/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_right.txt ./results_25/rsl_inverse/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_inv_right.txt
done > ./joblist_25_GM_rsl_inverse

# x1000
for file in ./results_25/resampled/*left*;
do
echo vertstats_math -old_style_file -mult ./bunch_of_1000.txt ./results_25/rsl_inverse/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_inv_left.txt ./results_25/rsl_inverse_times1000/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_inv_times1000_left.txt
echo vertstats_math -old_style_file -mult ./bunch_of_1000.txt ./results_25/rsl_inverse/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_inv_right.txt ./results_25/rsl_inverse_times1000/$(basename $file _25_GM_rsl_left.txt)_25_GM_rsl_inv_times1000_right.txt
done > ./joblist_25_GM_rsl_inverse_times1000
```
## 31-05-2021
### Process T1w/T2w ratio at 25% of CT in WM for all cohorts
Copy-pastes
```
scp /data/chamal/projects/paroli/BSC_validation/ADB_all/BSC_and_GWC/surfaces/WM_25_surfaces/* /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/25_WM_surface
scp /data/chamal/projects/paroli/BSC_validation/LAM*/BSC_and_GWC/surfaces/WM_25_surfaces/* /data/chamal/projects/paroli/BSC_validation/LAM*/t1t2_ratio/25_WM_surface
scp /data/chamal/projects/paroli/BSC_validation/HA/BSC_and_GWC/surfaces/WM_25_surfaces/* /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/25_WM_surface
```
Processing
```
#Apply transforms to 25 GM surfaces
for file in ./transform_combined/*;
do
echo transform_objects ./25_WM_surface/$(basename $file _combined.xfm)_WM_25_surface_left.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_WM_surface_transformed/$(basename $file _combined.xfm)_25_WM_transformed_left.obj 
echo transform_objects ./25_WM_surface/$(basename $file _combined.xfm)_WM_25_surface_right.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_WM_surface_transformed/$(basename $file _combined.xfm)_25_WM_transformed_right.obj 
done > ./joblist_transform_25_WM

# Evaluate scan values on the mid surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_WM_surface_transformed/$(basename $file _ratio.mnc)_25_WM_transformed_left.obj ./results_25_WM/unsmoothed/$(basename $file _ratio.mnc)_25_WM_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_WM_surface_transformed/$(basename $file _ratio.mnc)_25_WM_transformed_right.obj ./results_25_WM/unsmoothed/$(basename $file _ratio.mnc)_25_WM_unsmoothed_right.txt
done > ./joblist_25_WM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25_WM/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_25_WM/unsmoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_unsmoothed_left.txt ./25_WM_surface_transformed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_transformed_left.obj  ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_25_WM/unsmoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_unsmoothed_right.txt ./25_WM_surface_transformed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_transformed_right.obj  ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_right.txt
done > ./joblist_25_WM_smoothed

# Resample into RSL space
for file in ./results_25_WM/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_WM_surface/$(basename $file _25_WM_unsmoothed_left.txt)_WM_25_surface_left.obj ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_left.txt ./surf_maps/$(basename $file _25_WM_unsmoothed_left.txt)_left_surfmap.sm ./results_25_WM/resampled/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_WM_surface/$(basename $file _25_WM_unsmoothed_left.txt)_WM_25_surface_right.obj ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_right.txt ./surf_maps/$(basename $file _25_WM_unsmoothed_left.txt)_right_surfmap.sm ./results_25_WM/resampled/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_rsl_right.txt
done > ./joblist_25_WM_resampled
```
## 2021-06-08
### Process BSC for BigBrain
Inputs:
> scans = full8_400um_2009b_sym.mnc

> surfaces = gray_left_rsl_327680_2009b_sym.obj ; gray_right_rsl_327680_2009b_sym.obj ; white_left_rsl_327680_2009b_sym.obj ; white_right_rsl_327680_2009b_sym.obj

Generate mid_surface
```
average_surfaces mid_right_rsl_327680_2009b_sym.obj none none 1 white_right_rsl_327680_2009b_sym.obj gray_right_rsl_327680_2009b_sym.obj
average_surfaces mid_left_rsl_327680_2009b_sym.obj none none 1 white_left_rsl_327680_2009b_sym.obj gray_left_rsl_327680_2009b_sym.obj
```
Process BSC
```
#!/bin/bash

# Load modules
module load anaconda/5.1.0-python3 minc-toolkit/1.9.16 R/3.4.0 R-extras/3.4.0 rstudio/1.1.463 RMINC/1.5.1.0^minc-toolkit-1.9.16^R-3.4.0 mni.cortical.statistics/0.9.4 qbatch/2.2
module unload minc-toolkit/1.9.16
module load CIVET/2.1.0

# Generate new gray matter surfaces
./methods/generate_gray_surfaces.sh 0 50 25
./joblist_GM_25
./methods/generate_gray_surfaces.sh 0 25 12_5
./joblist_GM_12_5
./methods/generate_gray_surfaces.sh 0 12_5 6_25
./joblist_GM_6_25
./methods/generate_gray_surfaces.sh 12_5 25 18_75
./joblist_GM_18_75

# Generate new white matter surfaces
module unload CIVET/2.1.0
module load minc-toolkit/1.9.16 
./methods/generate_white_surfaces.sh
./joblist_WM

# Sample surfaces
module unload minc-toolkit/1.9.16
module load CIVET/2.1.0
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
./methods/joblist_sample

# Divide sampled surfaces by 100
for file in ./samples/*;
do
echo vertstats_math -old_style_file -div $file ./bunch_of_100.txt ./samples_div_100/$(basename $file .txt)_div100.txt
done > ./joblist_div100
./joblist_div100

# Fit unsmoothed sigmoid curve
module unload CIVET/2.1.0
module load minc-toolkit/1.9.16 
cd ./methods
sigmoid_unsmoothed_left_BigBrain.R
sigmoid_unsmoothed_right_BigBrain.R

# Smooth curves
module unload minc-toolkit/1.9.16
module load CIVET/2.1.0
./methods/smooth_sigmoid_BigBrain.sh
./methods/joblist_smoothed_all

# Take only first 40962 vertices of every vertex file
for file in ./sigmoid_fit/smoothed/*
do
head -n 40962 $file > ./sigmoid_fit/smoothed_40962/$(basename $file .txt)_40962.txt
done
```
## 2021-06-10
### HA : t1t2 ratio with stephanie's t1t2_ratio volumes
Copy-pastes
```
scp /data/chamal/projects/stephanie/HA_subcortical/myelination/*ratio.mnc /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/T1w-T2w_volume_steph
```
Processing
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch

for file in ./T1w-T2w_volume_steph/*;
do
echo volume_object_evaluate ./T1w-T2w_volume_steph/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_25_GM_transformed_left.obj ./results_25_steph/unsmoothed/$(basename $file _ratio.mnc)_25_GM_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume_steph/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_25_GM_transformed_right.obj ./results_25_steph/unsmoothed/$(basename $file _ratio.mnc)_25_GM_unsmoothed_right.txt
done > ./joblist_25_GM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25_steph/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_25_steph/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_left.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_left.obj  ./results_25_steph/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_25_steph/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_right.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_right.obj  ./results_25_steph/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt
done > ./joblist_25_GM_smoothed

# Resample into RSL space
for file in ./results_25_steph/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_left.obj ./results_25_steph/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_25_steph/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_right.obj ./results_25_steph/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_25_steph/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_right.txt
done > ./joblist_25_GM_resampled
```
## 2021-06-11
### Process t1t2 ratio at 50% of GM for all cohorts
Process
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch

######## t1t2 ratio at 50% of CT in GM
# Evaluate scan values on the mid surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./mid-surface_transformed/$(basename $file _ratio.mnc)_transformed_left.obj ./results_50/unsmoothed/$(basename $file _ratio.mnc)_50_GM_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./mid-surface_transformed/$(basename $file _ratio.mnc)_transformed_right.obj ./results_50/unsmoothed/$(basename $file _ratio.mnc)_50_GM_unsmoothed_right.txt
done > ./joblist_50_GM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_50/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_50/unsmoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_unsmoothed_left.txt ./mid-surface_transformed/$(basename $file _50_GM_unsmoothed_left.txt)_transformed_left.obj  ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_50/unsmoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_unsmoothed_right.txt ./mid-surface_transformed/$(basename $file _50_GM_unsmoothed_left.txt)_transformed_right.obj  ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_right.txt
done > ./joblist_50_GM_smoothed

# Resample into RSL space
for file in ./results_50/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_surface/$(basename $file _50_GM_unsmoothed_left.txt)_25_surface_left.obj ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_left.txt ./surf_maps/$(basename $file _50_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_50/resampled/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_surface/$(basename $file _50_GM_unsmoothed_left.txt)_25_surface_right.obj ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_right.txt ./surf_maps/$(basename $file _50_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_50/resampled/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_rsl_right.txt
done > ./joblist_50_GM_resampled
```
## 2021-06-14
### Process R1 at 50% of CT
Process
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch

for file in ./qT1_raw/*;
do
echo volume_object_evaluate $file ./mid-surface_transformed/$(basename $file _qt1_raw.mnc)_transformed_left.obj ./results_50/unsmoothed/$(basename $file _qt1_raw.mnc)_50_GM_unsmoothed_left.txt 
echo volume_object_evaluate $file ./mid-surface_transformed/$(basename $file _qt1_raw.mnc)_transformed_right.obj ./results_50/unsmoothed/$(basename $file _qt1_raw.mnc)_50_GM_unsmoothed_right.txt
done > ./joblist_50_GM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_50/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_50/unsmoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_unsmoothed_left.txt ./mid-surface_transformed/$(basename $file _50_GM_unsmoothed_left.txt)_transformed_left.obj  ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_50/unsmoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_unsmoothed_right.txt ./mid-surface_transformed/$(basename $file _50_GM_unsmoothed_left.txt)_transformed_right.obj  ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_right.txt
done > ./joblist_50_GM_smoothed

# Resample into RSL space
for file in ./results_50/unsmoothed/*left*; 
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ../t1t2_ratio/mid_surface/$(basename $file _50_GM_unsmoothed_left.txt)_mid_surface_left_81920.obj ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_left.txt ../t1t2_ratio/surf_maps/$(basename $file _50_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_50/resampled/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ../t1t2_ratio/mid_surface/$(basename $file _50_GM_unsmoothed_left.txt)_mid_surface_right_81920.obj ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_right.txt ../t1t2_ratio/surf_maps/$(basename $file _50_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_50/resampled/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_rsl_right.txt
done > ./joblist_50_GM_resampled

# Compute inverse of resampled values
for file in ./results_50/resampled/*left*;
do
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results_50/resampled/$(basename $file _50_GM_rsl_left.txt)_50_GM_rsl_left.txt ./results_50/rsl_inverse/$(basename $file _50_GM_rsl_left.txt)_50_GM_rsl_inv_left.txt
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results_50/resampled/$(basename $file _50_GM_rsl_left.txt)_50_GM_rsl_right.txt ./results_50/rsl_inverse/$(basename $file _50_GM_rsl_left.txt)_50_GM_rsl_inv_right.txt
done > ./joblist_50_GM_rsl_inverse

# x1000
for file in ./results_50/resampled/*left*;
do
echo vertstats_math -old_style_file -mult ./bunch_of_1000.txt ./results_50/rsl_inverse/$(basename $file _50_GM_rsl_left.txt)_50_GM_rsl_inv_left.txt ./results_50/rsl_inverse_times1000/$(basename $file _50_GM_rsl_left.txt)_50_GM_rsl_inv_times1000_left.txt
echo vertstats_math -old_style_file -mult ./bunch_of_1000.txt ./results_50/rsl_inverse/$(basename $file _50_GM_rsl_left.txt)_50_GM_rsl_inv_right.txt ./results_50/rsl_inverse_times1000/$(basename $file _50_GM_rsl_left.txt)_50_GM_rsl_inv_times1000_right.txt
done > ./joblist_50_GM_rsl_inverse_times1000
```
## 2021-06-16
### Get unsmoothed files
Mean_curvature
```
ADB
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/aurelieb/CIVET/output/*/thickness/*_native_mc_rsl_0mm_white_right.txt paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_curvature_unsmoothed
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/aurelieb/CIVET/output/*/thickness/*_native_mc_rsl_0mm_white_left.txt paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_curvature_unsmoothed
LAM
scp /data/lepage/LAM/data/processed/civet/2.1.0/batch1/output/*/thickness/*_native_mc_rsl_0mm_white_left.txt /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_curvature_unsmoothed
scp /data/lepage/LAM/data/processed/civet/2.1.0/batch1/output/*/thickness/*_native_mc_rsl_0mm_white_right.txt /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_curvature_unsmoothed
```
Thickness
```
ADB
scp /data/chamal/projects/aurelie/CIVET/Output-ADB/*/thickness/*_native_rms_rsl_tlaplace_0mm_left.txt /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_CT_rsl_only
scp /data/chamal/projects/aurelie/CIVET/Output-ADB/*/thickness/*_native_rms_rsl_tlaplace_0mm_right.txt /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_CT_rsl_only
LAM
scp /data/lepage/LAM/data/processed/civet/2.1.0/batch1/output/*/thickness/*_native_rms_rsl_tlaplace_0mm_left.txt /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_CT_unsmoothed
scp /data/lepage/LAM/data/processed/civet/2.1.0/batch1/output/*/thickness/*_native_rms_rsl_tlaplace_0mm_right.txt /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_CT_unsmoothed
HA
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/thickness/*_native_rms_tlaplace_0mm_left.txt /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_CT_unsmoothed
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/thickness/*_native_rms_tlaplace_0mm_right.txt /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_CT_unsmoothed
```
### Run CIVET for HA to get unsmoothed mean_curvature files
```
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/aurelie/CIVET/Input_T1/HA/* /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_HA/input
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/aurelie/CIVET/Input_mask/HA/* /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_HA/input

module load cobralab/2019b

for file in input/*t1.mnc; do
echo CIVET_Processing_Pipeline -sourcedir input -targetdir output -lsq12 -mean-curvature \
  -mask-hippocampus -resample-surfaces -N3-distance 0 -correct-pve -surface-atlas AAL -interp sinc -template 0.50 -thickness tlaplace 0:20 -area-fwhm 0:40 -volume-fwhm 0:40 -granular -run $(basename $file _t1.mnc)
done > joblist
```
### Process all markers : resampled but not smoothed
t1t2_ratio
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch

# Evaluate scan values on the 25 surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_25_GM_transformed_left.obj ./results_25/unsmoothed/$(basename $file _ratio.mnc)_t1t2_25GM_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_25_GM_transformed_right.obj ./results_25/unsmoothed/$(basename $file _ratio.mnc)_t1t2_25GM_right.txt
done > ./joblist_25_GM_unsmoothed

# Resample into RSL space

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_surface/$(basename $file _t1t2_25GM_left.txt)_25_surface_left.obj ./results_25/unsmoothed/$(basename $file _t1t2_25GM_left.txt)_t1t2_25GM_left.txt ./surf_maps/$(basename $file _t1t2_25GM_left.txt)_left_surfmap.sm ./results_25/resampled_only/$(basename $file _left.txt)_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_surface/$(basename $file _t1t2_25GM_left.txt)_25_surface_right.obj ./results_25/unsmoothed/$(basename $file _t1t2_25GM_left.txt)_t1t2_25GM_right.txt ./surf_maps/$(basename $file _t1t2_25GM_left.txt)_right_surfmap.sm ./results_25/resampled_only/$(basename $file _left.txt)_right.txt
done > ./joblist_25_GM_resampled
```
R1
```
# Resample into RSL space
for file in ./results_25/unsmoothed/*left*; 
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ../t1t2_ratio/25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_left.obj ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_left.txt ../t1t2_ratio/surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_25/resampled_only/$(basename $file _25_GM_unsmoothed_left.txt)_R1_25GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ../t1t2_ratio/25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_right.obj ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_right.txt ../t1t2_ratio/surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_25/resampled_only/$(basename $file _25_GM_unsmoothed_left.txt)_R1_25GM_rsl_right.txt
done > ./joblist_25_GM_resampled

# Compute inverse of resampled values
for file in ./results_25/resampled_only/*left*;
do
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results_25/resampled_only/$(basename $file _R1_25GM_rsl_left.txt)_R1_25GM_rsl_left.txt ./results_25/resampled_only_inverse/$(basename $file _left.txt)_inv_left.txt
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results_25/resampled_only/$(basename $file _R1_25GM_rsl_left.txt)_R1_25GM_rsl_right.txt ./results_25/resampled_only_inverse/$(basename $file _left.txt)_inv_right.txt
done > ./joblist_R1_25GM_rsl_inverse

# x1000
for file in ./results_25/resampled_only/*left*;
do
echo vertstats_math -old_style_file -mult ./bunch_of_1000.txt ./results_25/resampled_only_inverse/$(basename $file _R1_25GM_rsl_left.txt)_R1_25GM_rsl_inv_left.txt ./results_25/resampled_only_inverse_times1000/$(basename $file _left.txt)_times1000_left.txt
echo vertstats_math -old_style_file -mult ./bunch_of_1000.txt ./results_25/resampled_only_inverse/$(basename $file _R1_25GM_rsl_left.txt)_R1_25GM_rsl_inv_right.txt ./results_25/resampled_only_inverse_times1000/$(basename $file _left.txt)_times1000_right.txt
done > ./joblist_R1_25GM_rsl_inverse_times1000



```
BSC and GWC
```

# Take first 40962 lines of BSC files
for file in ./sigmoid_fit/unsmoothed/*.txt
do
head -n 40962 $file > ./sigmoid_fit/unsmoothed/$(basename $file .txt)_40962.txt
done

for file in ./sigmoid_fit/unsmoothed/*_model_c_left_log_40962.txt
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./surfaces/GM_50_surfaces/$(basename $file _model_c_left_log_40962.txt)_GM_50_surface_left.obj $file ./surf_map/$(basename $file _model_c_left_log_40962.txt)_left_surfmap.sm ./sigmoid_fit/resampled_only/$(basename $file .txt)_rsl.txt
done > joblist_resample

for file in ./sigmoid_fit/unsmoothed/*_model_c_right_log_40962.txt
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./surfaces/GM_50_surfaces/$(basename $file _model_c_right_log_40962.txt)_GM_50_surface_right.obj $file ./surf_map/$(basename $file _model_c_right_log_40962.txt)_right_surfmap.sm ./sigmoid_fit/resampled_only/$(basename $file .txt)_rsl.txt
done >> joblist_resample

for file in ./sigmoid_fit/unsmoothed/*_model_c_left_40962.txt
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./surfaces/GM_50_surfaces/$(basename $file _model_c_left_40962.txt)_GM_50_surface_left.obj $file ./surf_map/$(basename $file _model_c_left_40962.txt)_left_surfmap.sm ./sigmoid_fit/resampled_only/$(basename $file .txt)_rsl.txt
done >> joblist_resample

for file in ./sigmoid_fit/unsmoothed/*_model_c_right_40962.txt
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./surfaces/GM_50_surfaces/$(basename $file _model_c_right_40962.txt)_GM_50_surface_right.obj $file ./surf_map/$(basename $file _model_c_right_40962.txt)_right_surfmap.sm ./sigmoid_fit/resampled_only/$(basename $file .txt)_rsl.txt
done >> joblist_resample

for file in ./sigmoid_fit/unsmoothed/*_model_ratio_left_40962.txt
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./surfaces/GM_50_surfaces/$(basename $file _model_ratio_left_40962.txt)_GM_50_surface_left.obj $file ./surf_map/$(basename $file _model_ratio_left_40962.txt)_left_surfmap.sm ./sigmoid_fit/resampled_only/$(basename $file .txt)_rsl.txt
done >> joblist_resample

for file in ./sigmoid_fit/unsmoothed/*_model_ratio_right_40962.txt
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./surfaces/GM_50_surfaces/$(basename $file _model_ratio_right_40962.txt)_GM_50_surface_right.obj $file ./surf_map/$(basename $file _model_ratio_right_40962.txt)_right_surfmap.sm ./sigmoid_fit/resampled_only/$(basename $file .txt)_rsl.txt
done >> joblist_resample
```
Copy-pastes
```
scp /data/chamal/projects/paroli/BSC_validation/ADB_all/t1t2_ratio/results_25/resampled_only/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_t1t2_ratio_25_rsl_only
scp /data/chamal/projects/paroli/BSC_validation/ADB_all/R1/results_25/resampled_only_inverse_times1000/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_R1_25_rsl_only
scp /data/chamal/projects/paroli/BSC_validation/ADB_all/BSC_and_GWC/sigmoid_fit/resampled_only/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_BSC_rsl_only

scp /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio/results_25/resampled_only/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_t1t2_ratio_25_rsl_only
scp /data/chamal/projects/paroli/BSC_validation/HA/R1/results_25/resampled_only_inverse_times1000/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_R1_25_rsl_only
scp /data/chamal/projects/paroli/BSC_validation/HA/BSC_and_GWC/sigmoid_fit/resampled_only/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_BSC_rsl_only

scp /data/chamal/projects/paroli/BSC_validation/LAM_controls/t1t2_ratio/results_25/resampled_only/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_t1t2_ratio_25_rsl_only
scp /data/chamal/projects/paroli/BSC_validation/LAM_controls/R1/results_25/resampled_only_inverse_times1000/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_R1_25_rsl_only
scp /data/chamal/projects/paroli/BSC_validation/LAM_controls/BSC_and_GWC/sigmoid_fit/resampled_only/* /data/chamal/projects/paroli/BSC_validation/Analysis/pipeline_outputs/all_BSC_rsl_only
```
## 2021-06-18
### Reprocess t1t2_ratio with only one T2w instead of t2w-average for HA cohort
Copy-pastes
```
scp /data/chamal/projects/healthy-aging/subjects/*/mri/minc/*/*t2_1.mnc /data/chamal/projects/paroli/BSC_validation/HA/t1t2_ratio
scp ./t1t2_ratio/25_surface/* ./t1t2_ratio_new/25_surface/
scp ./t1t2_ratio/25_WM_surface/* ./t1t2_ratio_new/25_WM_surface/
scp ./t1t2_ratio/75_surface/* ./t1t2_ratio_new/75_surface/
scp ./t1t2_ratio/civet_transforms/* ./t1t2_ratio_new/civet_transforms/
scp ./t1t2_ratio/gray_surface/* ./t1t2_ratio_new/gray_surface/
scp ./t1t2_ratio/mid_surface/* ./t1t2_ratio_new/mid_surface/
scp ./t1t2_ratio/surf_maps/* ./t1t2_ratio_new/surf_maps/
scp ./t1t2_ratio/t1w_civet_input/* ./t1t2_ratio_new/t1w_civet_input/
scp ./t1t2_ratio/T1w_raw/* ./t1t2_ratio_new/T1w_raw/
scp ./t1t2_ratio/T2w_raw_first/* ./t1t2_ratio_new/T2w_raw/
scp ./t1t2_ratio/white_surface/* ./t1t2_ratio_new/white_surface/
```
Processing
```
#!/bin/bash
# Create T1w/T2w images

# Upsample T1w to 0.64mm isotropic

module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch

for file in ./T1w_raw/*;
do
echo autocrop -isostep 0.64 $file ./T1w_raw_upsampled/$(basename $file _t1_raw.mnc)_t1w_raw_upsampled.mnc
done > joblist_upsample

#Register T2w to T1w using rigid body transformation : transformation

for file in ./T2w_raw/*;
do
echo bestlinreg_g -nmi -lsq6 ./T2w_raw/$(basename $file _t2_raw.mnc)_t2_raw.mnc ./T1w_raw_upsampled/$(basename $file _t2_raw.mnc)_t1w_raw_upsampled.mnc ./transforms/$(basename $file _t2_raw.mnc)_transform.xfm
done > ./joblist_transform

#Register T2w to T1 using rigid body transformation : resample

for file in ./T2w_raw/*;
do
echo mincresample -like ./T1w_raw_upsampled/$(basename $file _t2_raw.mnc)_t1w_raw_upsampled.mnc -sinc -short -unsigned -transform ./transforms/$(basename $file _t2_raw.mnc)_transform.xfm $file ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc
done > ./joblist_resample

#Create T1w/T2w images
for file in ./T2w_raw/*;
do
echo minccalc -expression "(A[0]>0.05*$(mincstats -quiet -max ./T1w_raw_upsampled/$(basename $file _t2_raw.mnc)_t1w_raw_upsampled.mnc) && A[1]>0.05*$(mincstats -quiet -max ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc))?A[0]/A[1]:0" ./T1w_raw_upsampled/$(basename $file _t2_raw.mnc)_t1w_raw_upsampled.mnc ./resample/$(basename $file _t2_raw.mnc)_T2_lsq6.mnc ./T1w-T2w_volume/$(basename $file _t2_raw.mnc)_ratio.mnc
done > ./joblist_t1t2_volume

#Align your T1 scan with ratio scan
for file in ./t1w_civet_input/*;
do
echo bestlinreg_g -nmi -lsq6 -close ./t1w_civet_input/$(basename $file _t1.mnc)_t1.mnc ./T1w-T2w_volume/$(basename $file _t1.mnc)_ratio.mnc ./transform_sampling/$(basename $file _t1.mnc)_transform_t1_to_ratio.xfm  
done > ./joblist_transform_sampling

#Get the inverse of the linear transform from CIVET
for file in ./civet_transforms/*;
do
echo xfminvert ./civet_transforms/$(basename $file _t1_tal.xfm)_t1_tal.xfm ./transform_inverse/$(basename $file _t1_tal.xfm)_t1_tal_invert.xfm
done > ./joblist_transform_inverse

#Combine transforms
for file in ./transform_inverse/*;
do
echo xfmconcat ./transform_inverse/$(basename $file _t1_tal_invert.xfm)_t1_tal_invert.xfm ./transform_sampling/$(basename $file _t1_tal_invert.xfm)_transform_t1_to_ratio.xfm ./transform_combined/$(basename $file _t1_tal_invert.xfm)_combined.xfm
done > ./joblist_transform_combine

#Apply transforms to 25 GM surfaces
for file in ./transform_combined/*;
do
echo transform_objects ./25_surface/$(basename $file _combined.xfm)_25_surface_left.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_surface_transformed/$(basename $file _combined.xfm)_25_GM_transformed_left.obj 
echo transform_objects ./25_surface/$(basename $file _combined.xfm)_25_surface_right.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_surface_transformed/$(basename $file _combined.xfm)_25_GM_transformed_right.obj 
done > ./joblist_transform_25_GM

# Evaluate scan values on the 25 surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_25_GM_transformed_left.obj ./results_25/unsmoothed/$(basename $file _ratio.mnc)_25_GM_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_25_GM_transformed_right.obj ./results_25/unsmoothed/$(basename $file _ratio.mnc)_25_GM_unsmoothed_right.txt
done > ./joblist_25_GM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_left.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_left.obj  ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_right.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_right.obj  ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt
done > ./joblist_25_GM_smoothed

# Resample into RSL space
for file in ./results_25/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_left.obj ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_25/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_right.obj ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_25/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_right.txt
done > ./joblist_25_GM_resampled

######## For 25% WM

module unload CIVET/2.1.0 
module load minc-toolkit/1.9.17

#Apply transforms to 25 WM surfaces
for file in ./transform_combined/*;
do
echo transform_objects ./25_WM_surface/$(basename $file _combined.xfm)_WM_25_surface_left.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_WM_surface_transformed/$(basename $file _combined.xfm)_25_WM_transformed_left.obj 
echo transform_objects ./25_WM_surface/$(basename $file _combined.xfm)_WM_25_surface_right.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_WM_surface_transformed/$(basename $file _combined.xfm)_25_WM_transformed_right.obj 
done > ./joblist_transform_25_WM

# Evaluate scan values on the 25 WM surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_WM_surface_transformed/$(basename $file _ratio.mnc)_25_WM_transformed_left.obj ./results_25_WM/unsmoothed/$(basename $file _ratio.mnc)_25_WM_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_WM_surface_transformed/$(basename $file _ratio.mnc)_25_WM_transformed_right.obj ./results_25_WM/unsmoothed/$(basename $file _ratio.mnc)_25_WM_unsmoothed_right.txt
done > ./joblist_25_WM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25_WM/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_25_WM/unsmoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_unsmoothed_left.txt ./25_WM_surface_transformed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_transformed_left.obj  ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_25_WM/unsmoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_unsmoothed_right.txt ./25_WM_surface_transformed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_transformed_right.obj  ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_right.txt
done > ./joblist_25_WM_smoothed

# Resample into RSL space
for file in ./results_25_WM/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_WM_surface/$(basename $file _25_WM_unsmoothed_left.txt)_WM_25_surface_left.obj ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_left.txt ./surf_maps/$(basename $file _25_WM_unsmoothed_left.txt)_left_surfmap.sm ./results_25_WM/resampled/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_WM_surface/$(basename $file _25_WM_unsmoothed_left.txt)_WM_25_surface_right.obj ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_right.txt ./surf_maps/$(basename $file _25_WM_unsmoothed_left.txt)_right_surfmap.sm ./results_25_WM/resampled/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_rsl_right.txt
done > ./joblist_25_WM_resampled

######## t1t2 ratio at 50% of CT in GM
#Apply transforms to mid surfaces
for file in ./transform_combined/*;
do
echo transform_objects ./mid_surface/$(basename $file _combined.xfm)_mid_surface_left_81920.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./mid-surface_transformed/$(basename $file _combined.xfm)_50_GM_transformed_left.obj 
echo transform_objects ./mid_surface/$(basename $file _combined.xfm)_mid_surface_right_81920.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./mid-surface_transformed/$(basename $file _combined.xfm)_50_GM_transformed_right.obj 
done > ./joblist_transform_50_GM

# Evaluate scan values on the mid surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./mid-surface_transformed/$(basename $file _ratio.mnc)_50_GM_transformed_left.obj ./results_50/unsmoothed/$(basename $file _ratio.mnc)_50_GM_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./mid-surface_transformed/$(basename $file _ratio.mnc)_50_GM_transformed_right.obj ./results_50/unsmoothed/$(basename $file _ratio.mnc)_50_GM_unsmoothed_right.txt
done > ./joblist_50_GM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_50/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_50/unsmoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_unsmoothed_left.txt ./mid-surface_transformed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_transformed_left.obj  ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_50/unsmoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_unsmoothed_right.txt ./mid-surface_transformed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_transformed_right.obj  ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_right.txt
done > ./joblist_50_GM_smoothed

# Resample into RSL space
for file in ./results_50/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./mid_surface/$(basename $file _50_GM_unsmoothed_left.txt)_mid_surface_left_81920.obj ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_left.txt ./surf_maps/$(basename $file _50_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_50/resampled/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./mid_surface/$(basename $file _50_GM_unsmoothed_left.txt)_mid_surface_right_81920.obj ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_right.txt ./surf_maps/$(basename $file _50_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_50/resampled/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_rsl_right.txt
done > ./joblist_50_GM_resampled


####### Unsmoothed and resampled at 25% in GM
# Resample into RSL space

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_left.obj ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_left.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_25/resampled_only/$(basename $file _left.txt)_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_25_surface_right.obj ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_right.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_25/resampled_only/$(basename $file _left.txt)_rsl_right.txt
done > ./joblist_25_GM_resampled
```
### unsmoothed mean curvature are missing for some ADB IDs, have to rerun CIVET...
Copy-pastes
```
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/aurelie/CIVET/Input_T1/ADB/* .
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/aurelie/CIVET/Input_mask/ADB/* .
```
Process
```

```
Errors : some mc_0mm were missing in new CIVET outputs, used outputs in Aurélie's Niagara CIVET_ADB folder to fill gaps
```
ADB0007
ADB0294
```
## 2021-06-28
### Bpipe for LAM high-risk controls
Copy-pastes
```
scp /data/lepage/LAM/data/raw/minc/7*/*/*_mprage_*.mnc /data/chamal/projects/paroli/bpipe/LAM/inputs
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/bpipe/LAM/inputs ./inputs/
```
Run
```
git clone https://github.com/CobraLab/minc-bpipe-library.git
rm minc-bpipe-library/bpipe.config
mkdir bpipe-outputs && cd bpipe-outputs
module load cobralab
../minc-bpipe-library/bpipe-batch.sh ../minc-bpipe-library/pipeline.bpipe ../inputs/*.mnc > joblist #to generate a joblist
qbatch -N bpipe --chunksize 1 --walltime=8:00:00 joblist #to submit jobs to Niagara queing system
```
Errors : 7006_1_mprage_wip900_6.convert.n4correct.mnc failed, but not a problem because this ID is not used in my analyses
### CIVET for LAM high-risk controls with bpipe outputs
Copy-pastes (only take those with ND)
```
scp /home/m/mchakrav/parent41/scratch/bpipe/bpipe-outputs/run*/*wip900_ND*cutneckapplyautocrop.mnc /home/m/mchakrav/parent41/scratch/CIVET_LAM/input
scp /home/m/mchakrav/parent41/scratch/bpipe/bpipe-outputs/run*/*wip900_ND*cutneckapplyautocrop.beastmask.mnc /home/m/mchakrav/parent41/scratch/CIVET_LAM/input
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/bpipe/bpipe-outputs/* paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/bpipe/LAM/outputs
```
Run CIVET
```
module load cobralab/2018a
module load gcc/7.3.0 boost/1.66.0 hdf5/1.8.20 gnuplot
module load CIVET/2.1.0

for file in input/*t1.mnc; do
echo CIVET_Processing_Pipeline -sourcedir input -targetdir output -lsq12 -mean-curvature \
  -mask-hippocampus -resample-surfaces -N3-distance 0 -correct-pve -surface-atlas AAL -interp sinc -template 0.50 -thickness tlaplace 0:20 -area-fwhm 0:40 -volume-fwhm 0:40 -granular -run $(basename $file _t1.mnc)
done > joblist
```
## 2021-06-29
### LAM high-risk controls : Process BSC and GWC
Copy-pastes
```
scp /data/chamal/projects/paroli/CIVET/LAM/output/*/final/*_tal.mnc /data/chamal/projects/paroli/BSC_validation/LAM_new/BSC_and_GWC/scans
scp /data/chamal/projects/paroli/CIVET/LAM/output/*/surfaces/*_white_surface_left_81920.obj /data/chamal/projects/paroli/BSC_validation/LAM_new/BSC_and_GWC/surfaces/WM_0_surfaces/
scp /data/chamal/projects/paroli/CIVET/LAM/output/*/surfaces/*_white_surface_right_81920.obj /data/chamal/projects/paroli/BSC_validation/LAM_new/BSC_and_GWC/surfaces/WM_0_surfaces/
scp /data/chamal/projects/paroli/CIVET/LAM/output/*/surfaces/*_mid_surface_left_81920.obj /data/chamal/projects/paroli/BSC_validation/LAM_new/BSC_and_GWC/surfaces/GM_50_surfaces/
scp /data/chamal/projects/paroli/CIVET/LAM/output/*/surfaces/*_mid_surface_right_81920.obj /data/chamal/projects/paroli/BSC_validation/LAM_new/BSC_and_GWC/surfaces/GM_50_surfaces/
scp /data/chamal/projects/paroli/CIVET/LAM/output/7001_1/transforms/surfreg/*surfmap.sm /data/chamal/projects/paroli/BSC_validation/LAM_new/BSC_and_GWC/surf_map
```
Rename files

Processing (with all sigmoid parameters and residuals)
```
#!/bin/bash

# Load modules
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 R/3.5.1 minc-stuffs/0.1.24^minc-toolkit-1.9.17 rstudio/1.1.463 RMINC/1.5.2.3^minc-toolkit-1.9.17^R-3.5.1 mni.cortical.statistics/0.9.4 qbatch/2.2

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
qbatch ./methods/joblist_sample

# Smooth values
module unload minc-toolkit/1.9.17
module load CIVET/2.1.0
./methods/smooth_sigmoid_all_resid.sh
qbatch ./methods/joblist_smoothed_all

# Resample
./methods/resample_all_resid.sh
qbatch -N HA joblist_resample_all

# Resample unsmoothed values
for file in ./sigmoid_fit/unsmoothed/*.txt
do
    head -n 40962 $file > ./sigmoid_fit/resampled_only/$(basename $file .txt)_40962.txt
done
./methods/resample_only_all_resid.sh
qbatch joblist_resample_all_only
cd ./sigmoid_fit/resampled_only
rm *40962*
```
### LAM high-risk controls : Process T1w/T2w ratio
Copy-pastes
```
scp /data/chamal/projects/paroli/BSC_validation/LAM_new/BSC_and_GWC/surfaces/GM_25_surfaces/* /data/chamal/projects/paroli/BSC_validation/LAM_new/t1t2_ratio/25_surface
scp /data/chamal/projects/paroli/BSC_validation/LAM_new/BSC_and_GWC/surfaces/WM_25_surfaces/* /data/chamal/projects/paroli/BSC_validation/LAM_new/t1t2_ratio/25_WM_surface
scp /data/chamal/projects/paroli/CIVET/LAM/output/*/transforms/linear/*_t1_tal.xfm /data/chamal/projects/paroli/BSC_validation/LAM_new/t1t2_ratio/civet_transforms
scp /data/chamal/projects/paroli/CIVET/LAM/output/*/surfaces/*_mid_surface_left_81920.obj /data/chamal/projects/paroli/BSC_validation/LAM_new/t1t2_ratio/mid_surface
scp /data/chamal/projects/paroli/CIVET/LAM/output/*/surfaces/*_mid_surface_right_81920.obj /data/chamal/projects/paroli/BSC_validation/LAM_new/t1t2_ratio/mid_surface
scp /data/chamal/projects/paroli/CIVET/LAM/output/*/transforms/surfreg/* /data/chamal/projects/paroli/BSC_validation/LAM_new/t1t2_ratio/surf_maps
scp /data/chamal/projects/paroli/CIVET/LAM/output/*/native/*_t1.mnc /data/chamal/projects/paroli/BSC_validation/LAM_new/t1t2_ratio/t1w_civet_input
scp /data/chamal/projects/paroli/raw_data/LAM/t1/* /data/chamal/projects/paroli/BSC_validation/LAM_new/t1t2_ratio/T1w_raw
scp /data/chamal/projects/paroli/raw_data/LAM/t2/* /data/chamal/projects/paroli/BSC_validation/LAM_new/t1t2_ratio/T2w_raw
```
Processing
```

```
### LAM high-risk controls : Process R1
Copy-pastes
```
scp /data/chamal/projects/paroli/raw_data/LAM/mp2rage/* /data/chamal/projects/paroli/BSC_validation/LAM_new/R1/qT1_raw
```
## 2021-06-30
### Previous LAM processing didn't work, still cohort effect...
### Process all the cohorts together, from raw to markers
### Bpipe
Copy-pastes
```
scp /data/lepage/LAM/data/raw/minc/7*/*/*mprage_wip900_ND*.mnc /data/chamal/projects/paroli/bpipe/ADB_HA_LAM/inputs
scp /data/chamal/projects/ad-biomarkers/subject_scans/*/*/minc/*MPRAGEADNI_iPAT2*.mnc /data/chamal/projects/paroli/bpipe/ADB_HA_LAM/inputs
scp /data/chamal/projects/healthy-aging/subjects/HA*/mri/minc/*/*t1* /data/chamal/projects/paroli/bpipe/ADB_HA_LAM/inputs

rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/bpipe/ADB_HA_LAM/inputs/* /gpfs/fs0/scratch/m/mchakrav/parent41/bpipe/ADB_HA_LAM/inputs
```
Processing
```
git clone https://github.com/CobraLab/minc-bpipe-library.git
rm minc-bpipe-library/bpipe.config
mkdir bpipe-outputs && cd bpipe-outputs
module load cobralab
../minc-bpipe-library/bpipe-batch.sh ../minc-bpipe-library/pipeline.bpipe ../inputs/*.mnc > joblist #to generate a joblist
qbatch -N bpipe_all --chunksize 1 --walltime=8:00:00 joblist #to submit jobs to Niagara queing system
```
### CIVET
Copy-pastes
```
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/bpipe/ADB_HA_LAM/bpipe-outputs/run*/*cutneckapplyautocrop.mnc paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/CIVET/ADB_HA_LAM/input
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/bpipe/ADB_HA_LAM/bpipe-outputs/run*/*cutneckapplyautocrop.beastmask.mnc paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/CIVET/ADB_HA_LAM/input

rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/CIVET/ADB_HA_LAM/input/* /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/input
```
Process
```
module load cobralab/2018a
module load gcc/7.3.0 boost/1.66.0 hdf5/1.8.20 gnuplot
module load CIVET/2.1.0

for file in input/*t1.mnc; do
echo CIVET_Processing_Pipeline -sourcedir input -targetdir output -lsq12 -mean-curvature \
  -mask-hippocampus -resample-surfaces -N3-distance 0 -correct-pve -surface-atlas AAL -interp sinc -template 0.50 -thickness tlaplace 20:0 -area-fwhm 40:0 -volume-fwhm 40 -granular -run $(basename $file _t1.mnc)
done > joblist

qbatch -N CIVET -w 12:00:00 joblist
```
## 2021-07-01
### Process BSC and GWC with previous CIVET outputs
Copy-pastes
```
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/final/*tal.mnc paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/BSC_and_GWC/scans
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/surfaces/*_white_surface_left_81920.obj paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/BSC_and_GWC/surfaces/WM_0_surfaces
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/surfaces/*_white_surface_right_81920.obj paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/BSC_and_GWC/surfaces/WM_0_surfaces
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/surfaces/*_mid_surface_left_81920.obj paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/BSC_and_GWC/surfaces/GM_50_surfaces
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/surfaces/*_mid_surface_right_81920.obj paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/BSC_and_GWC/surfaces/GM_50_surfaces
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/transforms/surfreg/* paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/BSC_and_GWC/surf_map/
```
Process
```
#!/bin/bash
# Load modules
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 R/3.5.1 minc-stuffs/0.1.24^minc-toolkit-1.9.17 rstudio/1.1.463 RMINC/1.5.2.3^minc-toolkit-1.9.17^R-3.5.1 mni.cortical.statistics/0.9.4 qbatch/2.2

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
qbatch ./methods/joblist_sample

# Fit unsmoothed sigmoid curve
./methods/run_sigmoid_unsmoothed_all_resid.sh
cd ./methods
qbatch -N LAM joblist_unsmoothed_all
cd ..

# Smooth values
module unload minc-toolkit/1.9.17
module load CIVET/2.1.0
./methods/smooth_sigmoid_all_resid.sh
qbatch ./methods/joblist_smoothed_all

# Resample smoothed values
./methods/resample_all_resid.sh
qbatch joblist_resample_all

# Resample unsmoothed values
for file in ./sigmoid_fit/unsmoothed/*.txt
do
    head -n 40962 $file > ./sigmoid_fit/resampled_only/$(basename $file .txt)_40962.txt
done

./methods/resample_only_all_resid.sh
qbatch joblist_resample_all_only

cd ./sigmoid_fit/resampled_only
rm *40962*
```
### Process t1w/t2w ratio with previous CIVET outputs
Copy-pastes
```
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/transforms/linear/*t1_tal.xfm paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/civet_transforms
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/native/*_t1.mnc paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/t1w_civet_input

scp /data/chamal/projects/paroli/bpipe/ADB_HA_LAM/inputs/* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/T1w_raw
scp /data/chamal/projects/paroli/raw_data/LAM/t2/* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/T2w_raw
scp /data/chamal/projects/ad-biomarkers/subject_scans/*/*/minc/*T2w_space*.mnc /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/T2w_raw
scp /data/chamal/projects/healthy-aging/subjects/*/mri/minc/*/*t2_1.mnc /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/T2w_raw

scp /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/BSC_and_GWC/surfaces/GM_50_surfaces/* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/mid_surface
scp /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/BSC_and_GWC/surfaces/GM_25_surfaces/* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/25_surface
scp /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/BSC_and_GWC/surfaces/WM_25_surfaces/* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/25_WM_surface
scp /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/BSC_and_GWC/surf_map/* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/surf_maps
```
Process
```
#!/bin/bash
# Create T1w/T2w images

# Upsample T1w to 0.64mm isotropic

module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch

for file in ./T1w_raw/*;
do
echo autocrop -isostep 0.64 $file ./T1w_raw_upsampled/$(basename $file _t1_raw.mnc)_t1w_raw_upsampled.mnc
done > joblist_upsample

#Register T2w to T1w using rigid body transformation : transformation

for file in ./T2w_raw/*;
do
echo bestlinreg_g -nmi -lsq6 ./T2w_raw/$(basename $file _t2w_raw.mnc)_t2w_raw.mnc ./T1w_raw_upsampled/$(basename $file _t2w_raw.mnc)_t1w_raw_upsampled.mnc ./transforms/$(basename $file _t2w_raw.mnc)_transform.xfm
done > ./joblist_transform

#Register T2w to T1 using rigid body transformation : resample

for file in ./T2w_raw/*;
do
echo mincresample -like ./T1w_raw_upsampled/$(basename $file _t2w_raw.mnc)_t1w_raw_upsampled.mnc -sinc -short -unsigned -transform ./transforms/$(basename $file _t2w_raw.mnc)_transform.xfm $file ./resample/$(basename $file _t2w_raw.mnc)_T2_lsq6.mnc
done > ./joblist_resample

#Create T1w/T2w images
for file in ./T2w_raw/*;
do
echo minccalc -expression "(A[0]>0.05*$(mincstats -quiet -max ./T1w_raw_upsampled/$(basename $file _t2w_raw.mnc)_t1w_raw_upsampled.mnc) && A[1]>0.05*$(mincstats -quiet -max ./resample/$(basename $file _t2w_raw.mnc)_T2_lsq6.mnc))?A[0]/A[1]:0" ./T1w_raw_upsampled/$(basename $file _t2w_raw.mnc)_t1w_raw_upsampled.mnc ./resample/$(basename $file _t2w_raw.mnc)_T2_lsq6.mnc ./T1w-T2w_volume/$(basename $file _t2w_raw.mnc)_ratio.mnc
done > ./joblist_t1t2_volume

#Align your T1 scan with ratio scan
for file in ./t1w_civet_input/*;
do
echo bestlinreg_g -nmi -lsq6 -close ./t1w_civet_input/$(basename $file _t1.mnc)_t1.mnc ./T1w-T2w_volume/$(basename $file _t1.mnc)_ratio.mnc ./transform_sampling/$(basename $file _t1.mnc)_transform_t1_to_ratio.xfm  
done > ./joblist_transform_sampling

#Get the inverse of the linear transform from CIVET
for file in ./civet_transforms/*;
do
echo xfminvert ./civet_transforms/$(basename $file _t1_tal.xfm)_t1_tal.xfm ./transform_inverse/$(basename $file _t1_tal.xfm)_t1_tal_invert.xfm
done > ./joblist_transform_inverse

#Combine transforms
for file in ./transform_inverse/*;
do
echo xfmconcat ./transform_inverse/$(basename $file _t1_tal_invert.xfm)_t1_tal_invert.xfm ./transform_sampling/$(basename $file _t1_tal_invert.xfm)_transform_t1_to_ratio.xfm ./transform_combined/$(basename $file _t1_tal_invert.xfm)_combined.xfm
done > ./joblist_transform_combine

#Apply transforms to 25 GM surfaces
for file in ./transform_combined/*;
do
echo transform_objects ./25_surface/$(basename $file _combined.xfm)_GM_25_surface_left.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_surface_transformed/$(basename $file _combined.xfm)_25_GM_transformed_left.obj 
echo transform_objects ./25_surface/$(basename $file _combined.xfm)_GM_25_surface_right.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_surface_transformed/$(basename $file _combined.xfm)_25_GM_transformed_right.obj 
done > ./joblist_transform_25_GM

# Evaluate scan values on the 25 surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_25_GM_transformed_left.obj ./results_25/unsmoothed/$(basename $file _ratio.mnc)_25_GM_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_surface_transformed/$(basename $file _ratio.mnc)_25_GM_transformed_right.obj ./results_25/unsmoothed/$(basename $file _ratio.mnc)_25_GM_unsmoothed_right.txt
done > ./joblist_25_GM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_left.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_left.obj  ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_right.txt ./25_surface_transformed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_transformed_right.obj  ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt
done > ./joblist_25_GM_smoothed

# Resample into RSL space
for file in ./results_25/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_GM_25_surface_left.obj ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_left.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_25/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_GM_25_surface_right.obj ./results_25/smoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_smoothed_right.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_25/resampled/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_rsl_right.txt
done > ./joblist_25_GM_resampled

######## For 25% WM

module unload CIVET/2.1.0 
module load minc-toolkit/1.9.17

#Apply transforms to 25 WM surfaces
for file in ./transform_combined/*;
do
echo transform_objects ./25_WM_surface/$(basename $file _combined.xfm)_WM_25_surface_left.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_WM_surface_transformed/$(basename $file _combined.xfm)_25_WM_transformed_left.obj 
echo transform_objects ./25_WM_surface/$(basename $file _combined.xfm)_WM_25_surface_right.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./25_WM_surface_transformed/$(basename $file _combined.xfm)_25_WM_transformed_right.obj 
done > ./joblist_transform_25_WM

# Evaluate scan values on the 25 WM surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_WM_surface_transformed/$(basename $file _ratio.mnc)_25_WM_transformed_left.obj ./results_25_WM/unsmoothed/$(basename $file _ratio.mnc)_25_WM_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./25_WM_surface_transformed/$(basename $file _ratio.mnc)_25_WM_transformed_right.obj ./results_25_WM/unsmoothed/$(basename $file _ratio.mnc)_25_WM_unsmoothed_right.txt
done > ./joblist_25_WM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25_WM/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_25_WM/unsmoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_unsmoothed_left.txt ./25_WM_surface_transformed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_transformed_left.obj  ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_25_WM/unsmoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_unsmoothed_right.txt ./25_WM_surface_transformed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_transformed_right.obj  ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_right.txt
done > ./joblist_25_WM_smoothed

# Resample into RSL space
for file in ./results_25_WM/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_WM_surface/$(basename $file _25_WM_unsmoothed_left.txt)_WM_25_surface_left.obj ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_left.txt ./surf_maps/$(basename $file _25_WM_unsmoothed_left.txt)_left_surfmap.sm ./results_25_WM/resampled/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_WM_surface/$(basename $file _25_WM_unsmoothed_left.txt)_WM_25_surface_right.obj ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_right.txt ./surf_maps/$(basename $file _25_WM_unsmoothed_left.txt)_right_surfmap.sm ./results_25_WM/resampled/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_rsl_right.txt
done > ./joblist_25_WM_resampled

######## t1t2 ratio at 50% of CT in GM
#Apply transforms to mid surfaces
for file in ./transform_combined/*;
do
echo transform_objects ./mid_surface/$(basename $file _combined.xfm)_GM_50_surface_left.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./mid-surface_transformed/$(basename $file _combined.xfm)_50_GM_transformed_left.obj 
echo transform_objects ./mid_surface/$(basename $file _combined.xfm)_GM_50_surface_right.obj ./transform_combined/$(basename $file _combined.xfm)_combined.xfm ./mid-surface_transformed/$(basename $file _combined.xfm)_50_GM_transformed_right.obj 
done > ./joblist_transform_50_GM

# Evaluate scan values on the mid surface - unsmoothed
for file in ./T1w-T2w_volume/*;
do
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./mid-surface_transformed/$(basename $file _ratio.mnc)_50_GM_transformed_left.obj ./results_50/unsmoothed/$(basename $file _ratio.mnc)_50_GM_unsmoothed_left.txt 
echo volume_object_evaluate ./T1w-T2w_volume/$(basename $file _ratio.mnc)_ratio.mnc ./mid-surface_transformed/$(basename $file _ratio.mnc)_50_GM_transformed_right.obj ./results_50/unsmoothed/$(basename $file _ratio.mnc)_50_GM_unsmoothed_right.txt
done > ./joblist_50_GM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_50/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_50/unsmoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_unsmoothed_left.txt ./mid-surface_transformed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_transformed_left.obj  ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_50/unsmoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_unsmoothed_right.txt ./mid-surface_transformed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_transformed_right.obj  ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_right.txt
done > ./joblist_50_GM_smoothed

# Resample into RSL space
for file in ./results_50/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./mid_surface/$(basename $file _50_GM_unsmoothed_left.txt)_GM_50_surface_left.obj ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_left.txt ./surf_maps/$(basename $file _50_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_50/resampled/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./mid_surface/$(basename $file _50_GM_unsmoothed_left.txt)_GM_50_surface_right.obj ./results_50/smoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_smoothed_right.txt ./surf_maps/$(basename $file _50_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_50/resampled/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_rsl_right.txt
done > ./joblist_50_GM_resampled


####### Unsmoothed and resampled at 25% in GM
# Resample into RSL space

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_GM_25_surface_left.obj ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_left.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_25/resampled_only/$(basename $file _left.txt)_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_surface/$(basename $file _25_GM_unsmoothed_left.txt)_GM_25_surface_right.obj ./results_25/unsmoothed/$(basename $file _25_GM_unsmoothed_left.txt)_25_GM_unsmoothed_right.txt ./surf_maps/$(basename $file _25_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_25/resampled_only/$(basename $file _left.txt)_rsl_right.txt
done > ./joblist_25_GM_resampled
```
### Cortical thickness and mean curvature
Copy-pastes
```
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/thickness/*_native_mc_rsl_0mm_white_left.txt paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/curvature/0mm
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/thickness/*_native_mc_rsl_0mm_white_right.txt paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/curvature/0mm
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/thickness/*_native_mc_rsl_20mm_white_left.txt paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/curvature/20mm
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/thickness/*_native_mc_rsl_20mm_white_right.txt paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/curvature/20mm

rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/thickness/*_native_rms_rsl_tlaplace_0mm_left.txt paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/curvature/0mm
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/thickness/*_native_rms_rsl_tlaplace_0mm_right.txt paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/curvature/0mm
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/thickness/*_native_rms_rsl_tlaplace_20mm_left.txt paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/curvature/0mm
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/CIVET_ADB_HA_LAM/output/*/thickness/*_native_rms_rsl_tlaplace_20mm_right.txt paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/curvature/0mm
```
## 2021-07-02
### Try t1t2_ratio with non ND raw files for LAM high-risk cohort
Copy-pastes
```
scp /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/25_surface/7* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio_ND/25_surface
scp /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/25_WM_surface/7* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio_ND/25_WM_surface
scp /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/mid_surface/7* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio_ND/mid_surface
scp /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/civet_transforms/7* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio_ND/civet_transforms/
scp /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/surf_maps/7* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio_ND/surf_maps/
scp /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio/t1w_civet_input/7* /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio_ND/t1w_civet_input/

scp /data/lepage/LAM/data/raw/minc/7*/*/*_mprage_wip900*.mnc /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio_ND/T1w_raw
scp /data/lepage/LAM/data/raw/minc/7*/*/*_T2w_space*.mnc /data/chamal/projects/paroli/BSC_validation/ADB_HA_LAM/t1t2_ratio_ND/T2w_raw
```
## 2021-07-12
### Process BSC divided by CT
Copy-pastes
```
scp /data/chamal/projects/aurelie/CIVET/Output-ADB/*/thickness/*_native_rms_rsl_tlaplace_0mm_left.txt /data/chamal/projects/paroli/BSC_validation/ADB_all/cortical_thickness/0mm
scp /data/chamal/projects/aurelie/CIVET/Output-ADB/*/thickness/*_native_rms_rsl_tlaplace_0mm_right.txt /data/chamal/projects/paroli/BSC_validation/ADB_all/cortical_thickness/0mm
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/thickness/*_native_rms_rsl_tlaplace_0mm_left.txt /data/chamal/projects/paroli/BSC_validation/HA/cortical_thickness/0mm
scp /data/chamal/projects/aurelie/CIVET/Output-HA/*/thickness/*_native_rms_rsl_tlaplace_0mm_right.txt /data/chamal/projects/paroli/BSC_validation/HA/cortical_thickness/0mm
```
Processing
```

```
## 2021-08-12
### Calculate CT on BigBrain
Inputs
```
gray_left_rsl_327680.obj
gray_right_rsl_327680.obj
white_left_rsl_327680.obj
white_right_rsl_327680.obj
bigbrain_to_icbm2009b_lin.xfm
```
Processing
```
cortical_thickness -tlaplace -fwhm 20 -transform ./inputs/bigbrain_to_icbm2009b_lin.xfm ./inputs/white_left_rsl_327680.obj ./inputs/gray_left_rsl_327680.obj ./outputs/BigBrain_native_rms_rsl_tlaplace_20mm_left.txt
cortical_thickness -tlaplace -fwhm 20 -transform ./inputs/bigbrain_to_icbm2009b_lin.xfm ./inputs/white_right_rsl_327680.obj ./inputs/gray_right_rsl_327680.obj ./outputs/BigBrain_native_rms_rsl_tlaplace_20mm_right.txt
```
## 2021-08-23
### Sample R1 at 25% in WM
Processing
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch

########### FOR 25% of CT in WM
#Apply transforms to 25_surface
for file in ./transform_combined/*;
do
echo transform_objects ../t1t2_ratio/25_WM_surface/$(basename $file _combined.xfm)_WM_25_surface_left.obj $file ./25_WM_surface_transformed/$(basename $file _combined.xfm)_transformed_left.obj 
echo transform_objects ../t1t2_ratio/25_WM_surface/$(basename $file _combined.xfm)_WM_25_surface_right.obj $file ./25_WM_surface_transformed/$(basename $file _combined.xfm)_transformed_right.obj 
done > ./joblist_transform_25_WM_surface

# Evaluate scan values on the 25_WM_surface - unsmoothed
module unload CIVET/2.1.0
module load minc-toolkit/1.9.17

for file in ./qT1_raw/*;
do
echo volume_object_evaluate $file ./25_WM_surface_transformed/$(basename $file _qt1_raw.mnc)_transformed_left.obj ./results_25_WM/unsmoothed/$(basename $file _qt1_raw.mnc)_25_WM_unsmoothed_left.txt 
echo volume_object_evaluate $file ./25_WM_surface_transformed/$(basename $file _qt1_raw.mnc)_transformed_right.obj ./results_25_WM/unsmoothed/$(basename $file _qt1_raw.mnc)_25_WM_unsmoothed_right.txt
done > ./joblist_25_WM_unsmoothed

# Smooth values

module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25_WM/unsmoothed/*left*;
do
echo depth_potential -smooth 20 ./results_25_WM/unsmoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_unsmoothed_left.txt ./25_WM_surface_transformed/$(basename $file _25_WM_unsmoothed_left.txt)_transformed_left.obj  ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_left.txt
echo depth_potential -smooth 20 ./results_25_WM/unsmoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_unsmoothed_right.txt ./25_WM_surface_transformed/$(basename $file _25_WM_unsmoothed_left.txt)_transformed_right.obj  ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_right.txt
done > ./joblist_25_WM_smoothed

# Resample into RSL space
for file in ./results_25_WM/unsmoothed/*left*; 
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ../t1t2_ratio/25_WM_surface/$(basename $file _25_WM_unsmoothed_left.txt)_WM_25_surface_left.obj ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_left.txt ../t1t2_ratio/surf_maps/$(basename $file _25_WM_unsmoothed_left.txt)_left_surfmap.sm ./results_25_WM/resampled/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ../t1t2_ratio/25_WM_surface/$(basename $file _25_WM_unsmoothed_left.txt)_WM_25_surface_right.obj ./results_25_WM/smoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_smoothed_right.txt ../t1t2_ratio/surf_maps/$(basename $file _25_WM_unsmoothed_left.txt)_right_surfmap.sm ./results_25_WM/resampled/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_rsl_right.txt
done > ./joblist_25_WM_resampled

# Compute inverse of resampled values
for file in ./results_25_WM/resampled/*left*;
do
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results_25_WM/resampled/$(basename $file _25_WM_rsl_left.txt)_25_WM_rsl_left.txt ./results_25_WM/rsl_inverse/$(basename $file _25_WM_rsl_left.txt)_25_WM_rsl_inv_left.txt
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results_25_WM/resampled/$(basename $file _25_WM_rsl_left.txt)_25_WM_rsl_right.txt ./results_25_WM/rsl_inverse/$(basename $file _25_WM_rsl_left.txt)_25_WM_rsl_inv_right.txt
done > ./joblist_25_WM_rsl_inverse

# x1000
for file in ./results_25_WM/resampled/*left*;
do
echo vertstats_math -old_style_file -mult ./bunch_of_1000.txt ./results_25_WM/rsl_inverse/$(basename $file _25_WM_rsl_left.txt)_25_WM_rsl_inv_left.txt ./results_25_WM/rsl_inverse_times1000/$(basename $file _25_WM_rsl_left.txt)_25_WM_rsl_inv_times1000_left.txt
echo vertstats_math -old_style_file -mult ./bunch_of_1000.txt ./results_25_WM/rsl_inverse/$(basename $file _25_WM_rsl_left.txt)_25_WM_rsl_inv_right.txt ./results_25_WM/rsl_inverse_times1000/$(basename $file _25_WM_rsl_left.txt)_25_WM_rsl_inv_times1000_right.txt
done > ./joblist_25_WM_rsl_inverse_times1000
```
## 2021-09-06
### BigBrain intensities at 50% of CT in GM
Smooth BigBrain intensities
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch
module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

depth_potential -smooth 20 ./BigBrain_GM_50_left_div100.txt ../surfaces/GM_50_surfaces/BigBrain_GM_50_surface_left.obj ./BigBrain_GM_50_left_div100_20mm.txt
depth_potential -smooth 20 ./BigBrain_GM_50_right_div100.txt ../surfaces/GM_50_surfaces/BigBrain_GM_50_surface_right.obj ./BigBrain_GM_50_right_div100_20mm.txt

for file in ./*.txt
do
head -n 40962 $file > ./$(basename $file .txt)_40962.txt
done
```
## 2021-12-14
### BigBrain: invert GM and SWM intensities (the ones compared to T1w/T2w ratio)
Process
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch
module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./inputs/BigBrain/*GM*40962*;
do
vertstats_math -old_style_file -div ./bunch_of_ones.txt ./inputs/BigBrain/$(basename $file .txt).txt ./inputs/BigBrain/$(basename $file .txt)_inv.txt
vertstats_math -old_style_file -div ./bunch_of_ones.txt ./inputs/BigBrain/$(basename $file .txt).txt ./inputs/BigBrain/$(basename $file .txt)_inv.txt
done

for file in ./inputs/BigBrain/*WM*40962*;
do
vertstats_math -old_style_file -div ./bunch_of_ones.txt ./inputs/BigBrain/$(basename $file .txt).txt ./inputs/BigBrain/$(basename $file .txt)_inv.txt
vertstats_math -old_style_file -div ./bunch_of_ones.txt ./inputs/BigBrain/$(basename $file .txt).txt ./inputs/BigBrain/$(basename $file .txt)_inv.txt
done
```

## 2021-12-18
### Processing and analyses with 5mm smoothing (like Tardif comments)
Process t1t2_ratio_50_GM and t1t2_ratio_25_WM resampled_only
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-toolkit-extras/1.0 minc-stuffs/0.1.24^minc-toolkit-1.9.17 qbatch
module unload minc-toolkit/1.9.17
module load CIVET/2.1.0

for file in ./results_25_WM/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./25_WM_surface/$(basename $file _25_WM_unsmoothed_left.txt)_WM_25_surface_left.obj ./results_25_WM/unsmoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_unsmoothed_left.txt ./surf_maps/$(basename $file _25_WM_unsmoothed_left.txt)_left_surfmap.sm ./results_25_WM/resampled_only/$(basename $file _left.txt)_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./25_WM_surface/$(basename $file _25_WM_unsmoothed_left.txt)_WM_25_surface_right.obj ./results_25_WM/unsmoothed/$(basename $file _25_WM_unsmoothed_left.txt)_25_WM_unsmoothed_right.txt ./surf_maps/$(basename $file _25_WM_unsmoothed_left.txt)_right_surfmap.sm ./results_25_WM/resampled_only/$(basename $file _left.txt)_rsl_right.txt
done > ./joblist_25_WM_resampled

for file in ./results_50/unsmoothed/*left*;
do
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_left.obj ./mid_surface/$(basename $file _50_GM_unsmoothed_left.txt)_mid_surface_left_81920.obj ./results_50/unsmoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_unsmoothed_left.txt ./surf_maps/$(basename $file _50_GM_unsmoothed_left.txt)_left_surfmap.sm ./results_50/resampled_only/$(basename $file _left.txt)_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/2.1.0/build/CIVET-2.1.0/models/icbm/icbm_avg_mid_sym_mc_right.obj ./mid_surface/$(basename $file _50_GM_unsmoothed_left.txt)_mid_surface_right_81920.obj ./results_50/unsmoothed/$(basename $file _50_GM_unsmoothed_left.txt)_50_GM_unsmoothed_right.txt ./surf_maps/$(basename $file _50_GM_unsmoothed_left.txt)_right_surfmap.sm ./results_50/resampled_only/$(basename $file _left.txt)_rsl_right.txt
done > ./joblist_50_GM_resampled
```
Smooth after residualizing for curvature
```

```
## 2022-01-07
### Process BigBrain markers with 5mm smoothing
Process BSC (new smooth_sigmoid_bigbrain file fith 5mm)
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.16 R/3.4.0 R-extras/3.4.0 rstudio/1.1.463 RMINC/1.5.1.0^minc-toolkit-1.9.16^R-3.4.0 mni.cortical.statistics/0.9.4 qbatch/2.2
module unload minc-toolkit/1.9.16
module load CIVET/2.1.0

./methods/smooth_sigmoid_BigBrain.sh
qbatch ./methods/joblist_smoothed_all

for file in ./sigmoid_fit/smoothed/*
do
head -n 40962 $file > ./sigmoid_fit/smoothed_40962/$(basename $file .txt)_40962.txt
done
```
Process cortical thickness
```
cortical_thickness -tlaplace -fwhm 5 -transform ./inputs/bigbrain_to_icbm2009b_lin.xfm ./inputs/white_left_rsl_327680.obj ./inputs/gray_left_rsl_327680.obj ./outputs/BigBrain_native_rms_rsl_tlaplace_5mm_left.txt
cortical_thickness -tlaplace -fwhm 5 -transform ./inputs/bigbrain_to_icbm2009b_lin.xfm ./inputs/white_right_rsl_327680.obj ./inputs/gray_right_rsl_327680.obj ./outputs/BigBrain_native_rms_rsl_tlaplace_5mm_right.txt
```
BigBrain intensities
```
#GM_25
depth_potential -smooth 5 ./BigBrain_GM_25_left_div100.txt ../surfaces/GM_25_surfaces/BigBrain_GM_25_surface_left.obj ./BigBrain_GM_25_left_div100_5mm.txt
depth_potential -smooth 5 ./BigBrain_GM_25_right_div100.txt ../surfaces/GM_25_surfaces/BigBrain_GM_25_surface_right.obj ./BigBrain_GM_25_right_div100_5mm.txt

#GM_50
depth_potential -smooth 5 ./BigBrain_GM_50_left_div100.txt ../surfaces/GM_50_surfaces/BigBrain_GM_50_surface_left.obj ./BigBrain_GM_50_left_div100_5mm.txt
depth_potential -smooth 5 ./BigBrain_GM_50_right_div100.txt ../surfaces/GM_50_surfaces/BigBrain_GM_50_surface_right.obj ./BigBrain_GM_50_right_div100_5mm.txt

#WM_25
depth_potential -smooth 5 ./BigBrain_WM_25_left_div100.txt ../surfaces/WM_25_surfaces/BigBrain_WM_25_surface_left.obj ./BigBrain_WM_25_left_div100_5mm.txt
depth_potential -smooth 5 ./BigBrain_WM_25_right_div100.txt ../surfaces/WM_25_surfaces/BigBrain_WM_25_surface_right.obj ./BigBrain_WM_25_right_div100_5mm.txt

for file in ./*.txt
do
head -n 40962 $file > ./$(basename $file .txt)_40962.txt
done

# Invert
for file in ./inputs/BigBrain/*GM*40962*;
do
vertstats_math -old_style_file -div ./bunch_of_ones.txt ./inputs/BigBrain/$(basename $file .txt).txt ./inputs/BigBrain/$(basename $file .txt)_inv.txt
vertstats_math -old_style_file -div ./bunch_of_ones.txt ./inputs/BigBrain/$(basename $file .txt).txt ./inputs/BigBrain/$(basename $file .txt)_inv.txt
done

for file in ./inputs/BigBrain/*WM*40962*;
do
vertstats_math -old_style_file -div ./bunch_of_ones.txt ./inputs/BigBrain/$(basename $file .txt).txt ./inputs/BigBrain/$(basename $file .txt)_inv.txt
vertstats_math -old_style_file -div ./bunch_of_ones.txt ./inputs/BigBrain/$(basename $file .txt).txt ./inputs/BigBrain/$(basename $file .txt)_inv.txt
done
```

## 2022-04-14
### Parcellate average MRI markers into DKT 308 regions parcellation
Run script from [gyrification wiki](https://github.com/CoBrALab/documentation/wiki/Computing-local-gyrification-from-CIVET-outputs#computing-regional-averages)
```
rsync -r -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/Analysis_noLAM/descriptive_stats/* /gpfs/fs0/scratch/m/mchakrav/parent41/descriptive_stats/

cd /gpfs/fs0/scratch/m/mchakrav/parent41/descriptive_stats/

module load cobralab

atlas_left=./CIVET_DKT308_left.txt
atlas_right=./CIVET_DKT308_right.txt
atlas_names=./DKT308_regions_names.txt
subject_dir=./results
feature_left=DKT_CT_left # feature name
feature_right=DKT_CT_right

# The DKT and AAL region number-to-name files are formatted differently. The below code cleans up the AAL region names file to match the DKT file if AAL is used
if echo "$atlas_names" | grep -q "AAL"; then
  is_aal=true
  cat $atlas_names | tr -s "[:blank:]" " " | cut -d" " -f 1,2 | tr -d "'" | tail -n +2 > temp_atlas_names.txt
  atlas_names=temp_atlas_names.txt
fi

for file in ./results/*_left_spin_test.csv; do
scp $file ./results/$(basename $file .csv).txt
  paste $atlas_left ./results/$(basename $file .csv).txt | column -o $'\t' -t > ./results/$(basename $file .csv)_DKT308.txt
done
for file in ./results/*_right_spin_test.csv; do
scp $file ./results/$(basename $file .csv).txt
  paste $atlas_right ./results/$(basename $file .csv).txt | column -o $'\t' -t > ./results/$(basename $file .csv)_DKT308.txt
done

## Run get_regional_gyrif.py
markers=('CT' 'GWC' 'BSC' 't1t2_ratio_25' 't1t2_ratio_50' 't1t2_ratio_25_WM')

for i in ${!markers[@]}; do

echo ${markers[i]}
  # left hemi
  lh_gyrif=./results/mean_all_${markers[i]}_left_spin_test_DKT308.txt
  lh_filename=mean_all_${markers[i]}_left_spin_test_DKT308
  # echo $lh_filename
  python3 get_regional_gyrif.py $lh_gyrif $lh_filename DKT308_regions_names_left.txt

  # right hemi
  rh_gyrif=./results/mean_all_${markers[i]}_right_spin_test_DKT308.txt
  rh_filename=mean_all_${markers[i]}_right_spin_test_DKT308
  # echo $rh_filename
  python3 get_regional_gyrif.py $rh_gyrif $rh_filename DKT308_regions_names_right.txt
done

rsync -r -avz -e 'ssh -p 8764' ./* paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/Analysis_noLAM/descriptive_stats
```
Spin test
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-stuffs/0.1.24^minc-toolkit-1.9.17

gen_surface_sphere.py
```