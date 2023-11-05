Welcome to the UB-Mannheim tesstrain wiki!

## How to train german_print

### AustrianNewspapers

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/AustrianNewspapers.git ~/src/github/UB-Mannheim/AustrianNewspapers
cd ~/src/github/UB-Mannheim/AustrianNewspapers
for xml in $(find data/* -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../../../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
```

### Fibeln

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/Fibeln.git ~/src/github/UB-Mannheim/Fibeln
cd ~/src/github/UB-Mannheim/Fibeln
for xml in $(find * -name "*.xml"|xargs fgrep -l 2013-07-15); do (dir=$(dirname $xml); cd $dir; outdir=../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
for xml in $(fgrep -l 2019-07-15 $(find * -name "*.xml")); do (dir=$(dirname $xml); cd $dir; outdir=../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2019-07-15 --text --verbose $xml); done 2>&1 | tee -a page2img.log
```

### GT4HistOCR

```
mkdir -p ~/src/code
cd ~/src/code
git clone https://code.bib.uni-mannheim.de/ocr-d/GT4HistOCR.git
```

### HKB

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/hkb-gt.git ~/src/github/UB-Mannheim/hkb-gt
cd ~/src/github/UB-Mannheim/hkb-gt/data
./download_images_to_page.sh
cd GT-PAGE
for xml in $(find * -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../../../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
mv page2img.log ../../gt/
```

### NZZ

```
mkdir ~/src/github/impresso
git clone https://github.com/UB-Mannheim/NZZ-black-letter-ground-truth.git ~/src/github/impresso/NZZ-black-letter-ground-truth
cd ~/src/github/impresso/data/GT-PAGE
for xml in $(find . -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../../../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
mv page2img.log ../../../gt/
```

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
