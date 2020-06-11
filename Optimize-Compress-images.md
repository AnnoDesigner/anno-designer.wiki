# How to optimize images with zopfliPNG

1. Download binary of `zopflipng` (e.g. [zopflipng-bin](https://github.com/imagemin/zopflipng-bin/blob/master/vendor/win32/zopflipng.exe))
3. Create directory `optimized` in `AnnoDesigner\icons`
2. Run command to optimize images<br/>`zopflipng.exe -m -y --iterations=500 --prefix="PREFIX FOR FILES (CAN ALSO BE A PATH)" "PATH TO REPOSITORY\AnnoDesigner\icons\*.png"`<br/><br/>
e.g. `zopflipng.exe -m -y --iterations=500 --prefix=optimized\ "C:\github\anno-designer\AnnoDesigner\icons\*.png"`