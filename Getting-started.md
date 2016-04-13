This page contains walkthroughs for common use cases of the albo program.

## First use

On first use, you need to configure albo in the configuration file
`~/.config/albo/albo.conf`. The follwing paths need to be set:

| Variable | Description |
|----------|-------------|
|`cache_dir`| Temporary files used during program execution. |
|`output_dir` | Output files.|
|`classifier_dir`| Classifiers files.|
|`standardbrain_dir`| Standardbrains for sequences T1, T2 and FLAIR.|
|`atlas_dir`| Atlases, consisting of a `.nii[.gz]` atlas file and a `.csv` label file.|

Then, you can use the command `albo list` to print a list of all classifiers
that have been found, along with the sequence identifiers they use. Let's assume
there is one entry in the list like they following:

```shell
classifier_flair_t1        MR_Flair, MR_T1
```

This means that there is a classifier in the classifier directory that uses the
FLAIR and T1 sequences, and identifies them as `MR_Flair` and `MR_T1`,
respectively. When you run the program, you need to annotate the sequence files
with these identifiers, in order for the program to be able to select an
appropriate classifier. Additionally, a *case identifier* is needed. Run the
program with the following command:

```shell
albo run --id example-case MR_Flair:path/to/flair MR_T1:path/to/t1
```

The program will then perform various preprocessing steps and automatic lesion
segmentation. The resulting mask is then registered onto a standardbrain.
Finally, for each atlas found in the atlas directory, the overlap with the atlas
regions is calculated and written to a `.csv` file.

After successful completion, you can find the output files in a subfolder of the
previously configured output directory, named after the case identifier you used.

## Overlap recalculation

Assuming you later add a new atlas to the atlas directory, you can recalculate
the overlap for all cases in the output directory, that were successfully processed,
by running the follwing command:

```shell
albo update
```
