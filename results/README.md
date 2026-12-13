# Analysis tables

[Repository](../README.md) | [Analysis methods](../code/README.md) | [Source data](../data/README.md)

## Reference proteomes

The species directories contain the native IDR assignments and the
corresponding GIN profiles. The selected model is at the top level of each
directory. Cluster numbers are zero-based and local to a proteome.

| ID | Reference proteome | K | IDR assignments | 90D profiles | GO and KEGG |
| --- | --- | ---: | --- | --- | --- |
| [arath](species/arath/) | Arabidopsis thaliana | 29 | [IDRs](species/arath/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/arath/centroids.tsv) | [Enrichment background](species/arath/source_universe_summary.tsv) |
| [atrich](species/atrich/) | Amborella trichopoda | 23 | [IDRs](species/atrich/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/atrich/centroids.tsv) | [Enrichment background](species/atrich/source_universe_summary.tsv) |
| [bdist](species/bdist/) | Brachypodium distachyon | 24 | [IDRs](species/bdist/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/bdist/centroids.tsv) | [Enrichment background](species/bdist/source_universe_summary.tsv) |
| [bnapus](species/bnapus/) | Brassica napus | 28 | [IDRs](species/bnapus/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/bnapus/centroids.tsv) | [Enrichment background](species/bnapus/source_universe_summary.tsv) |
| [gmax](species/gmax/) | Glycine max | 36 | [IDRs](species/gmax/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/gmax/centroids.tsv) | [Enrichment background](species/gmax/source_universe_summary.tsv) |
| [hvulg](species/hvulg/) | Hordeum vulgare | 27 | [IDRs](species/hvulg/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/hvulg/centroids.tsv) | [Enrichment background](species/hvulg/source_universe_summary.tsv) |
| [mpoly](species/mpoly/) | Marchantia polymorpha | 28 | [IDRs](species/mpoly/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/mpoly/centroids.tsv) | [Enrichment background](species/mpoly/source_universe_summary.tsv) |
| [mtrunc](species/mtrunc/) | Medicago truncatula | 28 | [IDRs](species/mtrunc/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/mtrunc/centroids.tsv) | [Enrichment background](species/mtrunc/source_universe_summary.tsv) |
| [osat_jap](species/osat_jap/) | Oryza sativa japonica group | 30 | [IDRs](species/osat_jap/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/osat_jap/centroids.tsv) | [Enrichment background](species/osat_jap/source_universe_summary.tsv) |
| [osat_zs97](species/osat_zs97/) | Oryza sativa ZS97 | 30 | [IDRs](species/osat_zs97/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/osat_zs97/centroids.tsv) | [Enrichment background](species/osat_zs97/source_universe_summary.tsv) |
| [ppatens](species/ppatens/) | Physcomitrium patens | 28 | [IDRs](species/ppatens/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/ppatens/centroids.tsv) | [Enrichment background](species/ppatens/source_universe_summary.tsv) |
| [sbicol](species/sbicol/) | Sorghum bicolor | 31 | [IDRs](species/sbicol/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/sbicol/centroids.tsv) | [Enrichment background](species/sbicol/source_universe_summary.tsv) |
| [slyc](species/slyc/) | Solanum lycopersicum | 28 | [IDRs](species/slyc/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/slyc/centroids.tsv) | [Enrichment background](species/slyc/source_universe_summary.tsv) |
| [smoell](species/smoell/) | Selaginella moellendorffii | 29 | [IDRs](species/smoell/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/smoell/centroids.tsv) | [Enrichment background](species/smoell/source_universe_summary.tsv) |
| [stub](species/stub/) | Solanum tuberosum | 26 | [IDRs](species/stub/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/stub/centroids.tsv) | [Enrichment background](species/stub/source_universe_summary.tsv) |
| [taes](species/taes/) | Triticum aestivum | 25 | [IDRs](species/taes/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/taes/centroids.tsv) | [Enrichment background](species/taes/source_universe_summary.tsv) |
| [zmays](species/zmays/) | Zea mays | 27 | [IDRs](species/zmays/all_idr_cluster_assignment.tsv.gz) | [Centroids](species/zmays/centroids.tsv) | [Enrichment background](species/zmays/source_universe_summary.tsv) |

## Model selection

Each proteome has three candidate models. Batches 1 and 2 form one
discovery panel. The last two rows describe the native models used
to label validation queries, not additional members of that panel.

