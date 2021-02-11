## 13-01-2020
### Copy-paste required files into paroli CIC folder
Copy-paste
```
scp -r /data/chamal/projects/emilyO/Tissue_contrast/collab/denoised/t1_intensities/percentages_method /data/chamal/projects/paroli/BSC_validation/collab_NIMG/denoised
scp -r /data/chamal/projects/emilyO/Tissue_contrast/collab/denoised/ratios/25_percent /data/chamal/projects/paroli/BSC_validation/collab_NIMG/denoised
scp -r /data/chamal/projects/emilyO/Tissue_contrast/collab/raw/t1_intensities/percentages_method /data/chamal/projects/paroli/BSC_validation/collab_NIMG/raw
scp -r /data/chamal/projects/emilyO/Tissue_contrast/collab/raw/ratios/25_percent /data/chamal/projects/paroli/BSC_validation/collab_NIMG/raw
```

## 16-01-2020
### Vertex-wise white matter partial volumes estimates on WM_25 surface
Whole butch of copy-pastes
```
scp ./Civet211_denoised/*/classify/*_pve_disc.mnc ./classify_pve_disc
scp ./Civet211_denoised/*/classify/*_pve_exactwm.mnc ./classify_pve_exactwm
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/emilyO/Tissue_contrast/collab/denoised/new_surfaces/25_WM_surfaces/* ./WM_25_surface
rsync -avz -e 'ssh -p 8764' ./processing/*  paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/BSC_validation/collab_NIMG/denoised/processing
scp ./Civet211_denoised/*/transforms/linear/*tal.xfm ./processing/transforms
```
## 21-01-2021
### For real this time
Copy-pastes
```
scp /data/chamal/projects/emilyO/Tissue_contrast/collab/denoised/new_surfaces/25_GM_surfaces/* /data/chamal/projects/paroli/collab_NIMG/denoised/25_GM_surfaces_transformed
scp /data/chamal/projects/emilyO/Tissue_contrast/collab/denoised/new_surfaces/25_WM_surfaces/* /data/chamal/projects/paroli/collab_NIMG/denoised/25_WM_surfaces_transformed
scp /data/chamal/projects/paroli/collab_NIMG/Civet211_denoised/*/transforms/linear/*_t1_tal.xfm /data/chamal/projects/paroli/collab_NIMG/denoised/transforms
scp /data/chamal/projects/paroli/collab_NIMG/Civet211_denoised/*/classify/*_exactgm.mnc /data/chamal/projects/paroli/collab_NIMG/denoised/GM_partial_volumes
scp /data/chamal/projects/paroli/collab_NIMG/Civet211_denoised/*/classify/*_exactwm.mnc /data/chamal/projects/paroli/collab_NIMG/denoised/WM_partial_volumes
scp /data/chamal/projects/paroli/collab_NIMG/Civet211_denoised/*/transforms/surfreg/*_surfmap.sm /data/chamal/projects/paroli/collab_NIMG/denoised/surf_maps
```
Test
```
transform_objects ./25_GM_surfaces_transformed/1001_V1_anlm0.5r_25_surface_transformed_left.obj ./transforms/1001_V1_anlm0.5r_t1_tal.xfm ./25_GM_surface_stereo/1001_V1_anlm0.5r_25_surface_stereo_left.obj 
transform_objects ./25_GM_surfaces_transformed/1001_V1_anlm0.5r_25_surface_transformed_right.obj ./transforms/1001_V1_anlm0.5r_t1_tal.xfm ./25_GM_surface_stereo/1001_V1_anlm0.5r_25_surface_stereo_right.obj 
transform_objects ./25_WM_surfaces_transformed/1001_V1_anlm0.5r_25_surface_transformed_left_WM.obj ./transforms/1001_V1_anlm0.5r_t1_tal.xfm ./25_WM_surface_stereo/1001_V1_anlm0.5r_25_surface_stereo_left_WM.obj
transform_objects ./25_WM_surfaces_transformed/1001_V1_anlm0.5r_25_surface_transformed_right_WM.obj ./transforms/1001_V1_anlm0.5r_t1_tal.xfm ./25_WM_surface_stereo/1001_V1_anlm0.5r_25_surface_stereo_right_WM.obj
```
* Seems to work well!

