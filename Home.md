# Text reuse in Thomas Aquinas
This research project seeks to automatically detect text reuse (verbatim and non-verbatim) in the works of Thomas Aquinas (Latin). 

## Goal of the project
The objective of the project is to run TRACER, a text reuse detection machine, on the corpus of Thomas Aquinas (*Corpus Thomisticum*) and to compare the automatically-detected reuses against the manually-annotated quotations present in the *Index Thomisticus Treebank (ITTB)*. False positives produced by TRACER will be of particular interest as these could contain previously unnoticed text reuse.

## Methodology
1. Data preprocessing (download, cleaning, formatting)
2. Lemmatisation with LemLat 3
3. Text reuse detection with TRACER
4. Manual evaluation of TRACER results against ITTB
5. Formatting ITTB to TRACER gold standard format for automatic evaluation

## Wiki pages
The [Corpus](https://github.com/CIRCSE/text-reuse-aquinas/wiki/Corpus) page of this project contains information about the corpus being prepared for text reuse detection. All texts are taken from openly available collections and transformed into `.txt` files for processing.

The [Text Reuse in Aquinas](https://github.com/CIRCSE/text-reuse-aquinas/wiki/Text-Reuse-in-Aquinas) page contains data taken from the ITTB as well as information about Aquinas' reuse style. 