| Proteomes | Enrichment | Candidate models | Selection evidence | Selected K |
| --- | --- | --- | --- | --- |
| Reference batch 1 | [Filters](species/batch1_gate_comparison.tsv) | [Comparison](species/batch1_candidate_comparison.tsv) | [Selection](species/batch1_model_selection.tsv) | [Final K](species/batch1_final_k.tsv) |
| Reference batch 2 | [Filters](species/batch2_gate_comparison.tsv) | [Comparison](species/batch2_candidate_comparison.tsv) | [Selection](species/batch2_model_selection.tsv) | [Final K](species/batch2_final_k.tsv) |
| Cacao | [Filters](validation_labels/cacao_gate_comparison.tsv) | [Comparison](validation_labels/cacao_candidate_comparison.tsv) | [Selection](validation_labels/cacao_model_selection.tsv) | [Final K](validation_labels/cacao_final_k.tsv) |
| Banana and grapevine | [Filters](validation_labels/banana_grapevine_gate_comparison.tsv) | [Comparison](validation_labels/banana_grapevine_candidate_comparison.tsv) | [Selection](validation_labels/banana_grapevine_model_selection.tsv) | [Final K](validation_labels/banana_grapevine_final_k.tsv) |

For example, in [Arabidopsis](species/arath/), [K23](species/arath/candidates/K23/)
and [K26](species/arath/candidates/K26/) are alternative models. The
[centroids](species/arath/centroids.tsv) and [assignments](species/arath/all_idr_cluster_assignment.tsv.gz)
in the parent directory correspond to K29. The same layout applies to all
20 proteomes.

| File | Contents |
| --- | --- |
| `branch_input_summary.tsv`, `elbow_profile.tsv`, `cluster_model_selection.tsv` | Training subset and K-means profiles |
| `elbow_detection.tsv` | Diagnostics for the choice of candidate K |
| `candidate_k_list.tsv`, `k_candidate_summary.tsv` | Candidate identifiers and summary statistics |
| `bootstrap_ari_scores.tsv`, `gap_reference_inertias.tsv`, `prediction_strength_split_scores.tsv` | Individual stability and reference calculations |
| `cluster_assignment.tsv.gz` | Training assignments for the 70-300 residue subset |
| `centroids.tsv` | GIN coordinates for each native cluster |

## IDR assignments

| File | Contents |
| --- | --- |
| `<species>.interpro_extra.tsv.gz`, `raw_idrs_main.tsv.gz` | MobiDB-lite output and parsed main regions |
| `dropped_bad_residue_idrs.tsv`, `clean_main_idrs.tsv.gz` | Residue audit and retained IDRs |
| `compositional_prior.tsv`, `all_idrs_w_zscores.tsv.gz` | Composition prior and complete NARDINI+ matrix |
| `all_idr_cluster_assignment.tsv.gz` | Assigned IDRs, sequence coordinates, cluster, distances and eligibility flags |
| `cluster_summary.tsv`, `mapping_qc_summary.tsv` | Cluster and mapping summaries |
| `representative_idrs_per_cluster.tsv` | Ten examples per native reference cluster, distinct from the pIFC examples below |

The reference panel's [length thresholds](species/length_thresholds_long.tsv)
and [length windows](species/length_windows_long.tsv) are summarized in
the [wide table](species/length_thresholds_wide.tsv) and
[IDR fractions](species/length_idr_fraction_wide.tsv).

Join on proteome identifier and `idr_id`, not `gene_id`: one gene may
have several isoforms or regions. The full assignment table contains only
successful feature calculations. The original failed feature rows in
`gmax` and `stub` remain in the matrices and are counted in `zsv_qc_summary.tsv`.

### Linking a sequence to its native cluster and class

This example reads an Arabidopsis IDR, its native GIN label, its class
membership and the corresponding cluster-level GO terms. Run it from the
repository root. A missing class or term is not evidence of absence of
biological function.

```bash
python3 - <<'PY'
import csv, gzip

def lookup(path, species, label):
    with open(path) as f:
        return next((r for r in csv.DictReader(f, delimiter="\t")
                     if (r["species"], r["cluster_label"]) == (species, label)), {})

with gzip.open("results/species/arath/all_idr_cluster_assignment.tsv.gz", "rt") as f:
    row = next(r for r in csv.DictReader(f, delimiter="\t") if int(r["assigned_cluster"]) == 11)
key = row["panel_id"], f"Cluster_{int(row['assigned_cluster']):02d}"
family = lookup("results/pifc/pifc_member_species_clusters.tsv", *key)
terms = lookup("data/reference/reference_cluster_function_lookup.tsv", *key)
print(row["idr_id"], row["protein_id"], row["start"], row["end"], *key)
print(family.get("pifc_id", "unassigned"), terms.get("go_bp_terms") or "no BP terms")
PY
```

## Functional enrichment

