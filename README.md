# CensoWeb

Cercador de mesa i col·legi electoral per a les eleccions del 29N a Catalunya, amb un disseny neutre (sense logotips ni colors de cap partit).

- `index.html`: pàgina completa (HTML, CSS i JS sense dependències externes).
- `qrcode.js`: generador de codis QR (Kazuhiko Arase, llicència MIT).
- `dades/index.json`: carrerer de tots els municipis de Catalunya.
- `dades/m/<codi>.json`: trams de carrer, seccions, meses i locals electorals de cada municipi.

Fonts de les dades: carrerer electoral de l'INE (juny de 2026) i publicacions oficials de meses i locals electorals del BOP.

La cerca es fa íntegrament al navegador: no s'envia ni es desa cap dada.

## Provar-ho en local

```sh
python3 -m http.server 8000
```

i obre http://localhost:8000. Cal servir-ho per HTTP (no funciona obrint el fitxer directament) perquè la pàgina carrega els JSON amb `fetch`.
