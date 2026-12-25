---
description: Règle de remboursement obligatoire pour tout item supprimé dans Foyer AFK
---

# Règle — Items supprimés & remboursement des sauvegardes

À chaque fois qu'un item achetable du jeu **Foyer AFK** (amélioration permanente, power-up, effet d'écran, cosmétique du chat, variante prestige, ou tout autre contenu vendu contre des pièces) est **supprimé** ou **retiré** du jeu :

1. **Ne jamais supprimer silencieusement** son identifiant de la gestion de sauvegarde.
2. **Ajouter obligatoirement cet item dans la liste des items supprimés à rembourser** (registre centralisé, ex. `DEPRECATED_ITEMS_REFUND`), en précisant :
   - Son identifiant / chemin exact dans la sauvegarde (ex. `effects.<id>`, `upgrades.<id>`, `cat.owned.<id>`).
   - Sa catégorie et son nom lisible (affiché au joueur dans la notification de remboursement).
   - Le montant de remboursement en pièces (prix payé ou formule de calcul équivalente).
3. **Lors du chargement ou de l'import d'une sauvegarde** contenant un ou plusieurs items présents dans cette liste :
   - Rembourser automatiquement le joueur en ajoutant la somme correspondante à `state.coins`.
   - Supprimer les entrées obsolètes de la sauvegarde après crédit pour éviter tout double remboursement.
   - Afficher une notification claire (toast) récapitulant les items remboursés et le total crédité.
4. **Conserver `SAVE_KEY` (`foyer_afk_clean_v1`) et `IDB_NAME` (`FoyerAFK_DB`)** pour garantir la compatibilité des anciennes sauvegardes.
