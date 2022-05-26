

# Conda environment

## Create Conda environment

```
git clone https://github.com/czbiohub/MIDAS2.0.git .
cd MIDAS2.0

conda env create --name=midas2.0 --quiet --file midas2.yml
cpanm Bio::SearchIO::hmmer --force # Temporary fix for Prokka

pip install midas2
```

## Export Conda Environment

```
conda update --all 
conda clean –all

conda env export --no-builds | grep -v "^prefix:" > midas2.yml
```

