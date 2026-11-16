---
name: compare-clusters
description: Compare clustering algorithms and write a one-page report only when explicitly invoked.
---

# Compare clustering methods

Run only after an explicit invocation of `$compare-clusters`. Obtain the data
location, observation unit, numeric features, identifiers, and any external
labels separately. Never infer these roles from a desired clustering result.

## Fit and select without external labels

- Validate dimensions, finite numeric values, duplicates, missingness, and
  constant features. Document any imputation or exclusions. Exclude identifiers
  and external labels from preprocessing, fitting, tuning, and selection.
- Respect preprocessing already applied to the measurements. Justify centering,
  scaling, transformations, and the distance metric. Avoid repeating a log
  transformation or automatically amplifying low-variance features. If using
  dimension reduction for fitting, choose its settings without external labels;
  distinguish that representation from a projection used only for plotting.
- Before viewing results, record a modest candidate grid and a selection rule.
  Try at least three distinct algorithms: K-means, Ward hierarchical clustering,
  and spectral clustering. PCA or another embedding is not an algorithm here.
  Explore feasible cluster counts (for example, 2 through 6), multiple K-means
  starts, and several spectral affinity bandwidths or neighbor counts. Record
  seeds, initialization counts, preprocessing, and software versions.
- Compare candidates in the same feature geometry using mean silhouette and
  cluster sizes. Treat very small or singleton groups cautiously. Examine
  robustness by repeatedly perturbing the data and refitting, using adjusted
  Rand index against the original partition on common observations. Perturb
  features when many comparable features are available; otherwise subsample
  observations. State what the stability experiment measures.
- Use a declared balance of separation, stability, and parsimony. One default:
  reject clusters smaller than three observations; retain candidates within
  0.01 of the highest silhouette; maximize mean stability; break exact ties by
  fewer clusters and then simpler algorithms. Adapt infeasible thresholds
  before seeing results. If evidence is weak, say so instead of claiming a true
  number of groups. Lock the selected method and assignments before reading
  external labels.

## Explain one selected clustering

- Limit the generated analysis report to ONE PRINTED PAGE, including all text,
  figures, tables, captions, and references. Render and inspect the actual page;
  do not shrink text until it is unreadable. Put any requested complete skill
  appendix after a page break; it is outside the analysis page.
- Present clustering results from ONLY ONE selected method. Briefly name the
  other algorithms and selection criteria, but omit their assignments, plots,
  cluster tables, and numerical clustering results from the report.
- Show a meaningful labeled visual for the selected partition, such as a PCA
  scatterplot colored by cluster. Report projection variance and make clear
  whether fitting used the projection or the full feature space. Include concise
  evidence for the chosen method, cluster sizes, separation, and robustness.
- Only after selection, use external labels for interpretation, clearly marked
  as post-hoc. Describe group composition without equating clusters with known
  classes. Discuss overlap, small samples, feature correlation, preprocessing
  sensitivity, and the exploratory nature of clusters when relevant. Avoid
  unsupported causal, diagnostic, or predictive claims.
- Keep executable analysis code and an audit of the candidate search outside
  the one-page report. Verify that reported numbers and displayed assignments
  agree with the locked selected fit. Never invent results or submit remotely
  without the user's authorization.