Transform back surfaces used to compute GWC to MNI space
```
module load minc-toolkit/1.9.17

for file in ./transforms/*;
do
echo transform_objects ./25_GM_surfaces_transformed/$(basename $file _t1_tal.xfm)_25_surface_transformed_left.obj ./transforms/$(basename $file _t1_tal.xfm)_t1_tal.xfm ./25_GM_surface_stereo/$(basename $file _t1_tal.xfm)_GM_stereo_left.obj 
echo transform_objects ./25_GM_surfaces_transformed/$(basename $file _t1_tal.xfm)_25_surface_transformed_right.obj ./transforms/$(basename $file _t1_tal.xfm)_t1_tal.xfm ./25_GM_surface_stereo/$(basename $file _t1_tal.xfm)_GM_stereo_right.obj 
echo transform_objects ./25_WM_surfaces_transformed/$(basename $file _t1_tal.xfm)_25_surface_transformed_left_WM.obj ./transforms/$(basename $file _t1_tal.xfm)_t1_tal.xfm ./25_WM_surface_stereo/$(basename $file _t1_tal.xfm)_WM_stereo_left.obj 
echo transform_objects ./25_WM_surfaces_transformed/$(basename $file _t1_tal.xfm)_25_surface_transformed_right_WM.obj ./transforms/$(basename $file _t1_tal.xfm)_t1_tal.xfm ./25_WM_surface_stereo/$(basename $file _t1_tal.xfm)_WM_stereo_right.obj 
done > ./joblist_transform
```
Sample partial wm volumes on 25_WM_surfaces and partial gm volumes on 25_GM_surfaces
```
for file in ./GM_partial_volumes/*;
do
echo volume_object_evaluate ./GM_partial_volumes/$(basename $file _pve_exactgm.mnc)_pve_exactgm.mnc ./25_GM_surface_stereo/$(basename $file _pve_exactgm.mnc)_GM_stereo_left.obj  ./results/partialgm_25_GM_surface/$(basename $file _pve_exactgm.mnc)_partialgm_25_GM_surface_left.txt 
echo volume_object_evaluate ./GM_partial_volumes/$(basename $file _pve_exactgm.mnc)_pve_exactgm.mnc ./25_GM_surface_stereo/$(basename $file _pve_exactgm.mnc)_GM_stereo_right.obj  ./results/partialgm_25_GM_surface/$(basename $file _pve_exactgm.mnc)_partialgm_25_GM_surface_right.txt
echo volume_object_evaluate ./WM_partial_volumes/$(basename $file _pve_exactgm.mnc)_pve_exactwm.mnc ./25_WM_surface_stereo/$(basename $file _pve_exactgm.mnc)_WM_stereo_left.obj  ./results/partialwm_25_WM_surface/$(basename $file _pve_exactgm.mnc)_partialwm_25_WM_surface_left.txt 
echo volume_object_evaluate ./WM_partial_volumes/$(basename $file _pve_exactgm.mnc)_pve_exactwm.mnc ./25_WM_surface_stereo/$(basename $file _pve_exactgm.mnc)_WM_stereo_right.obj  ./results/partialwm_25_WM_surface/$(basename $file _pve_exactgm.mnc)_partialwm_25_WM_surface_right.txt
done > ./joblist_sample
```
Smooth
```
for file in ./results/partialgm_25_GM_surface/*left*;
do
echo depth_potential -smooth 28.28 ./results/partialgm_25_GM_surface/$(basename $file _partialgm_25_GM_surface_left.txt )_partialgm_25_GM_surface_left.txt  ./25_GM_surface_stereo/$(basename $file _partialgm_25_GM_surface_left.txt )_GM_stereo_left.obj  ./results/partialgm_25_GM_surface_smoothed/$(basename $file _partialgm_25_GM_surface_left.txt )_partialgm_25_GM_surface_smooth_left.txt
echo depth_potential -smooth 28.28 ./results/partialgm_25_GM_surface/$(basename $file _partialgm_25_GM_surface_left.txt )_partialgm_25_GM_surface_right.txt ./25_GM_surface_stereo/$(basename $file _partialgm_25_GM_surface_left.txt )_GM_stereo_right.obj  ./results/partialgm_25_GM_surface_smoothed/$(basename $file _partialgm_25_GM_surface_left.txt )_partialgm_25_GM_surface_smooth_right.txt
echo depth_potential -smooth 28.28 ./results/partialwm_25_WM_surface/$(basename $file _partialgm_25_GM_surface_left.txt )_partialwm_25_WM_surface_left.txt  ./25_WM_surface_stereo/$(basename $file _partialgm_25_GM_surface_left.txt )_WM_stereo_left.obj  ./results/partialwm_25_WM_surface_smoothed/$(basename $file _partialgm_25_GM_surface_left.txt )_partialwm_25_WM_surface_smooth_left.txt
echo depth_potential -smooth 28.28 ./results/partialwm_25_WM_surface/$(basename $file _partialgm_25_GM_surface_left.txt )_partialwm_25_WM_surface_right.txt ./25_WM_surface_stereo/$(basename $file _partialgm_25_GM_surface_left.txt )_WM_stereo_right.obj  ./results/partialwm_25_WM_surface_smoothed/$(basename $file _partialgm_25_GM_surface_left.txt )_partialwm_25_WM_surface_smooth_right.txt
done > ./joblist_smooth
```
Resample
```
for file in ./results/partialgm_25_GM_surface_smoothed/*left*; 
do
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./25_GM_surface_stereo/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_GM_stereo_left.obj ./results/partialgm_25_GM_surface_smoothed/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_partialgm_25_GM_surface_smooth_left.txt ./surf_maps/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_left_surfmap.sm ./results/partialgm_25_GM_surface_resampled/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_partialgm_25_GM_surface_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./25_GM_surface_stereo/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_GM_stereo_right.obj ./results/partialgm_25_GM_surface_smoothed/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_partialgm_25_GM_surface_smooth_right.txt ./surf_maps/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_right_surfmap.sm ./results/partialgm_25_GM_surface_resampled/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_partialgm_25_GM_surface_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./25_WM_surface_stereo/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_WM_stereo_left.obj ./results/partialwm_25_WM_surface_smoothed/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_partialwm_25_WM_surface_smooth_left.txt ./surf_maps/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_left_surfmap.sm ./results/partialwm_25_WM_surface_resampled/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_partialwm_25_WM_surface_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./25_WM_surface_stereo/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_WM_stereo_right.obj ./results/partialwm_25_WM_surface_smoothed/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_partialwm_25_WM_surface_smooth_right.txt ./surf_maps/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_right_surfmap.sm ./results/partialwm_25_WM_surface_resampled/$(basename $file _partialgm_25_GM_surface_smooth_left.txt)_partialwm_25_WM_surface_rsl_left.txt
done > ./joblist_resample
```
Copy-paste results on local computer for descriptive stats
```
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/collab_NIMG/denoised/results/partialgm_25_GM_surface_resampled/* .
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/collab_NIMG/denoised/results/partialwm_25_WM_surface_resampled/* .
```

