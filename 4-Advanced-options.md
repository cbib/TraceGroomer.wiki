TraceGroomer offers the necessary options to normalise the data, and also allows to perform additional data formatting.

In addition to the `-lm` (labeled metabolomics file), `tf` (type of file),  and `-cf` (configuration file) basic parameters, for any of the four types of input, the available parameters are detailed in the following section.

Two types of normalisations are possible:

- The total abundances, or the isotopologue absolute values, can be normalized by the amount of material.
- The metabolite total abundances can be normalized by an internal standard.

The combination is also possible, e.g. normalise the data by the amount of material and also by the internal standard.

## Details of the advanced parameters 

- `--amountMaterial_path`: _str_. Absolute path to the file having the amount of material by sample, for the normalization. This file must be a tab delimited file with exactly 2 columns with a header: the first column contains the original names of the samples, and the second column the numbers (tissue weight, number of cells, volume, etc). Default: `None`.

- `--alternative_div_amount--alternative_div_amount_material:  When dividing values by the amount of material, also multiplies by 'mean(amountMaterial)' to stay in abundance units. --no-alternative_div_amount_material
 
.  (default: True)

  --div_isotopologues_by_amount_material, --no-div_isotopologues_by_amount_material
                        Apply normalization by the amount of material, at the level of isotopologue absolute values. After this, re-computes all derived metrics. If False, only total abundances are normalized. (default:
                        True)

-  `--use_internal_standard`: _str_.  Internal Standard for performing the division: total_abundances/internal_standard, example: --use_internal_standard Myristic_acid_d27. By default is not performed. (default: None)

  --remove_these_metabolites REMOVE_THESE_METABOLITES
                        Absolute path to the file with columns: compartment, metabolite; listing the metabolites to be completely excluded (you know what you are doing) (default: None)

  --isotopologues_preview, --no-isotopologues_preview
                        Plot isotopologue values, as given (default: False)

  --isosprop_min_admitted ISOSPROP_MIN_ADMITTED
                        Metabolites whose isotopologues are less or equal to this cutoff, are removed. (default: -0.5)

  --isosprop_stomp_values, --no-isosprop_stomp_values
                        Stomps isotopologues' proportions to max 1.0 and min 0.0 (default: True)

  --meanenrich_or_fracfontrib_stomp_values, --no-meanenrich_or_fracfontrib_stomp_values
                        Stomps fractional contributions (synonym: mean enrichment) to max 1.0 and min 0.0 (default: True)



----
 
## Usage examples

### Normalising by the amount of material

The recommended behavior is leaving True the ...alternative....  this means no need to invoke this parameter (default is True). 
If you dispose of absolute values (not only proporitons) of isotopologues, it is recommended to apply the normali 

 For safety reasons, TraceGroomer normalises in first place by the amount of material. This is important as, when choosing to normalise from the isotopologues absolute values:
-  TraceGroomer performs by default a re-computation of all the derived metrics: thus the obtained total abundances are normalized (no need to re-normalize this, this is ensured)
- If the normalisation by the internal standard was also chosen by the user, only the total abundances are subjected to it, coherently.


**Important**: Internal standards are never normalized by the amount or material, obeying to the recommendation of expertise platforms.

-----

_Note_: Exclusively in the case of the VIB type of input, additional parameters are available. This is due to the fact that VIB data provides total abundances data obtained across the samples and also the _blanks_ or _mocks_:

- `--subtract_blankavg`: from samples' abundances, subtracts the average of the _blanks_ for all metabolites across all samples. To disable  this behavior (change to False) use `--no-subtract_blankavg`. Default:`True`

- `--under_detection_limit_set_nan`: The Limit Of Detection, LOD, corresponds to the averaged _blanks_ abundance values, multiplied by three times the _blanks_ standard deviation. By default, any value that is strictly inferior to its corresponding LOD, is converted into NaN. For setting to False to disable this behavior, use `--no-under_detection_limit_set_nan`. Default:`True`
               
 