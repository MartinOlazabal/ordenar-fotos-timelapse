# Ordenar fotos para timelapse

Tenía un montón de fotos de un timelapse mezcladas y con nombres al azar. Ningún programa las levantaba en orden, porque se fijan en el nombre y no en la fecha en que se sacaron.

Este script lee la fecha de cada foto en sus metadatos (EXIF), las ordena de la más vieja a la más nueva y las renombra `1.jpg`, `2.jpg`, `3.jpg`...

## Cómo se usa

Creá una carpeta `timelaps` en el Escritorio, poné las fotos adentro y corré:

```
pip install -r requirements.txt
python timelapsrename.py
```

No borra nada, pero los nombres originales se pierden. Si te importan, hacé una copia antes.

Si una foto no tiene fecha en los metadatos te avisa y usa la del archivo, que puede no ser la real. Pasa por ejemplo con las capturas de pantalla.

Lo hice y lo probé en Windows. Reconoce jpg, png, bmp, tiff, webp y gif.
