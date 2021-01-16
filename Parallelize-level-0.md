## Overview

Starting from Regenie v1.0.7, we have enabled for the level 0 models in step 1 of **regenie** to be run over multiple machines. This tutorial will give an example on how to do that using example data in the `example/` folder of the **regenie** source directory. The implementation proceeds in 3 phases:
 * Phase 1 : use `--split-l0` to create a master file which will inform **regenie** on how to split the blocks 
 * Phase 2 : use `--run-l0` to run the level 0 models (over genotype blocks) in parallel on multiple machines
 * Phase 3 : use `--run-l1` to finish the whole genome regression step using the level 0 predictions

### Phase 1

We use the following command where we specify the prefix `/docker/test/fit_bin_parallel` which will be used to write both the master file and the level 0 predictions, as well as the number of jobs `4` that will be used to run the level 0 models.

```
regenie \
  --step 1 \
  --bed /docker/example/example \
  --exclude /docker/example/snplist_rm.txt \
  --covarFile /docker/example/covariates.txt.gz \
  --phenoFile /docker/example/phenotype_bin.txt.gz \
  --remove /docker/example/fid_iid_to_remove.txt \
  --bsize 100 \
  --bt \
  --gz \
  --split-l0 /docker/test/fit_bin_parallel,4 \
  --out /docker/test/fit_bin_l0
```

The master file created `/docker/test/fit_bin_parallel.master` contains a row for each job in addition to a header row. Hence, the one from the example above contains 5 rows.

There are 3 columns which consist of the starting block for the job, the number of blocks to run and the file prefix which will be used when writing the level 0 predictions to disk.
```
cat /docker/test/fit_bin_parallel.master

START NBLOCKS PREFIX
0 3 /docker/test/fit_bin_parallel_chunk0
3 3 /docker/test/fit_bin_parallel_chunk1
6 2 /docker/test/fit_bin_parallel_chunk2
8 2 /docker/test/fit_bin_parallel_chunk3
```

### Phase 2

We will now run the level 0 models on multiple machines (here we will use a for loop to illustrate how it can be setup).
We now specify the master file as the argument to `--run-l0` as well as the job number (here using bash variable $job).

```
for job in {1..4}; do

regenie \
  --step 1 \
  --bed /docker/example/example \
  --exclude /docker/example/snplist_rm.txt \
  --covarFile /docker/example/covariates.txt.gz \
  --phenoFile /docker/example/phenotype_bin.txt.gz \
  --remove /docker/example/fid_iid_to_remove.txt \
  --bsize 100 \
  --bt \
  --gz \
  --run-l0 /docker/test/fit_bin_parallel.master,$job \
  --out /docker/test/fit_bin_l0

done
```

This will create 4 set of files (separate files per trait) which contain the level 0 predictions and where the file prefix corresponds to the one set in the master file.

```
ls /docker/test/fit_bin_parallel_chunk*

/docker/test/fit_bin_parallel_chunk0_l0_Y1
/docker/test/fit_bin_parallel_chunk0_l0_Y2
/docker/test/fit_bin_parallel_chunk1_l0_Y1
/docker/test/fit_bin_parallel_chunk1_l0_Y2
/docker/test/fit_bin_parallel_chunk2_l0_Y1
/docker/test/fit_bin_parallel_chunk2_l0_Y2
/docker/test/fit_bin_parallel_chunk3_l0_Y1
/docker/test/fit_bin_parallel_chunk3_l0_Y2
```

### Phase 3

We now run the level 1 models, using the master file to identify the location of the level 0 predictions.

```
regenie \
  --step 1 \
  --bed /docker/example/example \
  --exclude /docker/example/snplist_rm.txt \
  --covarFile /docker/example/covariates.txt.gz \
  --phenoFile /docker/example/phenotype_bin.txt.gz \
  --remove /docker/example/fid_iid_to_remove.txt \
  --bsize 100 \
  --bt \
  --gz \
  --run-l1 /docker/test/fit_bin_parallel.master \
  --out /docker/test/fit_bin_l1
```

This will generate the LOCO PRS needed for step 2. By default, the level 0 prediction files will be deleted at the end of step 1 (the master file is not deleted). If you want to keep these files, you can use `--keep-l0`.

```
ls /docker/test/fit_bin_l1*

/docker/test/fit_bin_l1_1.loco.gz  
/docker/test/fit_bin_l1_2.loco.gz  
/docker/test/fit_bin_l1.log  
/docker/test/fit_bin_l1_pred.list
```