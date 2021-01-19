## Overview

Starting from Regenie v1.0.7, we have enabled the option to run the level 0 models in Step 1 of **regenie** over multiple machines. More precisely, each machine will only process a subset of the genotype blocks at level 0. 
This tutorial gives an example of this feature using data in the `example/` folder of the **regenie** source directory. The dataset has 2 binary phenotypes which will both be analyzed in **regenie**.

The implementation proceeds in 3 stages:
 * Stage 1 : use `--split-l0` to create a master file which will inform **regenie** on how to split the genotype data into blocks 
 * Stage 2 : use `--run-l0` to run the level 0 models in parallel (over genotype blocks)
 * Stage 3 : use `--run-l1` to finish the whole genome regression step using all of the resulting level 0 predictions


### Stage 1 `--split-l0`

In the following command, we only need to specify a file prefix `/src/test/fit_bin_parallel`, which will be used to create a master file (it will set the prefix of the level 0 prediction files), as well as the number of jobs `4` to run the level 0 models. 

In practice, the number of jobs can be determined based on how many machines are available to the user (note that it cannot be greater than the total number of genotype blocks; if greater, it will be set to the number of genotype blocks).

```
regenie \
  --step 1 \
  --bed /src/example/example \
  --exclude /src/example/snplist_rm.txt \
  --covarFile /src/example/covariates.txt.gz \
  --phenoFile /src/example/phenotype_bin.txt.gz \
  --remove /src/example/fid_iid_to_remove.txt \
  --bsize 100 \
  --bt \
  --gz \
  --out /src/test/fit_bin_l0 \
  --split-l0 /src/test/fit_bin_parallel,4
```

The master file created `/src/test/fit_bin_parallel.master` contains a row for each job in addition to a header row. Hence, the master file outputted from the example above contains 5 rows.

There are 3 columns which consist of the starting block for the job, the number of blocks to run and the file prefix which will be used when writing the level 0 predictions to disk. 

```
cat /src/test/fit_bin_parallel.master

START NBLOCKS PREFIX
0 3 /src/test/fit_bin_parallel_chunk0
3 3 /src/test/fit_bin_parallel_chunk1
6 2 /src/test/fit_bin_parallel_chunk2
8 2 /src/test/fit_bin_parallel_chunk3
```

### Stage 2 `--run-l0`

We now run the level 0 models across the genotype blocks. 
With this new feature, you can split this step across multiple machines (e.g. using a computing cluster).
You will need to pass both the master file as well as the job number when running **regenie**.
Note that the files are assumed to be written to the same directory path (in this example `/src/test/`) so you will need to make sure it exists on all machines (this is trivial if the path is a shared directory on AWS S3 for example). 
Also, **the same input genotype file that was used at Stage 1 will need to be used for each job**.

In our example, we will use a for loop to illustrate how it can be setup. We specify both the master file as well as the job number (in 1-4) in the **regenie** command.

```
for job in {1..4}; do

regenie \
  --step 1 \
  --bed /src/example/example \
  --exclude /src/example/snplist_rm.txt \
  --covarFile /src/example/covariates.txt.gz \
  --phenoFile /src/example/phenotype_bin.txt.gz \
  --remove /src/example/fid_iid_to_remove.txt \
  --bsize 100 \
  --bt \
  --gz \
  --out /src/test/fit_bin_l0 \
  --run-l0 /src/test/fit_bin_parallel.master,$job

done
```

This will create 4 set of files (separate files per trait) which contain the level 0 predictions. Note that the file prefix corresponds to that written in the master file.

```
ls /src/test/fit_bin_parallel_chunk*

/src/test/fit_bin_parallel_chunk0_l0_Y1
/src/test/fit_bin_parallel_chunk0_l0_Y2
/src/test/fit_bin_parallel_chunk1_l0_Y1
/src/test/fit_bin_parallel_chunk1_l0_Y2
/src/test/fit_bin_parallel_chunk2_l0_Y1
/src/test/fit_bin_parallel_chunk2_l0_Y2
/src/test/fit_bin_parallel_chunk3_l0_Y1
/src/test/fit_bin_parallel_chunk3_l0_Y2
```

### Stage 3 `--run-l1`

We now run the level 1 models where we specify the master file which will be used to retrieve the files containing the level 0 predictions.

```
regenie \
  --step 1 \
  --bed /src/example/example \
  --exclude /src/example/snplist_rm.txt \
  --covarFile /src/example/covariates.txt.gz \
  --phenoFile /src/example/phenotype_bin.txt.gz \
  --remove /src/example/fid_iid_to_remove.txt \
  --bsize 100 \
  --bt \
  --gz \
  --out /src/test/fit_bin_l1 \
  --run-l1 /src/test/fit_bin_parallel.master
```

This will generate the LOCO PRS needed for Step 2 of **regenie** (for each trait), where the file name will be determined by the `--out` argument. 
By default, the level 0 prediction files are deleted at the end of Step 1 (but the master file is **not** deleted). If you want to keep these files, you can use `--keep-l0`.

```
ls /src/test/fit_bin_l1*

/src/test/fit_bin_l1_1.loco.gz  
/src/test/fit_bin_l1_2.loco.gz  
/src/test/fit_bin_l1.log  
/src/test/fit_bin_l1_pred.list
```