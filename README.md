# Finding the Voice of a Type: A Pokédex Text Mining Case Study

A DS 4002 case study for second year UVA students, created by Ethan Wang. It is built on Project 1 of the Lanturns group (Caroline Clippinger, Thieron Cook, and Ethan Wang), which used TF-IDF and hierarchical clustering to compare the language of Pokédex entries across Pokémon types and generations.

**Research question:** How do the descriptive characteristics of Pokémon differ across types and generations, and which types or generations exhibit similar descriptive language?

**Time frame:** one weekend. **Background needed:** basic Python or R. No text mining or clustering experience is assumed.

## Start here

1. Read `Hook.pdf` for the scenario.
2. Read `Rubric.pdf` for the task and how you will know you have succeeded.
3. Read the two source summaries in `SUPPLEMENTAL_MATERIALS/` (each links to its original), and keep `SUPPLEMENTAL_MATERIALS/glossary.md` open as you work.
4. Follow the steps below.

## Repository map

```
pokedex-voice-case-study/
├── README.md                           # This file
├── Hook.pdf                            # One page scenario
├── Rubric.pdf                          # Task, steps, and success criteria
├── LICENSE.md                          # MIT license, plus PokéAPI's BSD 3-Clause notice
├── .here                               # Marks the repository root for R's here package
├── DATA/
│   ├── pokedex.csv                     # 1,025 Pokémon species with one Pokédex entry each
│   ├── pokemon_type-word_matrix50.csv  # 18 types x 50 words (TF-IDF)
│   ├── pokemon_type-word_matrix100.csv # 18 types x 100 words (TF-IDF), the default
│   ├── pokemon_type-word_matrix.csv    # 18 types x 150 words (TF-IDF)
│   ├── pokemon_type-word_matrix200.csv # 18 types x 200 words (TF-IDF)
│   └── pokemon_gen-word_matrix*.csv    # The same four sizes for the 9 generations
├── SCRIPTS/
│   ├── 01_clean_and_tfidf.Rmd          # Step 1 (R): cleans the text and builds the word matrices
│   ├── 02_cluster_and_profile.ipynb    # Step 2 (Python): clusters and profiles your type
│   └── requirements.txt                # Python packages
├── SUPPLEMENTAL_MATERIALS/
│   ├── README.md                                 # The two printed sources and further reading
│   ├── 01_explainer_hierarchical_clustering.pdf  # Summary of IBM's hierarchical clustering explainer
│   ├── 02_technical_tfidf.pdf                    # Summary of Text Mining with R, Chapter 3 (tf-idf)
│   └── glossary.md                               # Plain language definitions of every method term
└── OUTPUT/                             # Starts empty; both scripts save figures here
```

## Software

* **R 4.x** (RStudio recommended) with `here`, `tidyverse`, `tidytext`, `udpipe`, and `psych`. The original project used R 4.5.3.
* **Python 3.10 or newer** with Jupyter and the packages in `SCRIPTS/requirements.txt`. The notebook was tested with pandas 2.3.2 and pandas 3.0.5.

Install them with:

```r
install.packages(c("here", "tidyverse", "tidytext", "udpipe", "psych"))
```

```bash
pip install -r SCRIPTS/requirements.txt
```

## Steps

### Step 0: Get the files

```bash
git clone https://github.com/fthanw/pokedex-voice-case-study.git
cd pokedex-voice-case-study
```

Or fork the repository first so you have your own copy to submit.

### Step 1: Clean the text and build the word matrices (R)

1. Open `SCRIPTS/01_clean_and_tfidf.Rmd` in RStudio and click **Knit**.
2. On the first run the script downloads an English language model for `udpipe` (about 16 MB) into `SCRIPTS/`, so you need an internet connection.
3. The script fills in the types for 37 Pokémon whose typing depends on their form, splits every entry into word roots (lemmatization), removes filler words, Pokémon names, type names, and region names, then scores each word for each type and generation with TF-IDF.
4. It writes eight matrices to `DATA/` (four vocabulary sizes for types and four for generations) and saves the informativeness decay curve to `OUTPUT/`.

The eight matrices are already in `DATA/`, and running the script overwrites them with the same results. **If R will not install on your computer, skip to Step 2** and say in your guide that you used the provided matrices.

### Step 2: Cluster the types and profile yours (Python)

