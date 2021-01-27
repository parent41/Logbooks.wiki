## 16-10-2020
### Ran CIVET on ADB
T1 : /data/chamal/projects/aurelie/T2star_MP2RAGE/mprage-scan

Masks : /data/chamal/projects/aurelie/T2star_MP2RAGE/brainmask
* 154 masks for 198 t1s = 44 t1s without masks, problem?

Parameters :
```
CIVET_Processing_Pipeline -sourcedir input -targetdir output -lsq12 -mean-curvature -mask-hippocampus -resample-surfaces -N3-distance 0 -correct-pve -surface-atlas AAL -interp sinc -template 0.50 -thickness tlaplace 0:30 -area-fwhm 0:40 -volume-fwhm 0:40 -granular -run ADBxxxx or MTLxxxx`
```
> Didn’t QC all the ‘verify’ pictures

## 19-10-2020
### CIVET : Cortical thickness analysis between ADB groups
R code : 
```
library (RMINC)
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
```

F-table left hemisphere : https://user-images.githubusercontent.com/61847926/98015411-bf98e600-1dca-11eb-81bf-833660d5c40e.png

F-table right hemisphere : https://user-images.githubusercontent.com/61847926/98015383-b740ab00-1dca-11eb-9b98-9657f2e97c51.png

## 28-10-2020
### WMH segmentation ADB : Subject QC (/data/chamal/projects/paroli/WMH_subject_exclusions.xlsx)
Take only subjects with a motion score <=2 (see /data/chamal/projects/aurelie/ADB_data/ADB_QC.ods and /data/chamal/projects/aurelie/Prevent_AD/prevent_AD_QC.ods)

Check duplicate scans of subjects which passed the motion QC to take the best scan (took the same ones chosen by Aurélie in /data/chamal/projects/aurelie/ADB_data/ADB_QC.ods)
* ADB0060 T1: Accepted: ADB0060-11-MPRAGEADNI_iPAT2_1.mnc; Rejected: ADB0060-11-MPRAGEADNI_iPAT2_2.mnc
* ADB0060 T2: Accepted: ADB0060-10-T2w_space_1.mnc; Rejected: ADB0060-10-T2w_space_2.mnc
* ADB0195 T1: Accepted: ADB0195-11-MPRAGEADNI_iPAT2_1.mnc; Rejected: ADBO195-11-MPRAGEADNI_iPAT2_1.mnc
* ADB0195 T2: Accepted: ADB0195-10-T2w_space_1.mnc; Rejected: ADBO195-10-T2w_space_1.mnc
* ADB0256 T1: Accepted: ADB0256-5-MPRAGEADNI_iPAT2_1.mnc; Rejected: ADB0256-7-MPRAGEADNI_iPAT2_1.mnc
* ADB0256 T2: Accepted: ADB0256-4-T2w_space_1.mnc; Rejected: ADB0256-6-T2w_space_1.mnc
* ADB0271 T2: Accepted: ADB0271-12-T2w_space_1.mnc; Rejected: ADB0271-10-T2w_space_1.mnc

## 02-11-2020
### Test WMH segmentation tool in Niagara

Bash code : 
```
python ./WMHSP.py -c RF -i WMH_subjects_test_niagara.csv -d Y -m model_t1w_mask.mnc -f 10 -o output/ -t Preprocessed/ -e PT -n WMH_subjects_test_niagara.csv -p Trained_Classifiers/
```

* WMH_subjects_test_niagara.csv : T1 and T2 file of ADB0002

Bash errors : 
```
spawn: exec of minc_modify_header failed: Argument list too long
nu_evaluate: crashed while running minc_modify_header (termination status=65280)
nu_correct: crashed while running nu_evaluate (termination status=65280)
```
* Does not seem to be a problem for the preprocessing step

```
/scinet/intel/2019u4/intelpython3/lib/python3.6/site-packages/sklearn/base.py:253: UserWarning: Trying to unpickle estimator DecisionTreeClassifier from version pre-0.18 when using version 0.20.3. This might lead to breaking code or invalid results. Use at your own risk.
  UserWarning)
Traceback (most recent call last):
  File "./WMHSP.py", line 1566, in <module>
    main(sys.argv[1:])
  File "./WMHSP.py", line 1381, in main
    clf=joblib.load(path_saved_classifier)
  File "/scinet/intel/2019u4/intelpython3/lib/python3.6/site-packages/sklearn/externals/joblib/numpy_pickle.py", line 598, in load
    obj = _unpickle(fobj, filename, mmap_mode)
  File "/scinet/intel/2019u4/intelpython3/lib/python3.6/site-packages/sklearn/externals/joblib/numpy_pickle.py", line 526, in _unpickle
    obj = unpickler.load()
  File "/scinet/intel/2019u4/intelpython3/lib/python3.6/pickle.py", line 1050, in load
    dispatch[key[0]](self)
  File "/scinet/intel/2019u4/intelpython3/lib/python3.6/site-packages/sklearn/externals/joblib/numpy_pickle.py", line 339, in load_build
    Unpickler.load_build(self)
  File "/scinet/intel/2019u4/intelpython3/lib/python3.6/pickle.py", line 1507, in load_build
    setstate(state)
  File "sklearn/tree/_tree.pyx", line 649, in sklearn.tree._tree.Tree.__setstate__
