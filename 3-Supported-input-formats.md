## IsoCor results

A typical IsoCor results file is described in: https://isocor.readthedocs.io/en/latest/tutorials.html#output-files
 It consists of a .tsv file which has in columns the sample, metabolite, isotopologue and all quantifications, and the rows are in piled version (the samples are repeated vertically).
 
 Our script transforms specific columns of the IsoCor output file, into separate files. As the total metabolite abundance column is not present in the input file, the total abundance per metabolite is the automatic result of the sum, per metabolite, of Isotopologues' absolute values (see `AbundanceCorrected` below). So here the correspondances:

|column in the IsoCor file  | TraceGroomer output filename |
|--------|-------|
|corrected_area |IsotopologuesAbsolute |
|isotopologue_fraction | IsotopologuesProportions|
| mean_enrichment| MeanEnrichment|
|- | AbundanceCorrected |
 
We provide the example downloadable from Zenodo (see [[ here|1-how-to-use-tracegroomer#running-a-test-with-the-provided-examples ]]).
        
 
## The _Three files_ format


XXXXXXXX


## Custom or _generic_ xlsx file

We have created this option for those formats that do not correspond to the two scenarios above, so your data is expected to be in the form of a .xlsx file with sheets similar as in the provided in _example-sheet_ present in the downloadable examples:

- this .xlsx file must **NOT** contain: formulas, symbols accompanying the numeric values, nor special characters.
- the header (first row, with the molecules IDs), and the first column (with the samples) can contain non numeric values.
- the isotopologues names, in the header, must follow the convention `metaboliteID_labelX`: the substring `_label` is compulsory and is located between the metabolite name (or identifier) `metaboliteID` and the number of marked carbon atoms `X` (e.g. `glucose6phosphate_label0`).

**Important** : If you only have Isotopologue Absolute values, but not the other tables: put them as a single named sheet in your .xlsx file, and TraceGroomer automatically generate all the other types of tables for you ! 

_Notes_: 
- sheets corresponding to isotopologue Proportions (when available) and isotopologue Absolute values (compulsory if the proportions not available) must have isotopologues as columns and samples as rows.
- sheets corresponding to abundance and mean enrichment  (when available) must have metabolites as columns and samples as rows.
- the sheets corresponding to isotopologues measurements must be named with a name containing the string "isotopol". The names of the sheets must be unambiguous.
- in a file, each sheet must correspond to one type of quantification. Multiplets of a same type of quantification are not supported. 


## VIB results

In the examples, downloadable from Zenodo (see [[ here|1-how-to-use-tracegroomer#running-a-test-with-the-provided-examples ]]), this kind of format is included. 
 

