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
### WMH segmentation test on Niagara with preprocessing
Setting up virtual environment in Niagara
```
module load NiaEnv/2019b intelpython2
conda create -n CondaEnv python=2.7.13
source activate CondaEnv
conda install -c hcc minc
```

Processing test for one subject
```
python ./WMHSP.py -c RF -i ./WMH_ADB0002_niagara.csv -d Y -m ./model_t1w_mask.mnc -f 10 -o ./output/ -t ./Preprocessed/ -e PT -n ./WMH_ADB0002_niagara.csv -p ./Trained_Classifiers/
```
## 2022-01-03
### Testing WMH segmentation alg on CIC
Processing test for one subject
```
module load anaconda/4.3.0-python2.7 minc-toolkit/1.9.17

conda create -n TestEnv
conda install -c hcc minc

python ./WMHSP.py -c RF -i ./WMH_ADB0002_CIC.csv -d Y -m ./model_t1w_mask.mnc -f 10 -o ./output/ -t ./Preprocessed/ -e PT -n ./WMH_ADB0002_CIC.csv -p ./Trained_Classifiers/
```
### New env on Niagara
Create env
```
module load NiaEnv/2018a python/2.7.14-anaconda5.1.0
virtualenv --system-site-packages ./WMH_env

source ~/.virtualenvs/WMH_env/bin/activate

conda install -c hcc minc
```
Didn't work...
Try other way
```
module load intelpython2/2019u5
virtualenv --system-site-packages ./WMH_env2

source ~/.virtualenvs/WMH_env2/bin/activate

conda install -c hcc minc
```
Also didn't work...

## 2021-01-04
### Retry WMH segmentation on CIC
Without virtual environment, and changing mincnlm with minc_anlm functions in the WMHSP.py code (now WMHSP_mod.py)
```
module load anaconda/4.3.0-python2.7 minc-toolkit/1.9.17

python ./WMHSP_mod.py -c RF -i ./WMH_ADB0002_CIC.csv -d Y -m ./model_t1w_mask.mnc -f 10 -o ./output/ -t ./Preprocessed/ -e PT -n ./WMH_ADB0002_CIC.csv -p ./Trained_Classifiers/
```
Didn't work because of scikit-learn versions...

### PLS on CIC
Set up virtual environment
```
module load anaconda/miniconda3
conda create --name PLS_env
source activate PLS_env
conda install numpy
conda install pandas
conda install scipy
conda install matplotlib
conda install statsmodels
conda install spyder

#Install pyls
conda info --envs # obtain the /path/to/PLS_venv
cd /home/cic/paroli/.conda/envs/PLS_env/lib/python3.9/site-packages
git clone https://github.com/rmarkello/pyls.git
cd pyls
python setup.py install
```

## 2022-01-13
### Retry WMH segmentation of CIC
Try algorithm without redoing preprocessing
```
module load anaconda/4.3.0-python2.7 minc-toolkit/1.9.17

python ./WMHSP_mod.py -c RF -i ./Preprocessed/555519_Preprocessed.csv -d N -m ./model_t1w_mask.mnc -f 10 -o ./output/ -t ./Preprocessed/ -e PT -n ./Preprocessed/555519_Preprocessed.csv -p ./Trained_Classifiers/
```
Error
```
/opt/quarantine/anaconda/4.3.0-python2.7/build/lib/python2.7/site-packages/sklearn/base.py:315: UserWarning: Trying to unpickle estimator DecisionTreeClassifier from version pre-0.18 when using version 0.18.1. This might lead to breaking code or invalid results. Use at your own risk.
  UserWarning)
Traceback (most recent call last):
  File "./WMHSP_mod.py", line 1566, in <module>
    main(sys.argv[1:])
  File "./WMHSP_mod.py", line 1381, in main
    clf=joblib.load(path_saved_classifier)
  File "/opt/quarantine/anaconda/4.3.0-python2.7/build/lib/python2.7/site-packages/sklearn/externals/joblib/numpy_pickle.py", line 575, in load
    obj = _unpickle(fobj, filename, mmap_mode)
  File "/opt/quarantine/anaconda/4.3.0-python2.7/build/lib/python2.7/site-packages/sklearn/externals/joblib/numpy_pickle.py", line 507, in _unpickle
    obj = unpickler.load()
  File "/opt/quarantine/anaconda/4.3.0-python2.7/build/lib/python2.7/pickle.py", line 864, in load
    dispatch[key](self)
  File "/opt/quarantine/anaconda/4.3.0-python2.7/build/lib/python2.7/site-packages/sklearn/externals/joblib/numpy_pickle.py", line 327, in load_build
    Unpickler.load_build(self)
  File "/opt/quarantine/anaconda/4.3.0-python2.7/build/lib/python2.7/pickle.py", line 1223, in load_build
    setstate(state)
  File "sklearn/tree/_tree.pyx", line 632, in sklearn.tree._tree.Tree.__setstate__ (sklearn/tree/_tree.c:8137)
KeyError: 'max_depth'
```
sklearn version in Anaconda 2.5.0: 0.17
Try segmentation alg with Anaconda 2.5.0 module loaded instead
```
module load anaconda/2.5 minc-toolkit/1.9.18

python ./WMHSP_mod.py -c RF -i ./Preprocessed/555519_Preprocessed.csv -d N -m ./model_t1w_mask.mnc -f 10 -o ./output/ -t ./Preprocessed/ -e PT -n ./Preprocessed/555519_Preprocessed.csv -p ./Trained_Classifiers/
```
Worked after Gabe installed pyezminc on Anaconda 2.5.0 module

