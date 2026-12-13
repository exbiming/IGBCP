# Sequence grammar defines cross-species functional classes of plant intrinsically disordered regions

**[pIFCmap: prediction software](https://github.com/exbiming/pifcmap)** · **[Study datasets on Zenodo](https://doi.org/10.5281/zenodo.24987745)**

IGBCP (IDR Grammar-Based Classification and Prediction) contains the analysis
scripts, source data and supplementary tables for this study.

## Repository contents

| Directory | Contents |
| --- | --- |
| [code](code/README.md) | Methods, software requirements and commands to reproduce the analyses |
| [data](data/README.md) | Proteomes, annotations, reference models and evaluation inputs |
| [results](results/README.md) | IDR assignments, enrichment tables, functional classes and predictions |

## Analysis workflow

| Stage | Analysis | Related files |
| --- | --- | --- |
| [00](code/00_environment/) | Software requirements | [Versions](data/reference/software_versions.tsv) |
| [01](code/01_proteome_sources/) | Reference proteomes and quality control | [Sources and checks](data/species/pep_reference_sources.xlsx) |
| [02](code/02_idr_prediction/) | Identification of intrinsically disordered regions (IDRs) | [IDR sequences](results/README.md#idr-assignments) |
| [03](code/03_nardini_features/) | Sequence composition and patterning with NARDINI+ | [Feature definitions](data/reference/feature_manifest.tsv) |
| [04](code/04_clustering/) | Clustering within each proteome | [Cluster profiles](results/README.md#reference-proteomes) |
| [05](code/05_k_selection/) | Selection of the number of clusters | [Candidate models and final K](results/README.md#model-selection) |
| [06](code/06_idrome_mapping/) | Assignment of IDRs to clusters | [Assignments](results/README.md#idr-assignments) |
| [07](code/07_functional_enrichment/) | GO and KEGG enrichment | [Annotations](data/README.md#functional-annotations) and [enrichment tables](results/README.md#functional-enrichment) |
| [08](code/08_pifc_discovery/) | Identification of plant IDR functional classes (pIFCs) | [Communities and class membership](results/README.md#plant-idr-functional-classes) |
| [09](code/09_prediction/) | Prediction with pIFCmap | [Query sequences and labels](data/README.md#evaluation-inputs) |
| [10](code/10_validation/) | Evaluation of functional transfer and pIFC assignments | [Predictions and scores](results/README.md#prediction-tables) |

## Data and code availability

The [file index](data/provenance.tsv) records sources and checksums for the
code and tables in this repository. The study datasets are deposited at
[Zenodo, doi:10.5281/zenodo.24987745](https://doi.org/10.5281/zenodo.24987745).
[pIFCmap](https://github.com/exbiming/pifcmap) is maintained separately.

## Citation and license

Please cite the [study and dataset](CITATION.cff). The analysis code is
licensed under [MIT](LICENSE) and the study data under [CC BY 4.0](LICENSE-DATA).
[Third-party resources](data/README.md#attribution) retain their original terms.
