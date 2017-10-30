Below are the settings used for text reuse detection tasks with TRACER.

## Task #1
### Corpus 
* SCG.txt
* boethius-deTrinitate.txt
* boethius-PhilosophiaeConsolationis.txt
* vulgata-VT.txt
* vulgata-NT.txt

**TOTAL** = 82,933 rows of text/reuse units

### Linguistic files
* `lemma-mapping.list`: This 3-column file (`lemma-baseform-pos`) lists all lemmas in our texts as lemmatised by LemLat 3. Not all words could be lemmatised. The list of `unknowns` can be accessed [HERE](https://github.com/CIRCSE/text-reuse-aquinas/tree/master/corpus-lemmatised).
* `lemma.syno`, **NO BABELNET LOOK-UP**

### TRACER configuration
* **PREPROCESSING:** `<property name="PREPROCESSING_IMPL" value="eu.etrap.tracer.preprocessing.WordLevelPreprocessingImpl" />`
   * `<property name="boolLemmatisation" value="true" />`
   * `<property name="boolReplaceSynonyms" value="true" />`
   * `<property name="boolReplaceStringSimilarWords" value="false" />`
   * `<property name="boolRemoveDiachritics" value="false" />`
   * `<property name="boolMakeAllLowerCase" value="true" />`
   * `<property name="boolReplaceWordByWordLength" value="false" />`
* **FEATURING:** `<property name="TRAINING_IMPL" value="eu.etrap.tracer.featuring.semantic.WordBasedTrainingImpl"/>`
* **LINKING (NO MW):** `<property name="LINKING_IMPL" value="eu.etrap.tracer.linking.InterCorpusLinkingImpl"/>`
  * `<property name="intWorkNumbering" value="1000000" />`
* **SELECTION:** `<property name="SELECTION_IMPL" value="eu.etrap.tracer.selection.localglobal.LocalMaxFeatureFrequencySelectorImpl"/>`
  * `<property name="dblFeatureDensity" value="0.8" />`
* **SCORING:** `<property name="SCORING_IMPL" value="eu.etrap.tracer.scoring.feature.selected.symmetric.SelectedFeatureResemblanceSimilarityImpl"/>`
  * `<property name="dblScoringThreshold" value="0.5" />`

### Results