## 2022-01-14
### Process WMH for all ADB cohort
input_csv folder contains csv files with (subject, T1 path, T2 path)
```
#!/bin/bash

for file in ./input_csv/*;
do
echo python ./WMHSP_mod.py -c RF -i $file -d Y -m ./model_t1w_mask.mnc -f 10 -o ./output/ -t ./Preprocessed/ -e PT -n $file -p ./Trained_Classifiers/
done > joblist
```
Only processing worked
Try WMH segmentation for one subject
```
python ./WMHSP_mod.py -c RF -i ./Preprocessed/932875_Preprocessed.csv -d N -m ./model_t1w_mask.mnc -f 10 -o ./output/ -t ./Preprocessed/ -e PT -n ./Preprocessed/932875_Preprocessed.csv -p ./Trained_Classifiers/
```

### Try to run WMH alg on Niagara, memory problems on CIC
Create new virtual environment
```
module load python/2.7.15
module load cobralab/2019b
cd ~/.virtualenvs
virtualenv --system-site-packages ~/.virtualenvs/WMH_env
source ~/.virtualenvs/WMH_env/bin/activate

#Downgrade packages to the same version as anaconda 2.5
pip install --upgrade numpy==1.10.4
pip install --upgrade scikit-learn==0.17

git clone https://github.com/BIC-MNI/pyezminc/blob/master/setup.py
cd pyezminc
/home/m/mchakrav/parent41/.virtualenvs/WMH_env/bin/python setup.py install
```
Try WMH segmentation
```
python ./WMHSP_mod.py -c RF -i ./WMH_ADB0002_niagara.csv -d Y -m ./model_t1w_mask.mnc -f 10 -o ./output/ -t ./Preprocessed/ -e PT -n ./WMH_ADB0002_niagara.csv -p ./Trained_Classifiers/
```
Copy-paste all raw files
```
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/raw_data/ADB/T1w/* /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD/T1
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/raw_data/ADB/T2w/* /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD/T2
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/WMH_AD/input_csv_niag/* /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD/input_csv
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/raw_data/prevent_AD/T1w/* /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD/T1
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/raw_data/prevent_AD/T2w/* /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD/T2
```

## Run WMH segmentation for all ADB
```
module load python/2.7.15 cobralab/2019b
source /home/m/mchakrav/parent41/.virtualenvs/WMH_env/bin/activate

for file in ./input_csv/*;
do
echo python ./WMHSP_mod.py -c RF -i $file -d Y -m ./model_t1w_mask.mnc -f 10 -o ./output/ -t ./Preprocessed/ -e PT -n $file -p ./Trained_Classifiers/
done > joblist

qbatch -N WMH_AD --chunksize 1 -w 12:00:00 joblist
```
Transfer results back to CIC
```
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD/output/* paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/WMH_AD/WMH_processing_pre_inc/output
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD/Preprocessed/* paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/WMH_AD/WMH_processing_pre_inc/Preprocessed
```

## 2022-01-17
### Bpipe for ADB
Processing
```
git clone https://github.com/CobraLab/minc-bpipe-library.git
rm minc-bpipe-library/bpipe.config
mkdir t1_bpipe-outputs && cd t1_bpipe-outputs
module load cobralab
../minc-bpipe-library/bpipe-batch.sh ../minc-bpipe-library/pipeline.bpipe /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD/T1/*.mnc > joblist
qbatch -N t1_bpipe_ADB --chunksize 1 --walltime=8:00:00 joblist
```
### Get raw MP2RAGE data for ADB and prevent_AD
copy-pastes
```
scp /data/chamal/projects/aurelie/T2star_MP2RAGE/NEW/MP2RAGE_raw/ADB* /data/chamal/projects/paroli/raw_data/ADB/MP2RAGE
scp /data/chamal/projects/aurelie/T2star_MP2RAGE/NEW/MP2RAGE_raw/ABD* /data/chamal/projects/paroli/raw_data/ADB/MP2RAGE
scp /data/chamal/projects/aurelie/T2star_MP2RAGE/NEW/MP2RAGE_raw/MTL* /data/chamal/projects/paroli/raw_data/prevent_AD/MP2RAGE
```

