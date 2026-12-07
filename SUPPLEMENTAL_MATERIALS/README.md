# Supplemental Materials

## The two printed sources

These two are in the printed case study folder. Read them before you run the notebook. Each PDF is a condensed summary of the original, written for this case study, with the original linked at the top. A shaded box at the end of each connects the source to this case study; that box is not from the source. Read the originals for the full text, figures, and code.

**1. Explainer: "What is hierarchical clustering?"** (`01_explainer_hierarchical_clustering.pdf`)
Summary of J. Noble, "What is hierarchical clustering?," IBM Think, August 5, 2024.
Original: https://www.ibm.com/think/topics/hierarchical-clustering

A plain language tour of hierarchical clustering: how merging works from the bottom up, the main linkage methods including average linkage, and how to read a dendrogram and decide where to cut it.

**2. Technical: "Analyzing word and document frequency: tf-idf"** (`02_technical_tfidf.pdf`)
Summary of Chapter 3 of J. Silge and D. Robinson, *Text Mining with R: A Tidy Approach*.
Original: https://www.tidytextmining.com/tfidf.html

Explains term frequency, inverse document frequency, and TF-IDF using Jane Austen's novels as the documents. It uses the same `tidytext` package and the same `bind_tf_idf()` function as `SCRIPTS/01_clean_and_tfidf.Rmd`. In this case study, each Pokémon type plays the role of one novel.

## Further reading (not printed)

* R. Belfer, "Predicting Pokémon Type Using Pokédex Entries," Medium, June 11, 2021. https://medium.com/analytics-vidhya/predicting-pok%C3%A9mon-type-with-the-pok%C3%A9dex-7038754dc422. Uses the same kind of text to predict a Pokémon's type. A useful contrast: prediction asks whether the text gives the type away, while this case study asks what the text sounds like.
* SciPy documentation, "Hierarchical clustering (scipy.cluster.hierarchy)." https://docs.scipy.org/doc/scipy/reference/cluster.hierarchy.html. Reference for `linkage`, `fcluster`, `dendrogram`, and `cophenet`, which the notebook uses.
* scikit-learn documentation, "silhouette_samples." https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_samples.html
* The original Lanturns project, including its write up and results: https://github.com/Thieron/DS-4002-group-01 (folder `project1`). Finish your own analysis before you look at it.

## Also in this folder

* `glossary.md`: plain language definitions of every method term in the notebook and rubric.
