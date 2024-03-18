TraceGroomer offers the necessary options to normalise the data, and also allows to perform additional data formatting.

Two types of normalisations are possible:

- The isotopologue absolute values (or the metabolite total abundances alone if specified) can be normalized by the amount of material.
- The metabolite total abundances can be normalized by an internal standard.

The combination is also possible, e.g. normalise the data by the amount of material and also by the internal standard.



## Details of the advanced parameters
 
In addition to the basic parameters (`-lm` labeled metabolomics file, `-tf` type of file,  and `-cf` configuration file), for any of the four types of input, specific advanced parameters are offered:

### Parameters related to the normalisation by a specified amount of material

- `--amountMaterial_path`: _str_. Absolute path to the file having the amount of material by sample, for the normalization. This file must be a tab delimited file with exactly 2 columns with a header: the first column contains the original names of the samples, and the second column the numbers (tissue weight, number of cells, volume, etc). 

  When providing this file, the division of the absolute values by the amount of material is performed automatically, across all isotopologues (or metabolites) for each sample. See also `--alternative_div_amount_material` and `--div_isotopologues_by_amount_material`.

    If this parameter is left as None (simply not used), the normalisation by the amount of material is not performed.

    Default: `None`.

- `--alternative_div_amount_material`: _bool_. In the normalisation by the amount of material, not only the division of the given absolute values by these amounts is performed, but also the product of the resulting quotients and the averaged amount of material is computed. This guarantees to stay in abundance units, for each isotopologue (and/or metabolite) and sample, example: 

    -  (_q unit/microgram_) * (_avg(a) microgram_) = _q*avg(a) unit_

  This procedure (quotient * avg) is performed by default. The user can change it to False using `--no-alternative_div_amount_material`: in this case, the division returns the quotients only (e.g. _q unit/microgram_).

  Default: `True`.

- `--div_isotopologues_by_amount_material`: _bool_. Apply normalization by the amount of material at the level of isotopologue absolute values. Immediately after this, and before any other computation, tracegroomer re-computes all derived (thus normalized) metrics. 

  To disable the default behavior (change to False) use `--no-div_isotopologues_by_amount_material`: instead the isotopologue absolute values, only the total metabolite abundances are subjected to the normalisation. 

  Default: `True`


### Parameters related to the normalisation by a specified internal standard

-  `--use_internal_standard`: _str_. The name of the _internal standard_, which is a compound or metabolite that has been stated as reference signal. By using this parameter, the normalization by the internal standard is automatically performed. To note, this operation is exclusively applied to the total metabolite abundances.
  
    The internal standard name must be a valid string: i) the compound must exist in the input data (data that has been given by the user through the `-lm` parameter), and ii) without spaces '` `' within. One example of such a name is _Myristic_acid_d27_. By providing a valid name, the division: _total\_abundances/internal\_standard_, is automatically computed for each metabolite across all samples. 
  
    If this parameter is left as None (simply not used), the normalisation by the internal standard is not performed. Default: `None`.


### Parameters related to data characteristics

- `--isotopologues_preview`: _bool_. Generate simple plots that give a general overview of the isotopologue proportions given by the user.  Performs a scatter plot of the individual isotopologue proportions for all metabolites, as well as a plot of the sums of isotopologue proportions (the sum must be equal to 1 for each metabolite and sample).  Default: `False` (i.e. `--no-isotopologues_preview`)

- `--remove_these_metabolites`: _str_. Absolute path to the tab delimited file with columns: `compartment`, `metabolite`. This file lists the metabolites to be completely excluded, compartment specific. Defining such exclusion list requires deep knowledge of the data by the user (measurements coherence/quality, etc). Default: `None`.

- `--isosprop_min_admitted` _float_. Metabolites whose isotopologue proportions are less or equal to this cutoff, are removed. To disable this behavior, set to -2. Default: `-0.5`

- `--fractions_stomp_values`: _bool_. Stomps fractional contributions (synonym: mean enrichment), and isotopologue proportions, 
                       to max 1.0 and min 0.0.  


----
 
## Usage examples

### Normalising by the amount of material

The command below:

```
-lm ~/examples_TraceGroomer/data/example-isocor_data/TRACER_IsoCor_out_example.tsv -tf IsoCor_out_tsv -cf ~/examples_TraceGroomer/groom_files/example-isocor/config-1-groom.yml \
--amountMaterial_path ~/examples_TraceGroomer/groom_files/example-isocor/amount_material_weightorcells.csv
```

Has set the `amountMaterial_path` which automaticqlly triggers the normalisation by the amount of material. As the other defaults are leftt (), this will perform computation at the level of isotopologues absolute values, and this in the alternative way of computation "quotient * avg".


The command belox:

```
-lm ~/examples_TraceGroomer/data/example-isocor_data/TRACER_IsoCor_out_example.tsv -tf IsoCor_out_tsv -cf ~/examples_TraceGroomer/groom_files/example-isocor/config-1-groom.yml --amountMaterial_path ~/examples_TraceGroomer/groom_files/example-isocor/amount_material_weightorcells.csv
--no-MLMLMLM
```

 


The recommended behavior is leaving True the ...alternative....  this means no need to invoke this parameter (default is True). 
If you dispose of absolute values (not only proporitons) of isotopologues, it is recommended to apply the normali 

 For safety reasons, TraceGroomer normalises in first place by the amount of material. This is important as, when choosing to normalise from the isotopologues absolute values:
-  TraceGroomer performs by default a re-computation of all the derived metrics: thus the obtained total abundances are normalized (no need to re-normalize this, this is ensured)
- If the normalisation by the internal standard was also chosen by the user, only the total abundances are subjected to it, coherently.


**Important**: Internal standards are never normalized by the amount or material, obeying to the recommendation of expertise platforms.

-----

_Note_: Exclusively in the case of the VIB type of input, additional parameters are available. This is due to the fact that VIB data provides total abundances data obtained across the samples and also the _blanks_ or _mocks_:

- `--subtract_blankavg`: from samples' abundances, subtracts the average of the _blanks_ for all metabolites across all samples. Note that the Internal Standards are not subjected to this operation, as recommended by VIB platform. To disable  this behavior (change to False) use `--no-subtract_blankavg`. Default:`True`

- `--under_detection_limit_set_nan`: The Limit Of Detection, LOD, corresponds to the averaged _blanks_ abundance values, multiplied by three times the _blanks_ standard deviation. By default, any value that is strictly inferior to its corresponding LOD, is converted into NaN. For setting to False to disable this behavior, use `--no-under_detection_limit_set_nan`. Default:`True`
               
 