## 2022-01-18
### Downsample T2w to 1mm iso and upsample T1w to 0.64mm iso
Processing
```
cd /data/chamal/projects/paroli/raw_data

# Upsample T1w of ADB and prevent_AD to 0.64mm isotropic

module load minc-toolkit/1.9.18 qbatch

mkdir ./ADB/T1w_up064mm
for file in ./ADB/T1w/*;
do
echo autocrop -isostep 0.64 $file ./ADB/T1w_up064mm/$(basename $file .mnc)_up064mm.mnc
done > joblist_upsample

mkdir ./prevent_AD/T1w_up064mm
for file in ./prevent_AD/T1w/*;
do
echo autocrop -isostep 0.64 $file ./prevent_AD/T1w_up064mm/$(basename $file .mnc)_up064mm.mnc
done >> joblist_upsample

qbatch joblist_upsample

# Downsample T2w of ADB and prevent_AD to 1mm isotropic
module load minc-toolkit/1.9.18 qbatch

mkdir ./ADB/T2w_down1mm
for file in ./ADB/T2w/*;
do
echo autocrop -isostep 1 $file ./ADB/T2w_down1mm$(basename $file .mnc)_down1mm.mnc
done > joblist_downsample

mkdir ./prevent_AD/T2w_down1mm
for file in ./prevent_AD/T2w/*;
do
echo autocrop -isostep 1 $file ./prevent_AD/T2w_down1mm$(basename $file .mnc)_down1mm.mnc
done >> joblist_downsample

qbatch joblist_downsample
```
## WMH segmentation run with downsampled T2w
Copy-paste downsampled T2w to Niagara (and other inputs)
```
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/raw_data/ADB/T2w_down1mm/* /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD_2/T2_down1mm
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/raw_data/prevent_AD/T2w_down1mm/* /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD_2/T2_down1mm
scp /home/m/mchakrav/parent41/scratch/WMH_AD/T1/* /home/m/mchakrav/parent41/scratch/WMH_AD_2/T1/
rsync -avz -e 'ssh -p 8764' paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/WMH_AD/WMH_processing_2/input_csv/* /gpfs/fs0/scratch/m/mchakrav/parent41/WMH_AD_2/input_csv
scp /home/m/mchakrav/parent41/scratch/WMH_AD/Trained_Classifiers/* /home/m/mchakrav/parent41/scratch/WMH_AD_2/Trained_Classifiers/
```

## 2022-01-19
### Transfer bpipe ADB results to CIC
Copy-pastes
```
rsync -avz -e 'ssh -p 8764' /gpfs/fs0/scratch/m/mchakrav/parent41/bpipe_ADB/* paroli@ps395560.dreamhostps.com:/data/chamal/projects/paroli/bpipe/ADB
```
### Transform Mahsa's WMH masks from stx to native space
Processing
```
module load minc-toolkit/1.9.18 qbatch

for file in ./WMH_processing_mahsa/WMHs_mask_MNI/*;
do
echo mincresample $file -transform ./WMH_processing_mahsa/WMHs_transforms/$(basename $file _WMH_RF.mnc)_V1_t1_stx2.xfm ./WMH_processing_mahsa/WMHs_mask_native/$(basename $file .mnc)_native.mnc -invert_transform -like ../raw_data/ADB/T1w/$(basename $file _WMH_RF.mnc)_t1.mnc -nearest -clobber
done > joblist
```
Calculate WMH volume
```
for file in ./WMH_processing_mahsa/WMHs_mask_native/*;
do
mincstats -mask $file -mask_binvalue 0,1 $file > ./WMH_processing_mahsa/WMHs_all_volume_native/$(basename $file _WMH_RF_native.mnc)_WMH_native_all_volume.txt
done
```
## 2022-01-20
### iterativeN3 preprocessing
On niagara (modified iterativeN3.sh script for ADNI template instead of ICBM)
```
cd ~/scratch/WMH_AD_2/iterativeN3

# Make joblist
module load cobralab

for file in ../T1/*;
do
echo ./iterativeN3.sh $file $(basename $file .mnc)_itN3.mnc
done > joblist

qbatch --chunksize 20 -w 8:00:00 -N itN3_ADB joblist
```
## 2022-05-03
### Install Nighres
Make virtual environment
```
module load anaconda/5.1.0-python3 git/2.3.0

git clone https://github.com/nighres/nighres
conda env create --name nighres_env --file=/data/chamal/projects/paroli/Nighres/nighres/conda-nighres.yml
conda activate nighres_env
./nighres/build.sh
python3 -m pip install ./nighres
```
