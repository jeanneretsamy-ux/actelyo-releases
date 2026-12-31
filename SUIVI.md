# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 01 h 49, heure de Paris.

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

- `batch1-build-mobile.ps1` (PID 21248, 30 min 36 s). Whisper compilé pour les deux architectures. llama.cpp compilé pour x86_64, étape 49/77 pour ARM64.
- `emulator.exe -avd ActelyoQA35` (PID 9916, 4 min). Redémarrage en 98,1 s. Client VPN installé dans l’émulateur. Configuration par l’interface en cours.
- `python -m legal_link.ingress` (PID de lancement 23112, 26 min). Le relais local accepte le certificat d’essai et refuse l’accès sans certificat. Connexion du téléphone au serveur à tester.
- Démarrage isolé du SSO et du relais vérifié. Chargement du modèle local de recette en 62 s lors d’un essai séparé.
- 35 contrôles de publication réussis sur 35. Téléchargement anonyme du tableau vérifié par SHA-256. Aucun APK publié.

## Décisions ou actions attendues de Samy

- Aucune intervention requise pour le démarrage de la recette Android sur émulateur.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
