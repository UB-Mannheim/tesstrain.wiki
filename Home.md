Welcome to the UB-Mannheim tesstrain wiki!

## How to train german_print

### AustrianNewspapers

```
for xml in $(find data/* -name "*.xml"); do (dir=$(dirname $xml); cd $dir; outdir=../../../gt/$dir; mkdir -p $outdir; xml=$(basename $xml); echo $xml; page2img --out-dir $outdir --page-version 2013-07-15 --text --verbose $xml); done 2>&1 | tee page2img.log
```

### Run training

```
mkdir -p data/gt
ln -s ~/src/github/UB-Mannheim/AustrianNewspapers/gt data/gt/AustrianNewspapers
/usr/bin/time -p nice make EPOCHS=1 MODEL_NAME=german_print GROUND_TRUTH_DIR=data/gt RATIO_TRAIN=0.99 training 2>&1 | tee -a training.log
```