## 28-01-2021
### Evaluate CSF partial volumes on 25_GM_surface
Processing
```
# Evaluate partial volumes on GM and WM
for file in ./CSF_partial_volumes/*;
do
echo volume_object_evaluate ./CSF_partial_volumes/$(basename $file _pve_exactcsf.mnc)_pve_exactcsf.mnc ./25_GM_surface_stereo/$(basename $file _pve_exactcsf.mnc)_GM_stereo_left.obj  ./results/partialcsf_25_GM_surface/$(basename $file _pve_exactcsf.mnc)_partialcsf_25_GM_surface_left.txt 
echo volume_object_evaluate ./CSF_partial_volumes/$(basename $file _pve_exactcsf.mnc)_pve_exactcsf.mnc ./25_GM_surface_stereo/$(basename $file _pve_exactcsf.mnc)_GM_stereo_right.obj  ./results/partialcsf_25_GM_surface/$(basename $file _pve_exactcsf.mnc)_partialcsf_25_GM_surface_right.txt
done > ./joblist_sample

# Smooth values
for file in ./results/partialcsf_25_GM_surface/*left*;
do
echo depth_potential -smooth 28.28 ./results/partialcsf_25_GM_surface/$(basename $file _partialcsf_25_GM_surface_left.txt )_partialcsf_25_GM_surface_left.txt  ./25_GM_surface_stereo/$(basename $file _partialcsf_25_GM_surface_left.txt )_GM_stereo_left.obj  ./results/partialcsf_25_GM_surface_smoothed/$(basename $file _partialcsf_25_GM_surface_left.txt )_partialcsf_25_GM_surface_smooth_left.txt
echo depth_potential -smooth 28.28 ./results/partialcsf_25_GM_surface/$(basename $file _partialcsf_25_GM_surface_left.txt )_partialcsf_25_GM_surface_right.txt ./25_GM_surface_stereo/$(basename $file _partialcsf_25_GM_surface_left.txt )_GM_stereo_right.obj  ./results/partialcsf_25_GM_surface_smoothed/$(basename $file _partialcsf_25_GM_surface_left.txt )_partialcsf_25_GM_surface_smooth_right.txt
done > ./joblist_smooth

# Resample into RSL space
for file in ./results/partialcsf_25_GM_surface_smoothed/*left*; 
do
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./25_GM_surface_stereo/$(basename $file _partialcsf_25_GM_surface_smooth_left.txt)_GM_stereo_left.obj ./results/partialcsf_25_GM_surface_smoothed/$(basename $file _partialcsf_25_GM_surface_smooth_left.txt)_partialcsf_25_GM_surface_smooth_left.txt ./surf_maps/$(basename $file _partialcsf_25_GM_surface_smooth_left.txt)_left_surfmap.sm ./results/partialcsf_25_GM_surface_resampled/$(basename $file _partialcsf_25_GM_surface_smooth_left.txt)_partialcsf_25_GM_surface_rsl_left.txt
echo surface-resample /opt/quarantine/CIVET/1.1.12/build/CIVET-1.1.12/models/surf_reg_model_left.obj ./25_GM_surface_stereo/$(basename $file _partialcsf_25_GM_surface_smooth_left.txt)_GM_stereo_right.obj ./results/partialcsf_25_GM_surface_smoothed/$(basename $file _partialcsf_25_GM_surface_smooth_left.txt)_partialcsf_25_GM_surface_smooth_right.txt ./surf_maps/$(basename $file _partialcsf_25_GM_surface_smooth_left.txt)_right_surfmap.sm ./results/partialcsf_25_GM_surface_resampled/$(basename $file _partialcsf_25_GM_surface_smooth_left.txt)_partialcsf_25_GM_surface_rsl_right.txt
done > ./joblist_resample
```