KeyError: 'max_depth'
```

* After the preprocessing step is done, but cannot complete the segmentation (output folder empty)

### Do preprocessing step for WMH for the ADB subjects previously chosen in Niagara
Make one csv per subject

* Using /data/chamal/projects/paroli/WMH_ADB/make_individual_csv_niagara.py
* Result : one csv per subject in /data/chamal/projects/paroli/WMH_ADB/input

Load modules in Niagara
```
module load cobralab/2019b
```
Start job in Niagara
```
qbatch -N WMH_ADB_2 -w 12:00:00 joblist`
```
Result : All (?) preprocessed files for WMH segmentation in /data/chamal/projects/paroli/WMH_ADB/Preprocessed

## 06-11-20
### Try to run WMH segmentation with python 2 in CIC (with previously preprocessed files)
load modules
```
module load anaconda/2.5
module load  minc-toolkit/1.0.01
module load pyminc/0.4
```
Run code
```
python ./WMHSP_py2.py -c RF -i WMH_subjects_test.csv -d N -m model_t1w_mask.mnc -f 10 -o output/ -t Preprocessed/ -e PT -n WMH_subjects_test.csv -p Trained_classifiers/
```
Bash error
```
Traceback (most recent call last):
  File "./WMHSP_py2.py", line 1567, in <module>
    main(sys.argv[1:])
  File "./WMHSP_py2.py", line 1397, in main
    print(Mask_Files_Test[i])
IndexError: string index out of range
```
* No data in Mask_Files_Test variable

