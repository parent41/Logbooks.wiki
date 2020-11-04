## 30-10-2020
### Copy CIVET white_surface and mid_surface files from ADB controls into BSC folder for subsequent analysis
ADB participants chosen for BSC analysis:
* From all the ADB subjects (/data/chamal/projects/paroli/WMH_subject_exclusions.xlsx), took only the ones who passed motion QC (t1 AND t2 motion score <= 2)
* From the ones who passed motion QC, took only HC
* Participants IDs that passed are in /data/chamal/projects/paroli/BSC_validation/BSC_ADB_HC.csv
* **Question: take basic white surface or rsl ?**
* * **E.g., ADB0002_white_surface_left_81920.obj or ADB0002_white_surface_rsl_left_81920.obj**

All white_surfaces objects from CIVET ADB copied in /data/chamal/projects/paroli/BSC_validation/ADB_HC/white_surfaces
* Removed all files but the ones of HC subjects
* Removed files of subjects that failed CIVET
* * ADB0034
* * ABD0303
* **Do I have to QC CIVET surfaces?**

Same for mid_surfaces objects (copied in /data/chamal/projects/paroli/BSC_validation/ADB_HC/mid_surfaces)

## 04-11-2020
### Generate new gray matter surfaces from white_surfaces for selected ADB subjects
* Modify generate_gray_surfaces code so it finds mid_surfaces files
* * Add _81920 at the end of average_surfaces "$new_fraction"_surfaces/$(basename $file _white_surface_left_81920.obj)_"$new_fraction"_surface_left.obj none none 1 $file "$old_fraction"_surfaces/$(basename $file _white_surface_left_81920.obj)_"$old_fraction"_surface_left **_81920** .obj
* Create output folder before running generate_gray_surfaces
* * mkdir 25_surfaces
* * mkdir 12_5_surfaces
* * mkdir 6_25_surfaces
* * mkdir 18_75_surfaces
* Run generate_gray_surfaces
1. ./generate_gray_surfaces mid 25
2. ./generate_gray_surfaces 25 12_5
3. ./generate_gray_surfaces 12_5 6_25
4. ./generate_gray_surfaces ? 18_75