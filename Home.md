Welcome to the Kapp wiki!


algorithme de "mise à plat" pour transformer une géométrie spatiale en un dessin topologique standard (avec les angles à 120°, les doubles liaisons dessinées par deux traits parallèles, etc.).


# Optimisation structurale avec ORCA
# Analyse des résultats
## Analyser la géométrie des molécules
* [Torsio finder](https://github.com/hbulou/Imidazolium/wiki/Torsion-finder)
```bash
python torsion_finder.py opt-2QImC1.xyz
```
## Afficher les spectres
 POur un tracé entre 255 nm et 345 nm
```bash
~/src/ORCA/orca_6_1_1_linux_x86-64_shared_openmpi418_nodmrg/orca_mapspc spectre-7QImC1.out ABS -x03.594 -x14.862 -eV -n400 -w0.5
```
# Fichiers générés
* *.out.abs.dat : le spectre élargi, continu — celui à tracer directement
* *.out.abs.stk : les raies individuelles (un "bâton" par transition, énergie + intensité brute) — utile pour superposer les raies discrètes sur le spectre élargi dans le même graphique