Shubham Chatterjee and Laura Dietz. 2021. [Entity Retrieval Using Fine-Grained Entity Aspects](https://www.cs.unh.edu/~sc1242/publications/pdf/sigir2021.pdf). In [_Proceedings of the 44th International ACM SIGIR Conference on Research and Development in Information Retrieval (SIGIR ’21)_](https://dl.acm.org/doi/proceedings/10.1145/3404835).

This is an online appendix for the paper. This page contains:
- Instructions on how to execute the code. 
- Links to datasets used and additional resources developed for this paper.

Shield: [![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

All data associated with this work is licensed and released under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa]. The TREC Complex Answer Retrieval and entity aspect linking datasets have their individual licenses. For details, check the respective web pages.

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg

## 1. Downloads
### 1.1. Publicly available datasets
We use two datasets in this work:

| Dataset | Paper | Link | Resources Used |
|:--------|:------|:-----|:-------------|
| TREC Complex Answer Retrieval (CAR) | [Paper](https://trec.nist.gov/pubs/trec26/papers/Overview-CAR.pdf)|[Data Release](http://trec-car.cs.unh.edu/datareleases/) | BenchmarkY1-Train and BenchmarkY2-Test |
| Entity Aspect Linking | [Paper](https://dl.acm.org/doi/pdf/10.1145/3340531.3412875?casa_token=bNgvzT92kXEAAAAA:2Tb4gn9b8H_yR7SMvrj5z1b69PBAqqM1O3WzyDKxvNG7FlFMx4MGPhVtn0osP7cg3z2LaCKx9js) |[Data Release](https://www.cs.unh.edu/~dietz/eal-dataset-2020/) | Aspect Catalog |

### 1.2. Resources released with this work
#### 1.2.1. Pre-Built Lucene Indexes
You can download the Lucene indexes used in this work below. These indexes were built using Lucene v8.7.0. Alternatively, you could also create your own indexes using the data (see below). 
| Resource  | Size  | Link | Checksum |
|:----------|:------|:-----|:---------|
| Aspect Linked CAR Corpus Index  |  15.1G | [[OneDrive]](https://universitysystemnh-my.sharepoint.com/:u:/r/personal/sc1242_usnh_edu/Documents/SIGIR2021-Short-Entity-Ranking/aspect-linked-corpus.lucene.tar.gz?csf=1&web=1&e=iASlYt) | `9e7f4168c90c22e48fe0ceac01dc661f`
| Aspect Catalog Index  |  11.8G | [[OneDrive]](https://universitysystemnh-my.sharepoint.com/:u:/r/personal/sc1242_usnh_edu/Documents/SIGIR2021-Short-Entity-Ranking/aspect-catalog.lucene.tar.gz?csf=1&web=1&e=AgqJXv) | `21e820b45cfaf04d7880b9243587efe5`
| Entity Index  |  7.15G | [[OneDrive]](https://universitysystemnh-my.sharepoint.com/:u:/r/personal/sc1242_usnh_edu/Documents/SIGIR2021-Short-Entity-Ranking/entity.lucene.tar.gz?csf=1&web=1&e=mNnkbt) | `a9c12018c6a1e4552fff0c5469140431`
| Page Index  |  12.5G | [[OneDrive]](https://universitysystemnh-my.sharepoint.com/:u:/r/personal/sc1242_usnh_edu/Documents/SIGIR2021-Short-Entity-Ranking/page.lucene.tar.gz?csf=1&web=1&e=UnVXKm) | `080e3a9032e34795b45c0e6a32ed3a8f`
| Section Index  |  16.4G | [[OneDrive]](https://universitysystemnh-my.sharepoint.com/:u:/r/personal/sc1242_usnh_edu/Documents/SIGIR2021-Short-Entity-Ranking/section.lucene.tar.gz?csf=1&web=1&e=Gq6uE8) | `711809c308fa2314aa34da77f8a8d938`
| Paragraph Index  |  12.6G | [[OneDrive]](https://universitysystemnh-my.sharepoint.com/:u:/r/personal/sc1242_usnh_edu/Documents/SIGIR2021-Short-Entity-Ranking/paragraph.lucene.tar.gz?csf=1&web=1&e=oihVkX) | `c241e6f0e490bfd598ea3cb1883e56ea`

#### 1.2.2. Others

| Resource  | Size  | Link | Checksum |
|:----------|:------|:-----|:---------|
| Aspect Linked CAR Corpus  |  8.3G | [[Webpage]](https://www.cs.unh.edu/~dietz/eal-linked-wiki-paragraphs-v0.9/)  | --
| Our features and Other Data  |  1.37G | [[OneDrive]](https://universitysystemnh-my.sharepoint.com/:u:/r/personal/sc1242_usnh_edu/Documents/SIGIR2021-Short-Entity-Ranking/sigir2021-entity-ranking.tar.gz?csf=1&web=1&e=dt9epT) | `274bec7e0b9e8070de317f3990f9ae1b`

## 2. Necessary Installations

**Coding.** The code is partially in Java and partially in Python. Hence, you would also need both Java and Python installed on your system. The code has been tested using **Java openJDK 13** and **Python 3.7**. 

**Libraries.** To run the code, the following libraries need to be installed:
1. **TREC CAR Tools.** The TREC CAR data can be read using the official `trec-car-tools`. The python code for creating QueryId/EntityId to QueryName/EntityName mappings requires `trec-car-tools` to read the TREC CAR data. It can be installed via pip as follows: `pip install trec-car-tools`. For more information, [read the documentation](https://trec-car-tools.readthedocs.io/en/latest/), and [see the Github repository](https://github.com/TREMA-UNH/trec-car-tools).
2. **TagMe Entity Linker.** We use the TagMe entity linker to entity link the queries. It can be installed via pip as follows: `pip install tagme`. For more details, [read the documentation](https://pypi.org/project/tagme/), [see the demo](https://tagme.d4science.org/tagme/), and [read the paper](https://dl.acm.org/doi/pdf/10.1145/1871437.1871689?casa_token=dUr_eu7goxQAAAAA%3A5dwXjRtjVbwFHfVfaGc3o56VqiqHbdNGQGHthth1KoQYUxmH1uF_VPUaw2H_IFfoZX-FdlkqgKk).
3. **BERT-As-A-Service.** We use `bert-as-service` to obtain embeddings of entities using BERT. For installation instructions, [read the documentation](https://bert-as-service.readthedocs.io/en/latest/index.html).

**Install Java Code.** To install the java code, you need Maven. We tested the code using Maven v3.6.3. 
- Clone this repository using `git clone`. 
- Inside the repository, there are two folders: java (containing the java code) and python (containing the python code). From the java directory, run the following command: `mvn clean install`. This should create a jar file called `SIGIR2021-Short-Final-Code-Release-1.0-SNAPSHOT-jar-with-dependencies.jar` inside `java/target`.

The python scripts have a help function which may be called using the `--help` option with then script. For example, `python bert_entity_rerank.py --help`.

## 3. :exclamation: **Data leakage for TREC CAR**

In the construction of the CAR `AllButBenchmark` dataset, the organizers utilized several metadata fields, one of which was `inlinks` (links from other Wikipedia pages to the current page). The ground truth for each query was created by incorporating all entity links from the corresponding article. Consequently, all true entities possess an `inlink` from the query entity.

However, the `page` index we used only contained full text and lacked meta fields. This led to a conundrum when calculating the entity expansion (such as ECM, ECM-RM, ECM-Psg), where we relied on inlinks from the entity index. One of the complications arose from the fact that we couldn't exclude all query entities from inlinks because any page could potentially serve as a query. For instance, a page titled "Large Train" could be a valid query.

To overcome these challenges, we implemented a solution referred to as "killed" runs. The essence of this solution lies in the careful construction of an expansion distribution over entities, where we always filter out the query entity - in other words, any entity that has the same ID as the query entity. This methodology involves developing versions of the entity link expansion similar to RM3 (where you divide by the total number of entity mentions).

In addition, we experimented with an NER `PageViaSection` approach. This method deploys section path queries for each section, following which, it aggregates all rankings via either Reciprocal Rank (RecipRank) or Rank Score Normalization, as used in RM3. In the latter case, the scores are represented as a renormalized multinomial distribution.

## 4. :exclamation: **New results/data for BERT-ER on TREC CAR**

Following the identification of the data leakage described above, we re-ran our code using new runs on TREC CAR. You can find the new runs, data, models, etc. for the CAR dataset below.

| Resource | Comments |
|:--------|:-------------|
| [CAR](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/EW9WJ_NvxZ1Kvj3hQ738TVYBno8FOGc17xRomEUoc9rwDQ?e=dzsWbY) | New data, runs, and trained models for TREC CAR dataset.|

## 5. Create The Initial Resources
Before running the code to produce the runs files (features), we need several resources such as an index of all paragraphs in the TREC CAR corpus, index of all aspects in the aspect catalog, etc. Below, we show how to create these resources. 

### 5.1. Create a Lucene Index of Aspect-linked CAR Corpus
Download the aspect-linked TREC CAR corpus from the link above. An index of this corpus can be created as follows:
```java
java -jar SIGIR2021-Short-Final-Code-Release-1.0-SNAPSHOT-jar-with-dependencies.jar index-corpus $path_to_corpus_dir $index
```
The index created above contains the following information: 
- `Id`: ParagraphIds of the paragraphs.
- `Text`: Text of the paragraphs.
- `Entities`: JSON-encoded strings representing entities in a paragraph. A JSON-string contains the following information: the anchor text of the entity link (`mention`), the id of the Wikipedia page pointed to by the entity link (`linkPageId`), the name of the Wikipedia page pointed to by the entity link (`linkPageName`), and the aspect of the entity in the paragraph (`aspect`).

The index is created using Lucene. We use Lucene v8.7.0 in this work.

**Reading the TREC CAR aspect linked corpus in Java.** The TREC CAR data can be read using the official `trec-car-tools` available [here](https://github.com/TREMA-UNH/trec-car-tools). Below is a code snippet in Java to read the aspect-linked corpus. For the corresponding Python code, see the documentation of `trec-car-tools`. 

```java
 BufferedInputStream bis = new BufferedInputStream(new FileInputStream(filePath));
 for(Data.Paragraph paragraph : DeserializeData.iterableParagraphs(bis)) {
 
     // Get the entities in the paragraph
     List<String> entityList = getEntities(paragraph);
     
     // Do something else
 }
```

```java
 /**
   * Method to return all entities in a paragraph.
   * @param paragraph Represents a Wikipedia paragraph with entity links preserved.
   * @return List of entities in the paragraph 
   */
   List<String> getEntities(@NotNull Data.Paragraph paragraph) {
        List<String> entityList = new ArrayList<>();
        
        // Iterate over the body of the paragraph
        for (Data.ParaBody body : paragraph.getBodies()) {
        
            // If you found a link
            if (body instanceof Data.ParaLink) {
                Data.ParaLink paraLink = (Data.ParaLink) body;
                
                // Get the linked section, that is, entity aspect
                String linkSection = paraLink.getLinkSection();
                
                // Get the anchor text of the link
                String anchorText = paraLink.getAnchorText();
                
                // Get the Id of the Wikipedia page
                String pageId = paraLink.getPageId();
                
                // Get the title of the Wikipedia page
                String pageName = paraLink.getPage();
                
                // We put everything into a JSON Object
                JSONObject entity = new JSONObject();
                entity.put("mention", anchorText);
                entity.put("linkPageId", pageId);
                entity.put("linkPageName", pageName);
                entity.put("aspect", linkSection);
                entityList.add(entity.toJSONString());
            }
        }
        return entityList;
    }
```

### 5.2. Create a Lucene Index of the Aspect Catalog
The aspect catalog can be found in the EAL dataset (link above). An index of this catalog can be created as follows:
```
java -jar SIGIR2021-Short-Final-Code-Release-1.0-SNAPSHOT-jar-with-dependencies.jar index-catalog $path_to_catalog_dir $index
```
The index created above contains the following information: 
- `Id`: AspectIds of the aspects.
- `Name`: Plain string representation of the aspect name.
- `Text`: Text of the aspect, i.e., the text from the section on the Wikipedia page of the linked entity.
- `Entities`: JSON-encoded strings representing entities in the aspect. 

### 5.3. Create a TSV File of Mappings 
1. Mapping from QueryIds to QueryNames
```
python3 create_query_id_to_name_mapping.py --outlines $outlines_file --output $output_file --query-model $query_model
```
- `outlines_file`: Available with the TREC CAR dataset. We need to use the outlines file corresponding to the benchmark we are using. For example, for **BenchmarkY1-Train**, the outlines file to be used is **train.pages.cbor-outlines.cbor**. 
- `query_model`: Should be either `title` (for page-level queries) or `section` (for section-level queries). 

2. Mapping from EntityIds to EntityNames
```
python3 create_entity_id_to_name_mapping.py --corpus $paragraph_cbor --save $output_file 
```
- `paragraph_cbor`: `paragraphCorpus` available with the TREC CAR dataset. 

3. Mapping from AspectIds to EntityIds
```
python3 create_aspect_id_to_entity_mapping.py --corpus-dir $corpus_dir --save $output_file 
```
- `corpus_dir`: The directory containing the aspect-linked CAR corpus.

**Note.** The above scripts write the output in a TSV format, hence the file names should end with `.tsv`. 

**Reading TSV files.** TSV files can be read easily using `pandas` in Python as follows: `pandas.read_csv('myfile.tsv', sep='\t')`. Below, we provide a code snippet to read TSV files into a Python `dict`. 
```python
def read_tsv(file: str) -> Dict[str, str]:
    res = {}
    with open(file, 'r') as f:
        for line in f:
            parts = line.split('\t')
            key = parts[0]
            value = parts[1]
            res[key] = value
    return res
```
Analogously, `read_tsv` may also be written in another language such as Java.

### 5.4. Create a TSV File of Query Annotations
The baselines _Wiki2Vec-ReRank_ and _BERT-ReRank_ in the paper need entity link annotations for the queries. We use TagMe entity linker for this purpose.
```
python3 create_query_annotations.py --queries $queries_file --save $output_file
```
- `queries_file`: The QueryId to QueryName mapping file created above. 
- `output_file`: A `.tsv` file.

**Annotation.** The TSV file contains a JSON-encoded string for each query. The JSON string is a list of key-value pairs representing information about each entity in the query. The following information about each entity is available:
- `begin`: Starting character offset where the entity is found (included).
- `end`: Ending character offset where the entity is found (excluded).
- `entity_id`: Id of the entity in Wikipedia (not the same as CAR entity-ids).
- `entity_name`: Title of the Wikipedia page of the entity.
- `score`: Annotation accuracy.
- `mention`: Anchor text of the entity mentioned in the query.

The entity annotation can be loaded using Python's `json` module: `json.loads(annotation)`. 

### 5.5. Create an entity support passage run file
```
java -jar SIGIR2021-Short-Final-Code-Release-1.0-SNAPSHOT-jar-with-dependencies.jar make-support-psg-run $index $passage_run $entity_run $output_dir $parallel
```
- `index`: Index of CAR paragraphs (created above).
- `passage run`: Paragraph run file in TREC format.
- `entity run`: Entity run file in TREC format.
- `output_dir`: Directory where output run file will be written.
- `parallel`: Whether to run the code in parallel. Use `-Djava.util.concurrent.ForkJoinPool.common.parallelism=N` to set the number of threads.

## 6. Create the run files
In this work, we create several run files and use them as features in a Learning-To-Rank framework  (see below). Below, we show how to create the run files used in this work.
### 6.1. Baselines
1. **Wiki2Vec-ReRank.** Re-implementation of the entity ranking method from [Gerritse et al., 2020](https://arxiv.org/abs/2005.02843). 
```
python3 wiki2vec-rerank.py --run $run --annotations $query_annotations --wiki2vec $wiki2vec_embeddings --entity-id-to-name $entity_id_to_name_file --top-k $K --save $output_file
```
- `run`: TREC CAR entity run file to re-rank.
- `query_annotations`: Queries annotated using TagMe
- `wiki2vec_embeddings`: Embeddings of entities obtained using Wikipedia2Vec. We use the Wikipedia2Vec entity embeddings with graph components made available by Gerritse et al. [here](https://github.com/informagi/GEEER). For more information on Wikipedia2Vec, [read the paper](https://aclanthology.org/2020.emnlp-demos.4.pdf) and [read the documentation](https://wikipedia2vec.github.io/wikipedia2vec/).
- `entity_id_to_name_file`: File containing mappings from EntityIds to EntityNames.
- `K`: To-K entities to rerank.
- `output_file`: Re-ranked run file.

2. **BERT-ReRank.** Entity re-ranking using [`bert-as-service`](https://github.com/hanxiao/bert-as-service).
```
python3 wiki2vec-rerank.py --run $run --annotations $query_annotations --aggr-method $aggregation_method --entity-id-to-name $entity_id_to_name_file --top-k $K --save $output_file
```
- `aggregation_method`: Aggregation method for entities. Can be either `mean` or `sum`. In this work, we use `mean`. 

3. **CatalogRetrieval.** 
```
java -jar SIGIR2021-Short-Final-Code-Release-1.0-SNAPSHOT-jar-with-dependencies.jar catalog-ret $catalog_index $query_id_to_name_file $save_dir $aspect_to_entity_file $top_k
```
- `catalog_index`: Path to the catalog index.
- `query_id_to_name_file`: File containing mappings from QueryIds to QueryNames.
- `save_dir`: Directory where the run file would be saved.
- `aspect_to_entity_file`: File containing mapping from EntityAspectIs to EntityId (Section [3.3](https://github.com/shubham526/SIGIR2021-Entity-Retrieval/wiki/Entity-Retrieval-Using-Fine-Grained-Entity-Aspects#33-create-a-tsv-file-of-mappings-from-queryidsentityidsaspectids-to-querynamesentitynamesentityids)).
- `top_k`: Top-K aspects for each query.

### 6.2. Aspect Features
1. **Aspect Retrieval + Aspect Link PRF.** This is a combination of AspectRetrieval and AspectLinkPRF where aspects retrieved with the query are filtered using the candidate set.
```
java -jar SIGIR2021-Short-Final-Code-Release-1.0-SNAPSHOT-jar-with-dependencies.jar aspect-ret-aspect-link-prf $paragraph_index $passage_ranking $output_dir $K
```
- `paragraph_index`: Index of TREC CAR paragraphs.
- `passage_ranking`: Candidate passage ranking. May be either a normal ranking such as one obtained using BM25, Language Models, etc., or a passage ranking derived from a support passage ranking.
- `output_dir`: Directory where run file would be written.
-`K`: Top-K passage to use.

**Deriving a passage ranking from a support passage ranking.** We can derive a passage ranking from a support passage ranking (see above) by marginalizing over the entities in the support passage ranking. 
```
java -jar SIGIR2021-Short-Final-Code-Release-1.0-SNAPSHOT-jar-with-dependencies.jar marginalize $support_passage_ranking $candidate_passage_ranking $output_run
```
- `support_passage_ranking`: A support passage ranking (Section [3.5](https://github.com/shubham526/SIGIR2021-Entity-Retrieval/wiki/Entity-Retrieval-Using-Fine-Grained-Entity-Aspects/_edit#35-create-an-entity-support-passage-run-file)).
- `candidate_passage_ranking`: The support passage ranking method uses a candidate set of query-relevant passages. If we cannot find passages for a query from the support passage ranking, we use these candidate passages instead.
-`output_run`: The output run file.

2. **Aspect Retrieval Query Expansion.** This is the implementation of AspectRetrieval where the aspects from the top-K passages in the candidate set are ranked using query expansion.
```
java -jar SIGIR2021-Short-Final-Code-Release-1.0-SNAPSHOT-jar-with-dependencies.jar aspect-ret-qe $paragraph_index $catalog_index $passage_ranking $output_dir $stop_words_file $query_id_to_name_file $omit_query_terms $take_k_terms $take_k_docs $analyzer $similarity
```
- `paragraph_index`: Index of TREC CAR paragraphs (Section [3.1](https://github.com/shubham526/SIGIR2021-Entity-Retrieval/wiki/Entity-Retrieval-Using-Fine-Grained-Entity-Aspects/_edit#31-create-lucene-index-of-aspect-linked-trec-car-corpus)).
- `catalog_index`: Index of aspects (Section [3.2](https://github.com/shubham526/SIGIR2021-Entity-Retrieval/wiki/Entity-Retrieval-Using-Fine-Grained-Entity-Aspects/_edit#32-create-a-lucene-index-of-the-aspect-catalog)).
- `passage_ranking`: Candidate passage ranking.
- `output_dir`: Directory where run file would be written.
- `stop_words_file`: File containing a list of stop words. We provide this with our downloads.
- `query_id_to_name_file`: File containing mapping from QueryIds to QueryNames (Section [3.3](https://github.com/shubham526/SIGIR2021-Entity-Retrieval/wiki/Entity-Retrieval-Using-Fine-Grained-Entity-Aspects#33-create-a-tsv-file-of-mappings-from-queryidsentityidsaspectids-to-querynamesentitynamesentityids)).
- `omit_query_terms`: Whether or not to include query terms for expansion. Possible values: _"yes"_ (corresponds to an RM1-style QE) or _"no"_ (corresponds to an RM3-style QE). 
- `take_k_terms`: Number of expansion terms to use. We use 100.
- `take_k_docs`: Number of expansion passages to use. We use 50.
- `analyzer`: Type of Lucene analyzer to use. Possible values:  _"std"_ ([Standard Analyzer](https://lucene.apache.org/core/8_7_0/core/index.html)) or _"eng"_ ([English Analyzer](https://lucene.apache.org/core/8_1_1/analyzers-common/org/apache/lucene/analysis/en/EnglishAnalyzer.html)). We use "eng". 
- `similarity`: Similarity to use for retrieval. Possible values: _"bm25"_(BM25 Similarity), _"lmjm"_(Language Models with Jelinek-Mercer Smoothing), or _"lmds"_ (Language Models with Dirichlet Smoothing). We use all three and create different run files. Each run file is then used as a feature. 

3. **Support Passage Query Expansion.**
```
java -jar SIGIR2021-Short-Final-Code-Release-1.0-SNAPSHOT-jar-with-dependencies.jar support-psg-qe $paragraph_index $catalog_index $support_passage_ranking $output_dir $stop_words_file $query_id_to_name_file $omit_query_terms $take_k_terms $analyzer $similarity
```
The arguments have the same meaning as those described in (2) above. 

4. **Support Passage Aspect Link PRF.** 
```
java -jar SIGIR2021-Short-Final-Code-Release-1.0-SNAPSHOT-jar-with-dependencies.jar support-psg-aspect-link-prf $paragraph_index $support_passage_ranking $output_dir 
```

### 6.3. Entity Features
we use a Wikipedia dump from 2016 (_unprocessedAllButBenchmark v2.1_), and a corpus of English Wikipedia paragraphs (_paragraphCorpus_) provided with the CAR dataset to create a search index representing each of the following:
- `Page`: Full-text of the Wikipedia page, including the title, headings, and paragraphs. 
- `Entity`: Knowledge Graph representation of all entities, including the name of the entity and the lead text of the entity's Wikipedia page. 
- `Section`: Top-level sections of a Wikipedia page, including the page title, section heading, and content, which includes the full-text of the section, and the entity links therein. 
- `Paragraph`: Paragraphs from the corpus with full-text and entity links. 
Using a query and each index above, we produce entity rankings using the following retrieval models: (1) BM25, and (2) Query Likelihood with Dirichlet Smoothing ($\mu=1500$), both with and without RM3-style query expansion. 

**Code.** The code for creating the entity features can be found in the Github repository [`trec-car-methods`](https://github.com/shubham526/trec-car-methods). Clone this repository using `git clone`, then build the code using `mvn clean install`. 

**Create indexes.** The repository contains a bash script called `index.sh`. Change the values in the script to correctly point to the resources on your system. Then execute the script as follows: `./index.sh`. This should create the four index representations above. 

**Create run files.** The repository contains a bash script called `query_car.sh`. Change the values in the script to correctly point to the resources on your system. Then execute the script as follows: `./query_car.sh page` for page-level runs and `./query_car.sh section` for section-level runs. 

## 7. Learning-to-rank and ENT-Rank
- We perform our learning-to-rank experiments using the toolkit `ranklips`. Read about it [here](https://www.cs.unh.edu/~dietz/rank-lips/).
- We use an easy-to-use ranklips version of [ENT-Rank](https://www.cs.unh.edu/~dietz/appendix/ent-rank/) called `ent-ranklips`. Read about it [here](https://www.cs.unh.edu/~dietz/ent-rank-lips/). 

## Acknowledgement
This material is based upon work supported by the National Science Foundation under Grant No. 1846017. Any opinions, findings, and conclusions, or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the National Science Foundation.


## Cite 
```
@inproceedings{chatterjee2021entity,
  author = {Chatterjee, Shubham and Dietz, Laura},
  title = {Entity Retrieval Using Fine-Grained Entity Aspects},
  year = {2021},
  publisher = {Association for Computing Machinery},
  address = {New York, NY, USA},
  url = {https://doi.org/10.1145/3404835.3463035},
  doi = {10.1145/3404835.3463035},
  booktitle = {Proceedings of the 44th International ACM SIGIR Conference on Research and Development in Information Retrieval},
  numpages = {5},
  location = {Virtual Event, Canada},
  series = {SIGIR '21}
}
```

## Contact
If you have any questions, please contact Shubham Chatterjee at <shubham.chatterjee@unh.edu> or <shubham.chatterjee94@gmail.com>.  

