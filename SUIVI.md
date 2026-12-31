# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 01 h 01, heure de Paris.

**Canal public de préversion temporaire — signature optionnelle.** La vente passera par le portail client Actelyo, avec compte, licence Ed25519 et téléchargement temporaire depuis un stockage privé. Ce dépôt sera retiré lors de la mise en vente.

| Produit | État | Version visée | Tag prévu | Téléchargement public | SHA-256 vérifié après téléchargement | Parcours en vrais clics réussis |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Legal Link Mobile | Préparation du poste | 0.2.10 | legallink-v0.2.10-rc1 | Aucun | Non | 0/5 |
| 2. Actelyo ERP | En attente | 1.8.6 | erp-v1.8.6-rc1 | Aucun | Non | 0/7 |
| 3. Actelyo Law Harness | En attente | 2026.12.1 | law-v2026.12.1-rc1 | Aucun | Non | 0/6 |
| 4. Actelyo LLM Studio | En attente | 3.0.44 | studio-v3.0.44-rc1 | Aucun | Non | 0/5 |
| 5. Actelyo RAG Desktop | En attente | 1.0.7 | rag-v1.0.7-rc1 | Aucun | Non | 0/5 |

Chaque fraction compte les parcours validés sur le logiciel installé. Les essais sur les sources et les simulations sont exclus. Un dernier essai sur le fichier téléchargé est obligatoire.

## Actions en cours à l’instant T

- Espace libre mesuré à 23,76 Go, contre 3,85 Go au départ. Le seuil de 25 Go a été franchi puis l’espace disponible a diminué. Récupération d’une marge avant compilation.
- `python batch1-clean-partial.py` (PID 13676, 3 min 35 s) et `python batch1-clean-libonly.py` (PID 25848, 12 s) retirent les anciens fichiers de fabrication vérifiés. `python batch1-check-libimage.py` (PID 16968, 49 s) vérifie les bibliothèques de banc.
- Arbre de livraison mobile contrôlé, accélération matérielle WHPX disponible. Aucun essai Android qualifié à cette heure.
- Politique de préversion poussée pour revue. 35 tests sur 35 réussis. Téléchargement anonyme du tableau vérifié par SHA-256.

## Décisions ou actions attendues de Samy

- Aucune intervention requise pour le démarrage de la recette Android sur émulateur.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
