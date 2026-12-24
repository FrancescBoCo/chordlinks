# ChordLinks

Web per compondre amb guitarra, ukelele i piano mentre aprens música: [chordlinks.einesobertes.cat](https://chordlinks.einesobertes.cat).

Es fa en cinc passos: base, acords, idea, ritme i cançó. En català, castellà i anglès.

## Fitxers

- `index.html`: tota l'app (un sol fitxer, sense dependències, amb el sistema de disseny Radix Themes replicat en CSS).
- `icons/` i `manifest.json`: icona i dades per instal·lar-la al mòbil o a l'ordinador.

La cançó es desa només al navegador de cadascú; no s'envia enlloc.

## Publicar amb GitHub Pages

Settings → Pages → Deploy from a branch → `main` / root. El fitxer `CNAME` ja apunta a `chordlinks.einesobertes.cat`; al DNS cal un registre CNAME de `chordlinks` cap a `francescboco.github.io`.
