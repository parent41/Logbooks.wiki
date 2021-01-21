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
For real this time
```
scp /data/chamal/projects/emilyO/Tissue_contrast/collab/denoised/new_surfaces/25_GM_surfaces/* /data/chamal/projects/paroli/collab_NIMG/denoised/25_GM_surfaces_transformed
scp /data/chamal/projects/emilyO/Tissue_contrast/collab/denoised/new_surfaces/25_WM_surfaces/* /data/chamal/projects/paroli/collab_NIMG/denoised/25_WM_surfaces_transformed
scp /data/chamal/projects/paroli/collab_NIMG/Civet211_denoised/*/transforms/linear/*_t1_tal.xfm /data/chamal/projects/paroli/collab_NIMG/denoised/transforms
scp /data/chamal/projects/paroli/collab_NIMG/Civet211_denoised/*/classify/*_exactgm.mnc /data/chamal/projects/paroli/collab_NIMG/denoised/GM_partial_volumes
scp /data/chamal/projects/paroli/collab_NIMG/Civet211_denoised/*/classify/*_exactwm.mnc /data/chamal/projects/paroli/collab_NIMG/denoised/WM_partial_volumes
```
Sample partial volumes on 25_WM_surface
```

```
Sample partial volumes on 25_GM_surfaces
```

```