## 01-02-2021
### Calculate distance between surfaces
Copy-pastes
```
scp /data/chamal/projects/paroli/collab_NIMG/Civet211_denoised/*/thickness/*_native_rms_rsl_tlaplace_20mm_left.txt /data/chamal/projects/paroli/collab_NIMG/denoised/cortical_thickness/CT
scp /data/chamal/projects/paroli/collab_NIMG/Civet211_denoised/*/thickness/*_native_rms_rsl_tlaplace_20mm_right.txt /data/chamal/projects/paroli/collab_NIMG/denoised/cortical_thickness/CT
```
Divide CT by 2 (25% + 25% of CT for distance between surfaces)
```
for file in ./results/resampled/*left*;
do
echo vertstats_math -old_style_file -div ./bunch_of_twos.txt ./results/resampled/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_left.txt ./results/rsl_inverse/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_inv_left.txt
echo vertstats_math -old_style_file -div ./bunch_of_ones.txt ./results/resampled/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_right.txt ./results/rsl_inverse/$(basename $file _mid-thickness_rsl_left.txt)_mid-thickness_rsl_inv_right.txt
done > ./joblist_mid-thickness_rsl_inverse
```

## 11-02-2021
### Spin test of mean GWC and mean half_CT
Copy-pastes
```
scp /data/chamal/projects/emilyO/Tissue_contrast/collab/denoised/ratios/25_percent/*left_smoothed_20mm_rsl.txt /data/chamal/projects/paroli/project_collab_NIMG/denoised/GWC_25_percent
scp /data/chamal/projects/emilyO/Tissue_contrast/collab/denoised/ratios/25_percent/*right_smoothed_20mm_rsl.txt /data/chamal/projects/paroli/project_collab_NIMG/denoised/GWC_25_percent
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/project_collab_NIMG/denoised/GWC_25_percent/* .
```
Run Rscirpt calculating mean and sd
```
module load anaconda/5.1.0-python3 minc-toolkit/1.9.17 minc-stuffs/0.1.24^minc-toolkit-1.9.17 R/3.5.1 RMINC/1.5.2.3^minc-toolkit-1.9.17^R-3.5.1
Rscript descriptive_stats_GWC.R
```
Spin test
```
matlab -r 'SpinPermuCIVET(/data/chamal/projects/paroli/project_collab_NIMG/denoised/analysis/spin-test/data/GWC_left_mean.csv,/data/chamal/projects/paroli/project_collab_NIMG/denoised/analysis/spin-test/data/GWC_right_mean.csv,1000,results)'
```