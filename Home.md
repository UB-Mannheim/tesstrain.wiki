Welcome to the UB-Mannheim tesstrain wiki!

## How to train german_print

The model _german_print_ is an effort to get a generic model for printed Latin text with a focus on German, but also usable for Latin and Western European languages. "Generic" means that the model is not limited to a certain period of prints. It was trained with material ranging from early prints (15th century) until a few modern prints (20th century). Because of that training material, it still works better for historic texts than for modern ones.

Results of the trainings are available [online](https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/tesseract/german_print/).
Run the following command to get the latest model (trained with 20 epochs):
```
curl -o german_print.traineddata https://ub-backup.bib.uni-mannheim.de/~stweil/tesstrain/tesseract/german_print/20240103/tessdata_fast/german_print_20.traineddata
```

### Install required software

#### Install page2img

```
mkdir -p ~/src/github/OCR-D
git clone https://github.com/stweil/format-converters.git ~/src/github/OCR-D/format-converters
cd ~/src/github/OCR-D/format-converters
python3 -m venv ~/venv
source ~/venv/bin/activate
pip install -U pip -r requirements.txt
ln -s $PWD/page2img.py $VIRTUAL_ENV/bin/page2img
```

#### Install tesstrain

```
mkdir -p ~/src/github/tesseract-ocr
git clone https://github.com/tesseract-ocr/tesstrain.git ~/src/github/tesseract-ocr/tesstrain
cd ~/src/github/tesseract-ocr/tesstrain
```

### Prepare training data

Tesseract training requires images and transcriptions of text lines.
So typically for each text line there exist two files, for example demoline.png (image) and demoline.gt.txt (transcription).
This is what we call a "ground truth pair".

Ideally, the line images and the line transcriptions are perfect.
In reality line images can contain more than a single line, rotated text, only parts of the expected text, a different text or no text at all.
The line transcriptions can contain transcription errors or text which does not match the transcription guidelines.
Here we use training data were such issues were already reduced in many iterations, and that improvement process is still going on.

