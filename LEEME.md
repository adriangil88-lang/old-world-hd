# old-world-hd — originales del mod a máxima calidad (sin recodificar)
Mallas (.obj) y texturas (.jpg/.png) del mod de Tabletop Simulator que usa el juego Warhammer: The Old World (repositorio old-world), extraídas tal cual de los .7z con tools/un7z.py.
- originales/mallas, originales/texturas; MANIFIESTO.json (ruta, tamaño, SHA-256).
- Ficheros que el juego referencia pero que NO venían en los .7z entregados: 294 de 641 claves; no están aquí.

## Contenido (v914)
- originales/mallas, originales/texturas: miniaturas de unidades (347 ficheros).
- originales/terreno: mallas y texturas de los terrenos del juego (45).
- originales/escenografia: paquetes Unity (.unity3d) de la escenografía referenciados por el mod (360).
- originales/cartas: hojas de cartas (FaceURL de los mazos) del mod (323).
Los que no venían en los .7z se descargaron del CDN de Steam con las URL de los JSON del mod (MANIFIESTO.json los marca con «origen»).
Siguen sin existir 13 ficheros (6 de miniaturas y 7 de escenografía): devuelven 404 en el CDN (retirados). Lista con URL en FALTANTES.tsv.
Extractor de .7z: tools/un7z.py del repositorio old-world.
