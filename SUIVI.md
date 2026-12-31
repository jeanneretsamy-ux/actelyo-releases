# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 01 h 23, heure de Paris.

**Canal public de préversion temporaire — signature optionnelle.** La vente passera par le portail client Actelyo, avec compte, licence Ed25519 et téléchargement temporaire depuis un stockage privé. Ce dépôt sera retiré lors de la mise en vente.

| Produit | État | Version visée | Tag prévu | Téléchargement public | SHA-256 vérifié après téléchargement | Parcours en vrais clics réussis |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Legal Link Mobile | En cours | 0.2.10 | legallink-v0.2.10-rc1 | Aucun | Non | 0/5 |
| 2. Actelyo ERP | En attente | 1.8.6 | erp-v1.8.6-rc1 | Aucun | Non | 0/7 |
| 3. Actelyo Law Harness | En attente | 2026.12.1 | law-v2026.12.1-rc1 | Aucun | Non | 0/6 |
| 4. Actelyo LLM Studio | En attente | 3.0.44 | studio-v3.0.44-rc1 | Aucun | Non | 0/5 |
| 5. Actelyo RAG Desktop | En attente | 1.0.7 | rag-v1.0.7-rc1 | Aucun | Non | 0/5 |

Chaque fraction compte les parcours validés sur le logiciel installé. Les essais sur les sources et les simulations sont exclus. Un dernier essai sur le fichier téléchargé est obligatoire.

## Actions en cours à l’instant T

- `batch1-build-mobile.ps1` (PID 21248, 5 min 10 s). Répertoire JNI manquant corrigé dans le script de fabrication. Bibliothèque Whisper x86_64 compilée et copiée. ARM64 en cours.
- Démarrage de l’émulateur neuf Android 35 x86_64 confirmé en 143,4 s, puis arrêt pour réserver la mémoire au compilateur. Profil d’essai privé créé.
- `python -m legal_link.ingress` (PID de lancement 23112, 33 s). Démarrage de la passerelle. VPN, certificat et SSO à vérifier depuis le mobile.
- 35 contrôles de publication réussis sur 35. Téléchargement anonyme du tableau vérifié par SHA-256. Aucun APK publié.

## Décisions ou actions attendues de Samy

- Aucune intervention requise pour le démarrage de la recette Android sur émulateur.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