Most data sets don't include ground truth pairs directly, but PAGE XML files with transcriptions for whole pages.
Together with the page images (which have to be downloaded), the ground truth pairs for the textlines can be extracted.
We use `page2img` from an enhanced version of the OCR-D format-converters to do this.
Get that Python3 script from https://github.com/stweil/format-converters.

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
# Install data set.
mkdir -p ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/AustrianNewspapers.git ~/src/github/UB-Mannheim/AustrianNewspapers
cd ~/src/github/UB-Mannheim/AustrianNewspapers
# There is no need to download any images because they are already part of this data set.
# Create line images and line transcriptions.
mkdir -p gt; for xml in $(find data/* -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir; mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

#### Charlottenburger Amtsschrifttum

Note: This data set still needs fixes to be qualified for training.

Note: The image download from digital.zlb.de is protected by Anubis. It takes much time.

```
# Install data set.
mkdir -p ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/charlottenburger-amtsschrifttum.git ~/src/github/UB-Mannheim/charlottenburger-amtsschrifttum
cd ~/src/github/UB-Mannheim/charlottenburger-amtsschrifttum
# Download page images and move them to the right places.
data/download_images.sh
mv data/*.png data/Paragraphsigns/GT-PAGE/
mv data/*.tif data/Marksymbols_without_tables/GT-PAGE/
# Create line images and line transcriptions.
mkdir -p gt; for xml in $(find data/Marksymbols_without_tables/GT-PAGE data/Paragraphsigns/GT-PAGE -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir; mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

#### Fibeln

```
# Install data set.
mkdir -p ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/Fibeln.git ~/src/github/UB-Mannheim/Fibeln
cd ~/src/github/UB-Mannheim/Fibeln
# Download page images.
./get_images.sh
# Create line images and line transcriptions.
mkdir -p gt; for xml in $(find PPN* -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir; mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

#### GT4HistOCR

```
# Install data set. This includes line images and line transcriptions.
mkdir -p ~/src/code
git clone https://code.bib.uni-mannheim.de/ocr-d/GT4HistOCR.git ~/src/code/GT4HistOCR
```

#### HKB

```
# Install data set.
mkdir -p ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/hkb-gt.git ~/src/github/UB-Mannheim/hkb-gt
cd ~/src/github/UB-Mannheim/hkb-gt
# Download page images.
(cd data; ./download_images_to_page.sh)
# Create line images and line transcriptions.
mkdir -p gt; for xml in $(find data/GT-PAGE -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir; mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

#### NZZ

```
# Install data set. This includes the page images.
mkdir -p ~/src/github/impresso
git clone https://github.com/UB-Mannheim/NZZ-black-letter-ground-truth.git ~/src/github/impresso/NZZ-black-letter-ground-truth
cd ~/src/github/impresso/NZZ-black-letter-ground-truth
# Create line images and line transcriptions.
mkdir -p gt; for xml in $(find data/NZZ/GT-PAGE -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir; mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

#### Reichsanzeiger

```
# Install data set.
mkdir -p ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/reichsanzeiger-gt.git ~/src/github/UB-Mannheim/reichsanzeiger-gt
cd ~/src/github/UB-Mannheim/reichsanzeiger-gt
# Download page images.
(cd data; ./download_images.sh; mv images/*.jpg reichsanzeiger-1820-1939/GT-PAGE/; rmdir images)
# Create line images and line transcriptions.
mkdir -p gt; for xml in $(find data/reichsanzeiger-1820-1939/GT-PAGE -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir/$(basename $xml .xml); mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

#### Weisthuemer

```
# Install data set.
mkdir -p ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/Weisthuemer.git ~/src/github/UB-Mannheim/Weisthuemer
cd ~/src/github/UB-Mannheim/Weisthuemer
# Download page images.
./get_images
# Create line images and line transcriptions.
mkdir -p gt; for xml in $(find Transcription -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir/$(basename $xml .xml); mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

#### dach-gt

```
# Install data set.
mkdir -p ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/dach-gt.git ~/src/github/UB-Mannheim/dach-gt
cd ~/src/github/UB-Mannheim/dach-gt
# Download page images.
./get_images.sh
# Create line images and line transcriptions.
mkdir -p gt; for xml in $(find data/DE-1/ppn* data/DE-12/urn_nbn_de_*/GT-PAGE data/DE-17/urn_nbn_de_* -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir/$(basename $xml .xml); mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

#### digi-gt

```
# Install data set.
mkdir -p ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/digi-gt.git ~/src/github/UB-Mannheim/digi-gt
cd ~/src/github/UB-Mannheim/digi-gt
# Download page images.
for xml in $(find PPN* -name "*.xml"|sort); do (cd $(dirname $xml); page=$(basename $xml .xml); ppn=$(echo $page|sed "s/_.*//"); test -f $page.jpg || wget https://digi.bib.uni-mannheim.de/fileadmin/digi/$ppn/default/$page.jpg); done
# Create line images and line transcriptions.
mkdir -p gt; for xml in $(find PPN* -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir; mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

#### digitue-gt

```
mkdir -p ~/src/github/UB-Mannheim
git clone https://github.com/UB-Mannheim/digitue-gt.git ~/src/github/UB-Mannheim/digitue-gt
cd ~/src/github/UB-Mannheim/digitue-gt
# Get images.
for xml in $(find Theo Tue VD18 -name "*.xml"); do (cd $(dirname $xml); page=$(basename $xml .xml); base=$(echo $page|sed 's/_[0-9]*$//'); test -f $page.jpg || (echo $page; curl --silent -Lo $page.jpg https://opendigi.ub.uni-tuebingen.de/opendigi/image/$base/$page.jp2/full/full/0/default.jpg)); done
# Extract line texts and images.
mkdir -p gt; for xml in $(find Theo Tue VD18 -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir; mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

#### ubtue

```
mkdir -p ~/src/github/ubtue
git clone https://github.com/UB-Mannheim/gt-fraktur.git ~/src/github/ubtue/gt-fraktur
cd ~/src/github/ubtue/gt-fraktur
# Get images.
./get_images.sh
# Extract line texts and images.
mkdir -p gt; for xml in $(find */*/page -name "*.xml"|sort); do dir=$(dirname $xml); outdir=gt/$dir; mkdir -p $outdir; echo $xml; page2img --out-dir $outdir --text --verbose $xml; done 2>&1 | tee gt/page2img.log
```

### Run training

```
cd ~/src/github/tesseract-ocr/tesstrain
mkdir -p data/gt
(
cd data/gt
ln -s ~/src/github/UB-Mannheim/AustrianNewspapers/gt AustrianNewspapers
# ln -s ~/src/github/UB-Mannheim/charlottenburger-amtsschrifttum/gt CharlottenburgerAmtsschrifttum
ln -s ~/src/github/UB-Mannheim/dach-gt/gt DACH
ln -s ~/src/github/UB-Mannheim/digi-gt/gt Digi
ln -s ~/src/github/UB-Mannheim/digitue-gt/gt DigiTue
ln -s ~/src/github/ubtue/gt-fraktur/gt UBTue
ln -s ~/src/github/UB-Mannheim/Fibeln/gt Fibeln
ln -s ~/src/code/GT4HistOCR GT4HistOCR
ln -s ~/src/github/UB-Mannheim/hkb-gt/gt HKB
ln -s ~/src/github/impresso/NZZ-black-letter-ground-truth/gt NZZ
ln -s ~/src/github/UB-Mannheim/reichsanzeiger-gt/gt Reichsanzeiger
ln -s ~/src/github/UB-Mannheim/Weisthuemer/gt Weisthuemer

# Tesseract expects *.gt.txt, so fix the names of the line transcriptions.
for f in $(find -L * -name "*.txt" ! -name "*.gt.txt"); do mv -v $f ${f/.txt/.gt.txt}; done

# Count lines.
total=0; for dir in *; do count=$(find -L $dir -name "*.txt"|wc -l|sed s'/^ *//'); echo "$dir $count"; total=$(expr $total + $count); done; echo "total $total"
)

/usr/bin/time -p nice make EPOCHS=1 MODEL_NAME=german_print GROUND_TRUTH_DIR=data/gt RATIO_TRAIN=0.99 training 2>&1 | tee -a training.log

for i in $(seq 2 32); do (/usr/bin/time -p nice make EPOCHS=$i MODEL_NAME=german_print GROUND_TRUTH_DIR=data/gt RATIO_TRAIN=0.99 training; cp -av data/german_print/checkpoints/german_print_checkpoint data/german_print/checkpoints/german_print_$i.checkpoint); done 2>&1 | tee -a data/german_print/training.log

for i in $(seq 1 32); do (/usr/bin/time -p nice make EPOCHS=$i MODEL_NAME=german_print2 NET_SPEC="[1,48,0,1Ct3,3,16Mp3,3Lfys64Lfx96Lrx96Lfx384O1c###]" GROUND_TRUTH_DIR=data/gt RATIO_TRAIN=0.99 training; cp -av data/german_print2/checkpoints/german_print2_checkpoint data/german_print2/checkpoints/german_print2_$i.checkpoint); done 2>&1 | tee -a data/german_print2/training.log
```

### Compare ground truth with OCR results

Run Tesseract with a selected model on all ground truth lines and compare the OCR result with the ground truth text.

```
MODEL=ubma/german_print_0.877
(
cd data/gt
for d in *; do for gt in $(find -L $d -name "*.gt.txt"); do ocr=$(tesseract ${gt/gt.txt/}*png - --psm 13 -l $MODEL); gt_text=$(cat $gt); test "$ocr" = "$gt_text" || (echo; echo "$gt"; echo "$ocr"; echo "$gt_text") done; done 2>&1 | tee errors
)
```

The resulting file `errors` can be used to find certain kinds of ground truth errors.
The following code was used to detect wrong transcriptions in GT4HistOCR.

```
#!/usr/bin/env python3

f = open('errors')
while True:
    dummy = f.readline()
    filename = f.readline()
    ocr = f.readline().split()
    gt = f.readline().split()
    if len(gt) == 0:
        break
    if len(ocr) == len(gt):
        diffs = 0
        for i in range(0, len(ocr)):
            if ocr[i] != gt[i]:
                diffs += 1
                ocr_word = ocr[i]
                gt_word = gt[i]
        if diffs == 1 and len(ocr_word) + 3 < len(gt_word):
            print(f'{ocr_word=}, {gt_word=}')
```