Mask_Files_Test definition code (lines 365-380) in WMHSP_py2.py
```
def get_addressess(TestList):
          
    InputListInfo_Test = load_csv(TestList)    
    ID_Test = InputListInfo_Test['Subjects']
    if 'XFMs' in InputListInfo_Test:    
        XFM_Files_Test = InputListInfo_Test['XFMs']
        xfmf = 'exists'
    else:
        xfmf = ''
        XFM_Files_Test = ''
    if 'Masks' in InputListInfo_Test:    
        Mask_Files_Test = InputListInfo_Test['Masks']
        maskf = 'exists'
    else:
        maskf = ''
        Mask_Files_Test = ''
```
## 19-01-2021
### Copy-paste ADB files for Mahsa
Copy-pastes
```
scp /data/chamal/projects/ad-biomarkers/subject_scans/*/*/minc/*FLAIR* /data/chamal/projects/paroli/WMH_ADB/data_for_mahsa/FLAIR
scp /data/chamal/projects/ad-biomarkers/subject_scans/*/*/minc/*T2w_space* /data/chamal/projects/paroli/WMH_ADB/data_for_mahsa/T2
scp /data/chamal/projects/ad-biomarkers/subject_scans/*/*/minc/*MPRAGEADNI* /data/chamal/projects/paroli/WMH_ADB/data_for_mahsa/T1
```
Rename FLAIR
```
rename -n 's/.{11}(.*)/$1/' *
rename -n 's/^(.{7}).*(\..*)$/$1$2/' *
rename -n 's/\.mnc$/_FLAIR.mnc/' *
```
Errors
```
2018_05_18-ADB0256-19-3D_FLAIR(t2_spc_da-fl_irprep_sag_p2_iso)_1.mnc not renamed: ADB0256-19-3D_FLAIR(t2_spc_da-fl_irprep_sag_p2_iso)_1.mnc already exists
ADB0050-19-3D_FLAIR(t2_spc_da-fl_irprep_sag_p2_iso)_2.mnc not renamed: ADB0050.mnc already exists
ADB0060-12-3D_FLAIR(t2_spc_da-fl_irprep_sag_p2_iso)_2.mnc not renamed: ADB0060.mnc already exists
file named 2018_05_FLAIR.mnc ???
```
Rename T1s
```
rename -n 's/.{11}(.*)/$1/' *
rename -n 's/^(.{7}).*(\..*)$/$1$2/' *
rename -n 's/\.mnc$/_t1.mnc/' *
```
errors
```
ADB0060-11-MPRAGEADNI_iPAT2_2.mnc not renamed: ADB0060.mnc already exists
ADB0112-19-MPRAGEADNI_iPAT2_1.mnc not renamed: ADB0112.mnc already exists
ADB0114-13-MPRAGEADNI_iPAT2_1.mnc not renamed: ADB0114.mnc already exists
ADB0204-20-MPRAGEADNI_iPAT2_1.mnc not renamed: ADB0204.mnc already exists
ADB0208-13-MPRAGEADNI_iPAT2_1.mnc not renamed: ADB0208.mnc already exists
ADB0256-7-MPRAGEADNI_iPAT2_1.mnc not renamed: ADB0256.mnc already exists
ADB0264-13-MPRAGEADNI_iPAT2_1.mnc not renamed: ADB0264.mnc already exists
ADB0331-20-MPRAGEADNI_iPAT2_1.mnc not renamed: ADB0331.mnc already exists
ADB0350-22-MPRAGEADNI_iPAT2_1.mnc not renamed: ADB0350.mnc already exists
ADB1002-22-MPRAGEADNI_iPAT2_1.mnc not renamed: ADB1002.mnc already exists
ADB1003-13-MPRAGEADNI_iPAT2_1.mnc not renamed: ADB1003.mnc already exists
```
Rename T2s
```
rename -n 's/.{11}(.*)/$1/' *
rename -n 's/^(.{7}).*(\..*)$/$1$2/' *
rename -n 's/\.mnc$/_t2.mnc/' *
```
Errors
```
ADB0060-10-T2w_space_2.mnc not renamed: ADB0060.mnc already exists
ADB0075-12-T2w_space_1.mnc not renamed: ADB0075.mnc already exists
ADB0114-12-T2w_space_1.mnc not renamed: ADB0114.mnc already exists
ADB0133-23-T2w_space_1.mnc not renamed: ADB0133.mnc already exists
ADB0147-12-T2w_space_1.mnc not renamed: ADB0147.mnc already exists
ADB0147-21-T2w_space_1.mnc not renamed: ADB0147.mnc already exists
ADB0148-12-T2w_space_1.mnc not renamed: ADB0148.mnc already exists
ADB0178-4-T2w_space_1.mnc not renamed: ADB0178.mnc already exists
ADB0194-19-T2w_space_1.mnc not renamed: ADB0194.mnc already exists
ADB0204-21-T2w_space_1.mnc not renamed: ADB0204.mnc already exists
ADB0208-12-T2w_space_1.mnc not renamed: ADB0208.mnc already exists
ADB0208-5001-PosDisp:[10]T2w_space_1.mnc not renamed: ADB0208.mnc already exists
ADB0208-5001-PosDisp:[10]T2w_space_2.mnc not renamed: ADB0208.mnc already exists
ADB0212-12-T2w_space_1.mnc not renamed: ADB0212.mnc already exists
ADB0215-12-T2w_space_1.mnc not renamed: ADB0215.mnc already exists
ADB0238-12-T2w_space_1.mnc not renamed: ADB0238.mnc already exists
ADB0256-6-T2w_space_1.mnc not renamed: ADB0256.mnc already exists
ADB0264-12-T2w_space_1.mnc not renamed: ADB0264.mnc already exists
ADB0271-12-T2w_space_1.mnc not renamed: ADB0271.mnc already exists
ADB0281-12-T2w_space_1.mnc not renamed: ADB0281.mnc already exists
ADB0342-12-T2w_space_1.mnc not renamed: ADB0342.mnc already exists
ADB1003-12-T2w_space_1.mnc not renamed: ADB1003.mnc already exists
```
### Copy-paste prevent-ad files for Mahsa
Copy-pastes
```
scp /data/chamal/projects/marie-lise/prevent-ad/raw_data/MINC/FLAIR/all/* /data/chamal/projects/paroli/WMH_ADB/data_for_mahsa/prevent_ad/FLAIR
scp /data/chamal/projects/aurelie/Prevent_AD/rawdata/T2/* /data/chamal/projects/paroli/WMH_ADB/data_for_mahsa/prevent_ad/T2
scp /data/chamal/projects/aurelie/Prevent_AD/rawdata/T1/* /data/chamal/projects/paroli/WMH_ADB/data_for_mahsa/prevent_ad/T1
```
Rename FLAIRs
```
rename -n 's/^(.{7}).*(\..*)$/$1$2/' *
rename -n 's/\.mnc$/_FLAIR.mnc/' *
```
Rename T2s
```
rename -n 's/.{18}(.*)/$1/' *
rename -n 's/^(.{7}).*(\..*)$/$1$2/' *
rename -n 's/\.mnc$/_T2.mnc/' *
```
Errors
```
MTL0647_346730_PREBL00_20170516_160743977_T2w_space.mnc not renamed: MTL0647.mnc already exists
MTL0669_527016_PREBL00_20170515_152532811_T2w_space.mnc not renamed: MTL0669.mnc already exists
```
Rename T1s
```
rename -n 's/.{18}(.*)/$1/' *
rename -n 's/\.mnc$/_T1.mnc/' *
```
Errors
```
MTL0647_346730_PREBL00_20170516_160743977_MPRAGE.mnc not renamed: MTL0647.mnc already exists
```