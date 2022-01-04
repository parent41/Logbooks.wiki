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