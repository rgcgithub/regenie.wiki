## Overview

Starting from Regenie v1.0.7, we have enabled the option to run the level 0 models in Step 1 of **regenie** over multiple machines. More precisely, each machine will only process a subset of the genotype blocks at level 0. 


The implementation proceeds in 3 stages:
 * Stage 1 : use `--split-l0` to create a master file which will inform **regenie** on how to split the genotype data into blocks 
 * Stage 2 : use `--run-l0` to run the level 0 models in parallel
 * Stage 3 : use `--run-l1` to finish the whole genome regression step using all of the resulting level 0 predictions

Below is an overview of how it works

***

[[https://github.com/rgcgithub/regenie/blob/master/docs/docs/img/Regenie_parallel_L0.svg|alt=overview]]

***


This tutorial gives an example of this feature using data in the `example/` folder of the **regenie** source directory. The dataset has 2 binary phenotypes which will both be analyzed in **regenie**. We will start from the following command in all stages, and we will use 4 jobs to run level 0.
```
> njobs=4
> base_command="regenie \
    --step 1 \
    --bt \
    --loocv \
    --covarFile /src/example/covariates.txt.gz \
    --phenoFile /src/example/phenotype_bin.txt.gz \
    --remove /src/example/fid_iid_to_remove.txt \
    --bsize 100 \
    --gz"
```

### Stage 1 `--split-l0`

We only specify a file prefix `/src/test/fit_bin_parallel`, which will be used to create a master file (it will also set the prefix of the level 0 prediction files), as well as the number of jobs <img src="https://latex.codecogs.com/gif.latex?K=4"/> to run the level 0 models. 

In practice, <img src="https://latex.codecogs.com/gif.latex?K"/> can be determined based on how many machines are available to the user (note that it cannot be greater than the total number of genotype blocks; if greater, it will be set to the number of genotype blocks).

Note in this example, we specify variants in the genotype file to ignore for Step 1 (using `--exclude`; this is optional).
```
> $base_command \
    --bed /src/example/example \
    --exclude /src/example/snplist_rm.txt \
    --out /src/test/fit_bin_l0 \
    --split-l0 /src/test/fit_bin_parallel,$njobs
```

The master file created `/src/test/fit_bin_parallel.master` contains a header line with the total number of analyzed variants in Step 1 and the block size, followed by <img src="https://latex.codecogs.com/gif.latex?K"/> rows (i.e. one for each job). Hence, the master file outputted from the example above contains 5 rows.

It has 3 columns which consist of a file prefix which will be used when writing the level 0 predictions to disk, the number of blocks to run and the number of variants in the blocks. 

```console
> cat /src/test/fit_bin_parallel.master

994 100
/src/test/fit_bin_parallel_job1 3 300
/src/test/fit_bin_parallel_job2 3 300
/src/test/fit_bin_parallel_job3 2 200
/src/test/fit_bin_parallel_job4 2 194

```

Additionally, <img src="https://latex.codecogs.com/gif.latex?K"/> files are written which contain the list of variant IDs analyzed in each job. The prefix in the master file is used to create these files.

```console
> wc -l /src/test/fit_bin_parallel_job*.snplist

300 /src/test/fit_bin_parallel_job1.snplist
300 /src/test/fit_bin_parallel_job2.snplist
200 /src/test/fit_bin_parallel_job3.snplist
194 /src/test/fit_bin_parallel_job4.snplist
``` 

### Stage 2 `--run-l0`

With this new Regenie version, you can run the level 0 models parallelizing  across <img src="https://latex.codecogs.com/gif.latex?K=4"/> machines (e.g. using a computing cluster).
For each machine, you will need to copy both the master file as well as the corresponding variant list file (*.snplist). 
Note that the files are assumed to be written to the same directory path (in this example `/src/test/`) so you will need to make sure the exists on all machines (this is trivial if the path is a shared directory on AWS S3 for example). 
As for the genotype file, you can either copy the full genotype file on each machine or you can create a subset genotype file using the variant list files obtained for each job. 


In our example, we will use a for loop to illustrate how it can be setup (i.e. after the appropriate files have been transferred on each machine). We specify both the master file as well as the job number (in 1-<img src="https://latex.codecogs.com/gif.latex?K"/>) in the **regenie** command. *Note that we don't use `--exclude` anymore since a variant list is provided for each job*

```
> for job in $(seq 1 $njobs); do

    $base_command \
      --bed /src/example/example \
      --out /src/test/fit_bin_l0_$job \
      --run-l0 /src/test/fit_bin_parallel.master,$job

done
```

This will create 4 sets of files (separate for each trait) which contain the level 0 predictions. Note that the file prefix corresponds to that written in the master file.

```console
> ls /src/test/fit_bin_parallel_job*l0*

/src/test/fit_bin_parallel_job1_l0_Y1
/src/test/fit_bin_parallel_job1_l0_Y2
/src/test/fit_bin_parallel_job2_l0_Y1
/src/test/fit_bin_parallel_job2_l0_Y2
/src/test/fit_bin_parallel_job3_l0_Y1
/src/test/fit_bin_parallel_job3_l0_Y2
/src/test/fit_bin_parallel_job4_l0_Y1
/src/test/fit_bin_parallel_job4_l0_Y2
```

### Stage 3 `--run-l1`

We now run the level 1 models where we specify the master file which will be used to retrieve the files containing the level 0 predictions. *Note that the full genotype file has to be specified (including --exclude/--extract if it was used in Stage 1)*

```
> $base_command \
    --bed /src/example/example \
    --exclude /src/example/snplist_rm.txt \
    --out /src/test/fit_bin_l1 \
    --run-l1 /src/test/fit_bin_parallel.master
```

This will generate the LOCO PRS needed for Step 2 of **regenie** (for each trait), where the file name will be determined by the `--out` argument. 
By default, both the variant list and level 0 prediction files are deleted at the end of Step 1 (but the master file is **not** deleted). If you want to keep these files, you can use `--keep-l0`.

```console
> ls /src/test/fit_bin_l1*

/src/test/fit_bin_l1_1.loco.gz  
/src/test/fit_bin_l1_2.loco.gz  
/src/test/fit_bin_l1.log  
/src/test/fit_bin_l1_pred.list
```

To further speed up this step, you can add option `--l1-phenoList` (e.g. `--l1-phenoList Height,BMI,LDL`) to run the level 1 models only for a subset of the phenotypes when using `--run-l1` (available in version 3.1). This can be very useful for binary traits where you can split the level 1 ridge logistic regressions across groups of traits. If you are using this option on a shared file system, you need to use a different output prefix (in `--out`) for each level 1 run to avoid the 'pred_list' output files getting overwritten. Also, if you were using `--phenoCol/--phenoColList`, you should retain these options to ensure the correct set of samples are used in the level 1 runs.

***

A summary of the inputs/outputs at each stage is shown in the table below. *Note that at all stages, the same phenotype file (and phenotypes) must be used as input*

[[https://github.com/rgcgithub/regenie/blob/master/docs/docs/img/Regenie_parallel_L0_table.png|alt=overview_table]]
