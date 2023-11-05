Welcome to the UB-Mannheim tesstrain wiki!

## How to train german_print

### AustrianNewspapers

```
mkdir -p AustrianNewspapers
for xml in $(find data/* -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../../../gt/$dir; mkdir -p $outdir; xml=$(basename $xml); echo $xml; page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
```

### Fibeln

```
mkdir -p ~/src/github/UB-Mannheim/Fibeln
cd ~/src/github/UB-Mannheim/Fibeln
for xml in $(find * -name "*.xml"|xargs fgrep -l 2013-07-15); do (dir=$(dirname $xml); cd $dir; outdir=../gt/$dir; mkdir -p $outdir; xml=$(basename $xml); echo $xml; page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
for xml in $(fgrep -l 2019-07-15 $(find * -name "*.xml")); do (dir=$(dirname $xml); cd $dir; outdir=../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2019-07-15 --text --verbose $xml); done 2>&1 | tee -a page2img.log
```

### GT4HistOCR
### HKB
### NZZ
### Reichsanzeiger
### Weisthuemer
### digi-gt
### digitue-gt
### 

### Run training

```
mkdir -p data/gt
ln -s ~/src/github/UB-Mannheim/AustrianNewspapers/gt data/gt/AustrianNewspapers
/usr/bin/time -p nice make EPOCHS=1 MODEL_NAME=german_print GROUND_TRUTH_DIR=data/gt RATIO_TRAIN=0.99 training 2>&1 | tee -a training.log
```
