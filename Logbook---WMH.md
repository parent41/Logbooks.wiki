## 16-10-2020
Ran CIVET on ADB
* T1 : /data/chamal/projects/aurelie/T2star_MP2RAGE/mprage-scan
* Masks : /data/chamal/projects/aurelie/T2star_MP2RAGE/brainmask
* * 154 masks for 198 t1s = 44 t1s without masks, problem?
* Parameters :
> > `CIVET_Processing_Pipeline -sourcedir input -targetdir output -lsq12 -mean-curvature -mask-hippocampus -resample-surfaces -N3-distance 0 -correct-pve -surface-atlas AAL -interp sinc -template 0.50 -thickness tlaplace 0:30 -area-fwhm 0:40 -volume-fwhm 0:40 -granular -run ADBxxxx or MTLxxxx`
* * Didn’t QC all the ‘verify’ pictures

## 19-10-2020
CIVET : Cortical thickness analysis between ADB groups
* R code : 
> > `library (RMINC)
data <- read.csv('/data/chamal/projects/paroli/CIVET_ADB/ADB_group_age_sex_v2.csv')
data$left_thickness <- paste("/data/chamal/projects/paroli/CIVET_ADB/output/",data$ID, "/thickness/",data$ID,"_native_mc_rsl_0mm_gray_left.txt", sep="")
data$right_thickness <- paste("/data/chamal/projects/paroli/CIVET_ADB/output/",data$ID, "/thickness/",data$ID,"_native_mc_rsl_0mm_gray_right.txt", sep="")
data$Groups<-relevel(data$Groups, ref="HC")
vs_left <- vertexLm(left_thickness ~ Groups + Age + Sex, data)
vs_right <- vertexLm(right_thickness ~ Groups + Age + Sex, data)
vertexFDR(vs_left)
write.table(x=vs_left[,"tvalue-GroupsAD"], col.names=FALSE, row.names=FALSE, file="civet_ADB_HCvsAD_lh_contrast_21-10-2020.txt")
write.table(x=vs_left[,"tvalue-GroupsFAMHX"], col.names=FALSE, row.names=FALSE, file="civet_ADB_HCvsFAMHX_lh_contrast_21-10-2020.txt")
write.table(x=vs_left[,"tvalue-GroupsMCI"], col.names=FALSE, row.names=FALSE, file="civet_ADB_HCvsMCI_lh_contrast_21-10-2020.txt")
vertexFDR(vs_right)
write.table(x=vs_right[,"tvalue-GroupsAD"], col.names=FALSE, row.names=FALSE, file="civet_ADB_HCvsAD_rh_contrast_21-10-2020.txt")
write.table(x=vs_right[,"tvalue-GroupsFAMHX"], col.names=FALSE, row.names=FALSE, file="civet_ADB_HCvsFAMHX_rh_contrast_21-10-2020.txt")
write.table(x=vs_right[,"tvalue-GroupsMCI"], col.names=FALSE, row.names=FALSE, file="civet_ADB_HCvsMCI_rh_contrast_21-10-2020.txt")
q()`
* F-table left hemisphere
> > https://user-images.githubusercontent.com/61847926/98015411-bf98e600-1dca-11eb-81bf-833660d5c40e.png
* F-table right hemisphere
> > https://user-images.githubusercontent.com/61847926/98015383-b740ab00-1dca-11eb-9b98-9657f2e97c51.png