The mapping flag `stage7_nonlinker35_linker45_dmin15_keep` identifies the
length and distance subset. Each annotation universe consists of distinct
eligible genes matched to that source. The four enrichment tables are
`go_bp_enrichment_all_clusters.tsv`, `go_mf_enrichment_all_clusters.tsv`,
`go_cc_enrichment_all_clusters.tsv` and `kegg_enrichment_all_clusters.tsv`.

Read `cluster_gene_sets.tsv`, `source_universe_summary.tsv` and
`cluster_enrichment_test_status.tsv` together. A zero-byte results table can
mean no significant rows after testing or no testable background. Use the
universe and test counts to distinguish these cases. See the
[filter counts](species/enrichment_filter_summary.tsv) and
[GO coverage](species/go_coverage.tsv). To regenerate them from the
repository root:

```bash
work=$(mktemp -d)
python3 code/07_functional_enrichment/summarize_enrichment_filters.py --out-tsv "$work/filters.tsv"
python3 code/07_functional_enrichment/summarize_go_coverage.py --out-tsv "$work/go.tsv"
```

## Plant IDR functional classes

| Analysis | Tables |
| --- | --- |
| Graph construction | [Nodes](pifc/panel17_nodes.tsv), [edges](pifc/panel17_edges.tsv.gz), [parameter screen](pifc/panel17_parameter_screen.tsv), [selected model](pifc/selected_parameter.tsv) |
| Community analysis | [Membership](pifc/panel17_final_communities.tsv), [null model](pifc/panel17_final_null_summary.tsv), [branch support](pifc/pvclust_all_branches.tsv) |
| Classification | [Assessment](pifc/c_to_pifc_promotion_assessment.tsv), [evidence](pifc/promoted_pifc_evidence_profile.tsv), [class identifiers](pifc/promoted_pifc_id_mapping.tsv) |
| Functional interpretation | [Native clusters](pifc/pifc_member_species_clusters.tsv), [GO and KEGG themes](pifc/pifc_function_summary.tsv) |
| Representative regions | [Sequences and coordinates](pifc/pifc_representative_idrs_top10.tsv), [selection audit](pifc/pifc_representative_idrs_top10_audit.tsv) |

Use `species` plus `cluster_label` to link assignments to the membership
table. A proteome can contribute multiple clusters. Use `community_id` and
`pifc_id` to join class tables, not row position. Functional themes describe
groups rather than experimentally determined functions of individual IDRs.

## Prediction tables

[Evaluation inputs](../data/README.md#evaluation-inputs) and
[native source records](../data/validation/native_sources.tsv) define the
queries. Native label evidence is separate from the discovery panel:
[cacao, K28](validation_labels/tcacao/), [banana, K24](validation_labels/musa/)
and [grapevine, K30](validation_labels/vvin/). Their assignments link to
[cacao](validation_labels/cacao_projection_top_calls.tsv) and
[banana and grapevine](validation_labels/banana_grapevine_projection_top_calls.tsv)
projections through `species` and `cluster_label`. Use `projected_pifc_id`,
not the nearest candidate, for the class label.

| Analysis | Prediction | Per-query scoring | Summary |
| --- | --- | --- | --- |
| Functional transfer | [Ranked clusters](functional_validation/pifcmap_cluster_predictions.tsv) | [Annotation matches](functional_validation/cluster_function_query_level.tsv.gz) | [Metrics](functional_validation/cluster_function_metrics.tsv) |
| Uniform baseline | [Reference universe](../data/reference/reference_cluster_universe.tsv) | [Probabilities](functional_validation/uniform_all_cluster_random_query_level.tsv.gz) | [Comparison](functional_validation/random_baseline_comparison.tsv) |
| pIFC assignment | [Accepted calls](pifc_validation/pifcmap_pifc_calls.tsv) | [Paired outcomes](pifc_validation/pifc_balanced_query_level.tsv) | [Confusion matrix](pifc_validation/pifc_balanced_confusion_matrix_long.tsv), [intervals](pifc_validation/pifc_balanced_metrics.tsv) |

Join by `query_id`. Select one `namespace` and `topk` per comparison;
multiple rows for a query are not independent observations. For pIFCs the
denominator is the full paired table, not just the accepted calls. A wrong
class differs from no call. The [candidate table](pifc_validation/pifcmap_pifc_candidates.tsv)
is not the accepted-call table.

[Recalculate the metrics and plots](../code/10_validation/) or use the
plot data for [functional transfer](functional_validation/functional_transfer_plot_data.tsv)
and [pIFC assignments](pifc_validation/pifc_outcomes_plot_data.tsv).
