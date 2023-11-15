Welcome to the UB-Mannheim tesstrain wiki!

## How to train german_print

### Prepare training data

The ground truth data sets contain more than 500000 text lines:

```
AustrianNewspapers 59822
Fibeln 3871
GT4HistOCR 313204
HKB 13394
NZZ 31003
Reichsanzeiger 119221
Weisthuemer 1969
```

The counts for dach-gt, digi-gt and digitue-gt are still missing in that summary. Those data sets were not used for the first Tesseract training of `german_print`.

The currently best new Tesseract model was used on all line images and the results compared with the ground truth lines.
Here are the resulting line error rates (LER) where Tesseract result and ground truth text were different:

```
AustrianNewspapers 12764 – LER 21.3 %
Fibeln 1093 – LER 28.2 %
GT4HistOCR 43529 – LER 13.8 %
HKB 1807 – LER 13.4 %
NZZ 5830 – LER 18.8 %
Reichsanzeiger 21403 – LER 17.9 %
Weisthuemer 505 – LER 25.6 %
```

#### AustrianNewspapers

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/AustrianNewspapers.git ~/src/github/UB-Mannheim/AustrianNewspapers
cd ~/src/github/UB-Mannheim/AustrianNewspapers
for xml in $(find data/* -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../../../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
```

#### Fibeln

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/Fibeln.git ~/src/github/UB-Mannheim/Fibeln
cd ~/src/github/UB-Mannheim/Fibeln
for xml in $(find * -name "*.xml"|xargs fgrep -l 2013-07-15); do (dir=$(dirname $xml); cd $dir; outdir=../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
for xml in $(fgrep -l 2019-07-15 $(find * -name "*.xml")); do (dir=$(dirname $xml); cd $dir; outdir=../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2019-07-15 --text --verbose $xml); done 2>&1 | tee -a page2img.log
```

#### GT4HistOCR

```
mkdir -p ~/src/code
cd ~/src/code
git clone https://code.bib.uni-mannheim.de/ocr-d/GT4HistOCR.git
```

#### HKB

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/hkb-gt.git ~/src/github/UB-Mannheim/hkb-gt
cd ~/src/github/UB-Mannheim/hkb-gt/data
./download_images_to_page.sh
cd GT-PAGE
for xml in $(find * -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../../../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
mv page2img.log ../../gt/
```

#### NZZ

```
mkdir ~/src/github/impresso
git clone https://github.com/UB-Mannheim/NZZ-black-letter-ground-truth.git ~/src/github/impresso/NZZ-black-letter-ground-truth
cd ~/src/github/impresso/data/GT-PAGE
for xml in $(find . -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../../../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
mv page2img.log ../../../gt/
```

#### Reichsanzeiger

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/reichsanzeiger-gt.git ~/src/github/UB-Mannheim/reichsanzeiger-gt
cd ~/src/github/UB-Mannheim/reichsanzeiger-gt/data
./download_images.sh
mv images/* reichsanzeiger-1820-1939/GT-PAGE/
rmdir images
cd reichsanzeiger-1820-1939/GT-PAGE
for xml in $(find . -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../../../gt/$dir/$(basename $xml .xml); mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
mv page2img.log ../../../gt/
```

#### Weisthuemer

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/Weisthuemer.git ~/src/github/UB-Mannheim/Weisthuemer
cd ~/src/github/UB-Mannheim/Weisthuemer/Transcription
for xml in $(find * -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../../gt/$dir/$(basename $xml .xml); mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2019-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
mv page2img.log ../gt
```

#### dach-gt

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/dach-gt.git ~/src/github/UB-Mannheim/dach-gt
```

#### digi-gt

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/digi-gt.git ~/src/github/UB-Mannheim/digi-gt
cd ~/src/github/UB-Mannheim/digi-gt
# Get images.
for xml in $(find * -name "*.xml"); do (cd $(dirname $xml); page=$(basename $xml .xml); ppn=$(echo $page|sed "s/_.*//"); wget https://digi.bib.uni-mannheim.de/fileadmin/digi/$ppn/max/$page.jpg); done
# Extract line texts and images.
for xml in $(find * -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2019-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
mv page2img.log gt/
```

#### digitue-gt

```
mkdir ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/digitue-gt.git ~/src/github/UB-Mannheim/digitue-gt
cd ~/src/github/UB-Mannheim/digitue-gt
# Get images.
for xml in $(find * -name "*.xml"); do (cd $(dirname $xml); page=$(basename $xml .xml); base=$(echo $page|sed 's/_[0-9]*$//'); test -f $page.jpg || (echo $page; curl --silent -Lo $page.jpg https://opendigi.ub.uni-tuebingen.de/opendigi/image/$base/$page.jp2/full/full/0/default.jpg)); done
# Extract line texts and images.
gt=$(pwd)/gt; for xml in $(find * -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=$gt/$dir; mkdir -p $outdir; echo $xml; xml=$(basename $xml); page2img --out-dir $outdir --page-version 2019-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
mv page2img.log gt/
```

### Run training

```
mkdir -p data/gt
(
cd data/gt
ln -s ~/src/github/UB-Mannheim/AustrianNewspapers/gt AustrianNewspapers
ln -s ~/src/github/UB-Mannheim/digi-gt/gt digi
ln -s ~/src/github/UB-Mannheim/digitue-gt/gt digitue
ln -s ~/src/github/UB-Mannheim/Fibeln/gt Fibeln
ln -s ~/src/github/UB-Mannheim/GT4HistOCR GT4HistOCR
ln -s ~/src/github/UB-Mannheim/Weisthuemer/gt Weisthuemer
ln -s ~/src/github/UB-Mannheim/hkb-gt/gt HKB
ln -s ~/src/github/impresso/NZZ-black-letter-ground-truth/gt NZZ
ln -s ~/src/github/UB-Mannheim/reichsanzeiger-gt/gt Reichsanzeiger
for f in $(find -L * -name "*.txt" ! -name "*.gt.txt"); do mv -v $f ${f/.txt/.gt.txt}; done
)

/usr/bin/time -p nice make EPOCHS=1 MODEL_NAME=german_print GROUND_TRUTH_DIR=data/gt RATIO_TRAIN=0.99 training 2>&1 | tee -a training.log

for i in $(seq 2 32); do (/usr/bin/time -p nice make EPOCHS=$i MODEL_NAME=german_print GROUND_TRUTH_DIR=data/gt RATIO_TRAIN=0.99 training; cp -av data/german_print/checkpoints/german_print_checkpoint data/german_print/checkpoints/german_print_$i.checkpoint); done 2>&1 | tee -a data/german_print/training.log

for i in $(seq 1 32); do (/usr/bin/time -p nice make EPOCHS=$i MODEL_NAME=german_print2 NET_SPEC="[1,48,0,1Ct3,3,16Mp3,3Lfys64Lfx96Lrx96Lfx384O1c###]" GROUND_TRUTH_DIR=data/gt RATIO_TRAIN=0.99 training; cp -av data/german_print2/checkpoints/german_print2_checkpoint data/german_print2/checkpoints/german_print2_$i.checkpoint); done 2>&1 | tee -a data/german_print2/training.log
```
