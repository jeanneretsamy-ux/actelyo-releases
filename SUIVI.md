# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 02 h 16, heure de Paris.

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

- `batch1-build-apk.ps1` (PID 4884, 19 min). Interface générée et 132 tests préalables réussis après correction de la configuration CSS.
- `cargo build --target x86_64-linux-android --release` (PID 24408, 16 min 38 s). Le journal mentionne 146 des 284 paquets de la cible. Ce nombre ne mesure pas le temps restant. ARM64 puis assemblage à suivre.
- Whisper et llama.cpp compilés pour les deux architectures. Pilote de recette versionné. Configuration VPN importée et autorité de confiance vérifiée sur l’émulateur Android 35, actuellement arrêté.
- `python -m legal_link.ingress` (PID de lancement 23112, 53 min). Test isolé du relais, du SSO et du modèle local ensemble en 56,1 s. Connexion depuis le téléphone à tester.
- 35 contrôles de publication réussis sur 35. Téléchargement anonyme du tableau vérifié par SHA-256. Aucun APK publié.

## Décisions ou actions attendues de Samy

- Aucune intervention requise pour le démarrage de la recette Android sur émulateur.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
