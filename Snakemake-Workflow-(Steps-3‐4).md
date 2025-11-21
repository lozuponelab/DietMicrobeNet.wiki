# Running Snakemake

Here is a list of required and optional arguments that can be accessed by typing `python run_workflow.py -h`:

```
usage: run_workflow.py [-h] --directories DIRECTORIES [DIRECTORIES ...] [--metabolome] [--genome] [--e-weights] [--n-weights] [--include-orgs]
                       [--abundance-col ABUNDANCE_COL] [--all-food] --uri URI --user USER --p P [--cores CORES] [--profile PROFILE] [--dry-run]

Wrapper for Snakemake workflow

options:
  -h, --help            show this help message and exit
  --directories DIRECTORIES [DIRECTORIES ...]
                        List of input directories
  --metabolome          Enable metabolome analysis
  --genome              Enable genome analysis
  --e-weights           Enable edge weights: read abundance
  --n-weights           Enable node weights: food frequency
  --include-orgs        Include organisms
  --abundance-col ABUNDANCE_COL
                        Column name for abundance
  --all-food            Enable use of all foods from foodb
  --uri URI             Neo4j URI instance
  --user USER           Neo4j username for instance
  --p P                 Neo4j password for instance
  --cores CORES         Number of cores to use
  --profile PROFILE     Snakemake profile to use
  --dry-run, -n         Perform a dry-run
```

Things to know about the arguments: 

 - directories should be surrounded by quotes and separated by a space
 - metabolome, genome, e-weights, n-weights, include-orgs, and all-foods should only be included if they are wanted 
 - uri, user, and p are parameters necessary for Neo4j query, must start an instance in your own Neo4j account 
 - cores, profiles, and dry-run are Snakemake specific arguments (see [Snakemake's official documentation](https://snakemake.readthedocs.io/en/stable/executing/cli.html))

See [Wiki Tutorial](https://github.com/acolorado1/DietMicrobeNet/wiki/Tutorial-for-Snakemake-Workflow-Usage) for examples.

# Outputs 

When you run the workflow you a directory will be created with the following structure: 

``` bash
my_directory/
├──ko_taxonomy_abundance.csv
├──noquote_ko.txt
├──foodb_foods_dataframe.csv
├──kegg_organisms_dataframe.csv
├──output_gen/
    ├──AMON_output/
        ├──AMON_log.txt
        ├──gene_set_1_enrichment.tsv
        ├──gene_set_2_enrichment.tsv
        ├──kegg_mapper.tsv
        ├──origin_table.tsv
        ├──enrichment_heatmap.png
        ├──venn.png
        ├──co_dict.json
        ├──ko_dict.json
        └──rn_dict.json
    ├──graph/
        ├──WG_edges_df.csv
        ├──WG_nodes_df.csv
        ├──WG_AbundanceDistribution.png
        ├──WG_FoodFrequencyDistribution.png
        ├──network_summary.txt
        ├──graph_results.csv
        └──graph_results_report.html
    ├──org_KO/
        ├──a_file_for_every_food.txt
        └──joined.txt
    ├──food_item_kos.csv
    ├──microbe_compound_report.html
    └──food_compound_report.html
└──output_met/
    ├──AMON_output/
        ├──AMON_log.txt
        ├──gene_set_1_enrichment.tsv
        ├──kegg_mapper.tsv
        ├──origin_table.tsv
        ├──enrichment_heatmap.png
        ├──co_dict.json
        ├──ko_dict.json
        └──rn_dict.json
    ├──graph/
        ├──M_edges_df.csv
        ├──M_nodes_df.csv
        ├──M_AbundanceDistribution.png
        ├──M_FoodFrequencyDistribution.png
        ├──network_summary.txt
        ├──graph_results.csv
        └──graph_results_report.html
    ├──food_meta.csv
    ├──microbe_compound_report.html
    └──food_compound_report.html
```

- output_gen and output_met are outputs created from whole genome and metabolome methods respectively
- in output_gen/org_KO file there will be as many text files as there are food items (this is represented by *a_file_for_every_food.txt* )
- graph outputs include node and edge dataframes as well as histograms of node and edge weights if those were included. It also includes Neo4j query results and a report.  
- food_compound_report.html gives information on the compounds found in each food 
- microbe_compound_report.html gives information on the compounds predicted to be created by microbes, but will only be created if both organism information and read abundance information is provided
