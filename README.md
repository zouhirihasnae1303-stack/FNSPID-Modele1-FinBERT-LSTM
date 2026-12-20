
# Modèle 1 (P1) — FinBERT + LSTM

Prévision du rendement de la séance suivante, r(t+1), pour Intel, AMD, Micron et Qualcomm, à partir des prix et des titres de news du dataset FNSPID (2018–2023).

## Contenu
- `M1_FinBERT_LSTM.ipynb` : pipeline complet (audit, prétraitement, FinBERT gelé, modèle LSTM à deux branches, expériences, évaluation).

## Lancer le notebook
1. Ouvrir le notebook dans Google Colab (bouton en haut du fichier).
2. Placer `FNSPID_Semiconductors.zip` dans `MyDrive/FNSPID_M1/data/raw/`.
3. Exécution → Tout exécuter.

## Résultat principal
Sur le test 2023, le meilleur modèle (FinBERT–LSTM Multi-Stock, toutes les news) obtient un RMSE de 2,4156 % contre 2,4218 % pour la prévision nulle. Le gain n'est pas significatif (test de Diebold-Mariano, p = 0,18).


