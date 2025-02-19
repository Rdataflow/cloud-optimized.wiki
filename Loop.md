# Windows: cmd.exe

```cmd
FOR %f IN ("C:\path\to\folder\*.tif") DO (
  gdal_translate -of COG  [... params ...]  %f C:\path\to\output\%~nf.tif
)
```

# Linux: bash

```bash
for f in /path/to/folder/*.tif
  do gdal_translate -of COG  [... params ...]  $f /path/to/output/$(basename -s .tif $f).tif
done
```