1. Start Jupyter from the `SCRIPTS/` folder and open the notebook:
   ```bash
   cd SCRIPTS
   jupyter notebook 02_cluster_and_profile.ipynb
   ```
2. Run the cells from top to bottom. The notebook explains each method as it goes.
3. Four cells are headed **YOUR DECISION**: the vocabulary size (default 100), the number of type clusters (default: best by silhouette), your type, and a second vocabulary size for the stability check.
4. The cells marked **Write down** list the numbers your guide needs. Figures are saved to `OUTPUT/`.

### Step 3: Write the guide

Follow `Rubric.pdf`. It lists every section the guide needs and how to check your own work before you submit.

## About the data

`DATA/pokedex.csv` has one row per Pokémon species (IDs 1 to 1025, Generations I to IX) and eight columns:

| Column | Description |
|:---|:---|
| `id` | Pokédex number, 1 to 1025 |
| `name` | Species name, lowercase |
| `genus` | Species classification shown in the Pokédex, such as "Seed Pokémon" |
| `type_1` | Primary type. Blank for 37 Pokémon whose type depends on their form |
| `type_2` | Secondary type. Blank for single type Pokémon and for the 37 above |
| `color` | PokéAPI's assigned body color |
| `generation` | Generation the species was introduced in, `generation-i` to `generation-ix` |
| `pokedex_entry` | One English Pokédex entry, 10 to 41 words (mean 20.8) |

The entries were pulled from the `pokemon-species` endpoint of PokéAPI [1] on September 10, 2026, taking the first English entry for each species. PokéAPI is a free, volunteer run API released under the BSD 3-Clause license [2]; the original text was written by GAME FREAK and published by Nintendo and The Pokémon Company. The game an entry came from is not recorded, and each species has only one entry.

In each word matrix, a row is a type (or generation), a column is a word root, and each value is that word's TF-IDF score for that row. The R script ranks words by their average TF-IDF across types and generations, then keeps the top 50, 100, 150, or 200. The 150 word files have no number in their names. The R script calls 150 its main analysis; the original group later found that 100 words gave clusters that held up best across vocabulary sizes, so this case study starts at 100.

## Credits

* The R script was written by Caroline Clippinger for the original project. Only its file paths and header note were changed for this case study.
* The notebook is adapted from the original project's analysis notebook, reorganized for a first time reader with decision points added.
* The original project lives at [github.com/Thieron/DS-4002-group-01](https://github.com/Thieron/DS-4002-group-01) (folder `project1`).
* The hook, rubric, glossary, source summaries, and README were written by Ethan Wang for DS 4002 (instructor: Loreto Alonzi).

## References

[1] PokéAPI, "PokéAPI: The RESTful Pokémon API." [Online]. Available: https://pokeapi.co. [Accessed: Sep. 17, 2026].

[2] PokéAPI Contributors, "LICENSE.md," PokeAPI/pokeapi GitHub repository. [Online]. Available: https://github.com/PokeAPI/pokeapi/blob/master/LICENSE.md. [Accessed: Sep. 17, 2026].

[3] J. Silge and D. Robinson, "Analyzing word and document frequency: tf-idf," in *Text Mining with R: A Tidy Approach*. [Online]. Available: https://www.tidytextmining.com/tfidf.html. [Accessed: Dec. 6, 2026].

[4] J. Noble, "What is hierarchical clustering?," IBM Think, Aug. 5, 2024. [Online]. Available: https://www.ibm.com/think/topics/hierarchical-clustering. [Accessed: Dec. 6, 2026].

[5] J. Wijffels, BNOSAC, M. Straka, and J. Straková, "udpipe: Tokenization, Parts of Speech Tagging, Lemmatization and Dependency Parsing with the 'UDPipe' 'NLP' Toolkit," CRAN, ver. 0.8.16. [Online]. Available: https://cran.r-project.org/web/packages/udpipe/index.html. [Accessed: Sep. 16, 2026].

[6] SciPy Developers, "Hierarchical clustering (scipy.cluster.hierarchy)," SciPy Documentation. [Online]. Available: https://docs.scipy.org/doc/scipy/reference/cluster.hierarchy.html. [Accessed: Sep. 16, 2026].

[7] F. Pedregosa et al., "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research*, vol. 12, pp. 2825 to 2830, 2011.
