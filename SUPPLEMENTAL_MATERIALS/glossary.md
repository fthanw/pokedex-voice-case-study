# Glossary

Terms in the order you meet them in the case study.

**Pokédex entry.** The short in game description of a Pokémon species. This dataset has one English entry per species.

**Type.** One of 18 elements (Fire, Water, Ghost, and so on). A Pokémon has one or two types. In this case study a dual type Pokémon counts toward both of its types.

**Generation.** The group of games a species was introduced in. There are nine, from Generation I (1996) to Generation IX.

**Stop words.** Common filler words such as "the," "and," and "it" that say nothing about what a Pokémon is like. The R script removes them.

**Lemmatization.** Reducing each word to its dictionary form, so "burns," "burned," and "burning" all count as "burn." The R script uses the `udpipe` package for this.

**Term frequency (TF).** How often a word appears in one group's entries, as a share of all the words in that group's entries.

**Inverse document frequency (IDF).** A weight that is high for words few groups use and zero for words every group uses. Here a "document" is all the entries for one type (or one generation).

**TF-IDF.** TF multiplied by IDF. A word scores high for a type when that type uses it often and other types rarely use it. Example: "flame" scores high for Fire because Fire entries use it a lot and most other types never do.

**Word matrix.** A table with one row per type (or generation) and one column per word, holding TF-IDF scores. The case study provides matrices with 50, 100, 150, and 200 word columns.

**Vocabulary size.** How many top words (columns) the matrix keeps. Fewer words means less noise but less detail.

**Cosine distance.** A measure of how different two rows are, based on the mix of words they use rather than how much text they have. 0 means the same mix; 1 means no shared words.

**Hierarchical clustering.** A method that starts with every row in its own group and repeatedly merges the two closest groups until one group is left. It is "unsupervised": no one tells it the right answer.

**Average linkage.** The rule for how far apart two groups are: the average distance between every member of one group and every member of the other.

**Dendrogram.** The tree diagram of the merges. Rows joined by a short branch are similar; rows joined only near the top are not. Cutting the tree at one height gives the clusters.

**k.** The number of clusters you get from a cut.

**Silhouette score.** For one row, compares how close it is to its own cluster with how close it is to the nearest other cluster. Ranges from −1 to 1: near 1 is a clear fit, near 0 is on the border, below 0 is a poor fit. The mean silhouette scores a whole cut, and the notebook picks the k with the highest mean.

**Cophenetic correlation.** How well the heights in the dendrogram match the real distances between rows. Closer to 1 means the tree is a faithful picture of the data.

**Stability check (sensitivity analysis).** Rerunning the analysis with a different choice, here the vocabulary size, to see whether the results hold.

**Adjusted Rand Index (ARI).** How much two clusterings agree, corrected for chance. 1 means identical groupings; 0 means no better than random.
