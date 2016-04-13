An atlas consists of a NIfTI image and optionally an accompanying CSV-file of the following format:

```
<pixel value>,<region name>
```

Both files must carry the same name, apart from the file extension (e.g. `atlas.nii.gz` and `atlas.csv`), and must be located in the globally configured atlas directory.