Detailed instruction for installing and using Triqler as well as how to interpret and analyze the results can be found in the [Triqler user manual](https://www.biorxiv.org/content/10.1101/2020.09.24.311605v1)

Instruction on general usage of Triqler and an example set can be found on the [main page](https://github.com/statisticalbiotechnology/triqler) of this repository.

**I ran Triqler and received several output files, how do I interpret them?**

There is a detailed description of the input and output formats and how to interpret them in the [Triqler user manual](https://www.biorxiv.org/content/10.1101/2020.09.24.311605v1).

**I have RAW/mzML files, how do I run Triqler on them?**

Unfortunately, you cannot run Triqler directly on a RAW or mzML file, or any other spectrum file for that matter. The easiest way to use Triqler would be to process your RAW files with MaxQuant and convert that output to a Triqler input file, as described [here](Converters#maxquant). If you prefer another search engine, the [Triqler user manual](https://www.biorxiv.org/content/10.1101/2020.09.24.311605v1) provides an example how to achieve this as well.

**I have run a default MaxQuant search with 1% FDR and/or match-between-runs, can I still run Triqler?**

Predictions might not be optimal if you used the default 1% FDR cut-offs in your MaxQuant/Andromeda search, since Triqler relies on decoys to estimate identification error rates. We recommend using a 10% or even 100% FDR on all levels (PSM, peptide and protein), but as a first test it should work with 1% FDR as well.

Match-between-runs in MaxLFQ unfortunately does not give error estimates for the matching, which has been shown to be error-prone. However, on several engineered datasets we have tested, the match-between-runs identifications did not result in more false positive.

**Can Triqler handle fractionated data?**

Support for fractionated data is very rudimentary by simply giving all fractions of the same sample the same name in the `run` column. Triqler will then only use the best scoring PSM across all fractions. We are open to suggestions for a better scheme for handling fractionated data.

As part of the Triqler converters, the fractions can be specified as part of the `--file_list_file` file input (see figure 2 in the [Triqler manual](https://www.biorxiv.org/content/10.1101/2020.09.24.311605v1.full.pdf)), which will do the retention time based normalization per fraction and automatically does the grouping by sample as mentioned above.