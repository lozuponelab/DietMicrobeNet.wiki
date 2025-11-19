# Test example to get you started with DietMicrobeNet

Getting started with DietMicrobeNet. Follow these steps to test run, and better understand the program. 

## Before using this tool you will need: 

1. Neo4j 
* Install [Neo4j desktop](https://neo4j.com/download/?utm_source=GSearch&utm_medium=PaidSearch&utm_campaign=Evergreen&utm_content=AMS-Search-SEMBrand-Evergreen-None-SEM-SEM-NonABM&utm_term=neo4j%20desktop%20install&utm_adgroup=download&gad_source=1&gad_campaignid=20973570619&gbraid=0AAAAADk9OYoJzxpe1-kzvZ1aS0EAslXbj&gclid=CjwKCAjw3tzHBhBREiwAlMJoUooNEY8JhRyjOd7aWXTRNepkZ7u1sM8-3jbhalXoUxfQBAUomxM2PxoCrm8QAvD_BwE) on your computer 
* Create a Neo4j account 
* Create an instance: keeping track of the instance's **URI**, **user**, and **password** (_username defaults to neo4j_)
2. Clone the repository and set up environment

```
git clone https://github.com/acolorado1/DietMicrobeNet.git       # clone repo
cd DietMicrobeNet                                                # move into this project directory 
conda env create -f DMnet_env.yaml                               # create environment
conda activate DietMicrobeNet                                    # activate environment 
pip install -e .                                                 # set up directory structure 

# get database information
wget 'https://olucdenver-my.sharepoint.com/:x:/g/personal/angelasofia_burkhartcolorado_cuanschutz_edu/ESXx7vpypQFOt4iVv6x-ErkBykpAVS1fppQjYZkrxkDnAA?download=1' -O Data/CompoundExternalDescriptor.csv
wget 'https://olucdenver-my.sharepoint.com/:x:/g/personal/angelasofia_burkhartcolorado_cuanschutz_edu/EYJUYQWmY9VDlYZIAXpzpvEBzhrnViFZQjrikXIla_aPPg?download=1' -O Data/Content.csv
wget 'https://olucdenver-my.sharepoint.com/:x:/g/personal/angelasofia_burkhartcolorado_cuanschutz_edu/EXyRAlYs1htNlcwz5T67BxQBGO7HfOjmfIBlkOydM0BIAw?download=1' -O Data/Food.csv
wget 'https://olucdenver-my.sharepoint.com/:x:/g/personal/angelasofia_burkhartcolorado_cuanschutz_edu/EbY2fD3JTcNLomKFqQhY5jABAXN-60A80PmkngRynazocg?download=1' -O Data/hmdb.csv
```

3. Test data 
* Located in the */Data/test_sample* is all the data you need to start using the tool 
* Comes with prebuilt diet files, but if you want to create your own: 
> * run `streamlit run /src/get_foods.py`
> * search for food items 
> * once you have added all food items download the CSV file 
> * move downloaded file into the */Data/test_sample* directory 
> > * you will have to remove the diet files that are included as they must have the same name 

## Running DietMicrobeNet 

To understand all parameters associated with DietMicrobeNet go to [Creating the Graph](https://github.com/acolorado1/DietMicrobeNet/blob/main/README.md#creating-the-graph) section in the README 

In this tutorial there are going to be 2 scenarios which will help you decide the appropriate usage for your own data. For all scenarios 4 parameters are needed: 

1. test_sample file path 
2. neo4j instance URI 
3. neo4j instance username 
4. neo4j instance password

Replace the Neo4j instance information in the examples with your own.

### Scenario 1: One sample + everything

Here will run a dry run with all parameters. At its core this program uses snakemake which allows you to test whether the workflow can run in the current environment and determine the amount of computation needed. 

Remove dry run flag to create outputs. 

```
python run_workflow.py \                                           
--directories "Data/test_sample" \
--metabolome \
--genome \
--e-weights \
--n-weights \
--include-orgs \
--abundance-col "Abundance_RPKs" \
--uri "neo4j://127.0.0.1:7687" \
--user "neo4j" \
--p "12345678" \
--dry-run
```

### Scenario 2: Two samples + metabolome + edge weights 

Here you will run the workflow with two samples, but you only want graphs to be created using food metabolomes, and you only want to include read abundance as edge weights. 

For this to run you will need to make a copy of the _/test_sample_ directory and call it _/test_sample_2_

```
python run_workflow.py \                                           
--directories "Data/test_sample/" "Data/test_sample_2/" \
--metabolome \
--e-weights \
--uri "neo4j://127.0.0.1:7687" \
--user "neo4j" \
--p "12345678"
```

## Results 

All outputs will be located in the directories, in this case, you will find all outputs located in _/Data/test_sample/output_metORgen_ 
