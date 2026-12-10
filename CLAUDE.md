# Consignes permanentes (décision de Louis du 10/12/2026, valable jusqu'à nouvel ordre)

Le site (`docs/index.html`, généré par `report.py`) ne montre **que les achats restants**, c'est-à-dire trois composants :

1. **Carte mère micro-ATX** (AM4, DDR4) : la moins chère.
2. **Alimentation 550 W** : la moins chère (pas de SFX).
3. **Boîtier à grande capacité de disques durs**, dans l'esprit d'un NAS mais **sans hot-swap** : les disques sont
   vissés sur des baies 3,5" internes fixes, bien rangés, et on ne doit pas pouvoir les débrancher depuis la façade.
   Pas de Jonsbo N4/N5 ni de boîtier à backplane. Modèles suivis : Fractal Design Define R5, Fractal Design Define 7,
   be quiet! Silent Base 802.

Les composants suivis sont dans `config/products.csv`. N'y ajoute ni CPU, ni GPU, ni RAM, ni configuration complète,
ni aucun autre onglet, sauf si Louis le redemande explicitement.

`data/prices.csv` et `data/runs.csv` sont en ajout uniquement : ne jamais modifier ni supprimer une ligne existante.
