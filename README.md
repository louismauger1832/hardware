# Suivi prix hardware (AM4 / DDR4)

Relevés automatiques LDLC, Materiel.net et Rue du Commerce (Europe/Paris) pour les **achats restants uniquement** : carte mère micro-ATX AM4, alimentation 550 W, boîtier à grande capacité de disques durs sans hot-swap. Voir `CLAUDE.md` (consigne permanente). Amazon n'est pas suivi (voir le rappel dans le rapport).

- `config/products.csv` : composants suivis (catégorie, caractéristique, requête, filtres regex)
- `data/prices.csv` : historique des prix. **Append uniquement, ne jamais modifier ni supprimer de lignes.**
- `data/runs.csv` : statut de chaque relevé par boutique (`ok`, `partiel`, `alerte_0_produit`, `erreur`)
- `docs/index.html` : rapport généré (total des achats restants, graphique par composant, stats 7 j / 30 j)

Lancer à la main :

    pip install -r requirements.txt
    python3 collect.py && python3 report.py

Limites connues : seule la première page de résultats est lue ; une offre marketplace n'est retenue que si aucune offre directe n'existe (colonne `marketplace`) ; les prix hors livraison.
