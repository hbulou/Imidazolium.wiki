```xyz2blender.py``` est un script Python qui utilise l'API bpy de Blender pour construire une scène (sphères pour les atomes, cylindres pour les liaisons, plans colorés pour les cycles) à partir d'un fichier ```xyz```. La scène est sauvegardée dans un fichier ```.blend``` — à exécuter avec Blender lui-même.

```bash
blender --background --python xyz_to_blender.py --  7QImC1/opt-7QImC1.xyz 7QImC1/opt-7QImC1.blend
```

```bash
bulou@lawrence:~/ownCloud/Notebooks/Imidazolium/Home/results$ blender --background --python xyz_to_blender.py --  7QImC1/opt-7QImC1.xyz 7QImC1/opt-7QImC1.blend
Blender 5.2.1 LTS (hash 9e2066aef7ef built 2026-08-25 02:12:34)
28 atomes, 30 liaisons, 3 cycle(s) détecté(s)
/home/bulou/ownCloud/Notebooks/Imidazolium/Home/results/xyz_to_blender.py:168: DeprecationWarning: 'Material.use_nodes' is expected to be removed in Blender 6.0
  mat.use_nodes = True
Info: Saved as "opt-7QImC1.blend"
Fichier sauvegardé : 7QImC1/opt-7QImC1.blend

Blender quit

```