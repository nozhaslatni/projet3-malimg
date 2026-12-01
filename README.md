# Projet 3 – Classification de familles de malwares à partir d'images (Malimg)

Projet de deep learning pour la cybersécurité (cahier des charges n° 3). Auteure : Khouloud Bahri.

**Usage défensif et pédagogique uniquement.** Le jeu Malimg ne contient que des images PNG déjà produites. Aucun programme malveillant n'est exécuté ni manipulé, aucun réseau n'est scanné.

## Contenu du dossier

| Fichier ou dossier | Rôle |
|---|---|
| `Malware_Image_Classification_projet.ipynb` | Notebook exécuté (code, explications, résultats, sorties) |
| `Rapport_Projet3_Malimg.pdf` | Rapport |
| `requirements.txt` | Bibliothèques et versions |
| `environment_versions.txt` | Versions exactes de l'exécution de référence |
| `reference_results/` | Tableaux (CSV), historiques (JSON), figures (PNG) et prédictions de l'exécution du 30 novembre 2026 |

## Ce que fait le projet

1. Exploration du jeu (25 familles, très déséquilibré).
2. Nettoyage : 895 doublons exacts retirés (9 339 → 8 444 images), images en niveaux de gris 64×64.
3. Découpage 70 / 15 / 15 % **par groupes de quasi-doublons**, avec audit de fuite (3,6 % des images de test ont un quasi-doublon dans l'entraînement, contre 29,0 % avec un découpage aléatoire).
4. Petit CNN de base, puis MobileNetV2 (extraction, puis fine-tuning).
5. Évaluation sur le test, utilisé une seule fois : F1 macro, PR-AUC, FPR, matrices de confusion.
6. Grad-CAM, robustesse (redimensionnement, bourrage simulé), variation selon le découpage.

## Résultats (test, 23 familles évaluées ; exécution du 30 novembre 2026)

| Modèle | F1 macro | Exactitude | FPR moyen |
|---|---|---|---|
| CNN de base | 0,948 | 0,979 | 0,0010 |
| MobileNetV2 (fine-tuning) | 0,850 | 0,850 | 0,0070 |

- Deux familles (Autorun.K, Yuner.A) sont exclues de l'évaluation : elles deviennent une seule image distincte à 64×64.
- Le fine-tuning n'a pas amélioré MobileNetV2 sur la validation.
- Face à un bourrage fort, MobileNetV2 se dégrade moins que le CNN ; face au redimensionnement, aucun avantage net.
- Les résultats varient d'une exécution à l'autre (CNN : 0,891 le 28 novembre, 0,948 le 30 novembre). Voir le rapport, sections 5 et 9.
- Le bourrage est **simulé sur les images** : ce n'est pas un vrai bourrage de fichier (rapport, section 8).

## Reproduire les résultats

1. Ouvrir le notebook dans Google Colab (Exécution → Modifier le type d'exécution → GPU T4).
2. Créer un jeton Kaggle (Kaggle → Settings → API → Create New Token).
3. Exécution → Redémarrer la session et tout exécuter. Autoriser Google Drive si demandé.
4. À l'étape 2, coller le jeton dans la zone masquée. **Il n'est jamais écrit dans le notebook.**
5. Attendre la fin de l'exécution (quelques minutes de GPU plus le téléchargement du jeu, environ 1,1 Go).

Les résultats sont écrits dans `results_notebook/`. Pour comparer une nouvelle exécution à la référence, placer le dossier `reference_results/` à côté du notebook : la cellule de la section 12 affiche les écarts. Un écart de ±0,03 de F1 macro est considéré comme normal ; les deux exécutions déjà faites diffèrent davantage pour le CNN.

Réglages en tête de notebook : graine 42 ; `QUICK=True` pour un essai très rapide ; `RUN_MULTI_SPLIT` et `RUN_PADDING_ORIGINAL` pour les deux expériences optionnelles.

## Données et licence

Jeu **Malimg** (Nataraj et al., 2011), version Kaggle `ikrambenabd/malimg-original`. Licence : voir la page Kaggle du jeu. Le jeu de données et les modèles entraînés ne sont pas inclus dans ce dossier.

## Limites principales

Bourrage simulé ; contrôle des quasi-doublons approximatif ; jeu ancien et petites familles ; une seule exécution par modèle présentée ; échec de MobileNetV2 sur Instantaccess sans cause identifiée ; aucune garantie face à un auteur de malware adaptatif. Détails dans le rapport, section 10.
