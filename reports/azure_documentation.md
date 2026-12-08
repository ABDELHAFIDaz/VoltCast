## Storage account

i created a storage account with:
- **Region:** North Europe
- **Redundancy:** LRS.
- **hierarchical namespace Enabled**.

![](<Pasted image 20261208121832.png>)

## landing & datalake Containers

i added two containers inside the `storage account` **above**

![](<Pasted image 20261208121812.png>)


### Uploading the dataset into `landing>raw`

I created a raw folder and then uploaded the dataset in it

![](<Pasted image 20261127114019.png>)



## Data factory

![](<Pasted image 20261127114852.png>)


## Connecting storage account to data factory

![](<Pasted image 20261127134725.png>)


## Datasets

### Create the Source Dataset (Where ADF Reads From)

![](<Pasted image 20261127140551.png>)


### Create the Sink Dataset (Where ADF Writes To)

I used the `Add dynamic content` in the directory box to make it dynamic date folder (/raw/YYYY/MM/DD/)

![](<Pasted image 20261127141725.png>)


## Copy data pipeline

connect the `source` and `sink` together and execute the copy

![](<Pasted image 20261127144006.png>)

triggered the pipeline and it ran succeeded 

![](<Pasted image 20261127144307.png>)

the output file is (datalake/raw/2026/11/27/)

![](<Pasted image 20261127144703.png>)

## Create the Azure Machine Learning Workspace

![](<Pasted image 20261127145803.png>)

### add the datalake container as datastore

![](<Pasted image 20261208121915.png>)

## Compute cluster

![](<Pasted image 20261127161332.png>)

![](<Pasted image 20261208121507.png>)

## Register dataset-electric.csv as electric_consumption_raw

![](<Pasted image 20261127165520.png>)

![](<Pasted image 20261127170603.png>)


### full pipeline 

![](<Pasted image 20261208002712.png>)


![](<Pasted image 20261208003724.png>)

![](<Pasted image 20261208004609.png>)

### evaluation and scoring

![](<Pasted image 20261208005148.png>)

![](<Pasted image 20261208005904.png>)

![](<Pasted image 20261208005801.png>)