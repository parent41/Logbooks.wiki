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