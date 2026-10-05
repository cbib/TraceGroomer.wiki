## General rules of the output files

Tracegroomer generates tab delimited files that contain:

* a first column named "ID" with the variables (metabolites or isotopologues depending on the metric in the file)
* the rest of the column names correspond to the samples names

If the isotopologues' absolute values are provided, 4 files are generated:

1. isotopologues' absolute values
2. isotopologue proportions
3. metabolite mean enrichment
4. metabolite total abundances

In particular cases (e.g. VIB-MEC data), the data lacks isotopologues' absolute values, but the other metrics are thoroughly present in the data. In such cases the TraceGroomer output consists of three files:
1. isotopologue proportions
2. metabolite mean enrichment
3. metabolite total abundances 

These files are always tab delimited, but their extensions (`csv` or `tsv` or `txt`) can be changed by using the `-ox` parameter in the command line. See also our [[test with available data|1-How-to-use-TraceGroomer#the-output]] documentation.

------

### Special case when using .xlsx files: names of the TraceGroomer output files and their correspondences with DIMet measurements types

We support two types of .xlsx files and their sheets:
1. A static version of the `VIBMEC_xlsx` format that contains fixed names of the sheets in the provided .xlsx file. 
2. Also, custom or generic xlsx files, also supported (under conditions explained [here](https://github.com/cbib/TraceGroomer/wiki/3-Supported-input-formats#custom-or-generic-xlsx-file)) that contain names of the sheets fixed by the user.

The names of the sheets are used by TraceGroomer for giving the names to the output files.

The correspondences between examples of such output names, and DIMet measures types, are given in the table below


| Names examples (sheets & TraceGroomer output) |  DIMet measurement type |
| ----- | ------- |
|CorrectedIsotopologues, IsotopologueProps | isotopologue_proportions |
| IsotopologueAbsolute, IsotopologueAbundances | isotopologues  |
| FracContribution_C, MeanEnrich | mean_enrichment |
| rawAbundances, MetaboliteAbundances | abundances |

* Reminder: The `VIBMEC_xlsx` input type that we have received so far contains _CorrectedIsotopologues_ as proportions. As this can be misleading, please inspect your data to be sure of the type of measurement that you are receiving.