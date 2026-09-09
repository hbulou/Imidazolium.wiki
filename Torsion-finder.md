```torsion_finder.py``` est un script qui détecte automatiquement la liaison inter-cycles.

# Algorithme
* Détecter les liaisons via les rayons covalents.
* Détecter les cycles de la molécule (via théorie des graphes — [networkx](https://networkx.org/en/)).
* Identifier automatiquement la liaison "pont" entre deux cycles distincts (celle qui n'appartient à aucun des deux cycles elle-même).
* Calculer le dièdre correct, en utilisant un atome voisin de chaque côté du pont, à l'intérieur de chaque cycle.

# Syntaxe
```bash
python torsion_finder.py opt-2QImC1.xyz
```

Si la détection échoue ou est ambiguë (molécule avec plus de 2 cycles, comme les chaînes alkyle plus longues formant accidentellement un pseudo-cycle détecté à tort, etc.), on peut forcer manuellement la liaison
```bash
python torsion_finder.py opt-2QImC1.xyz --bond 0 14
```