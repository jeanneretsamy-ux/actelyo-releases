# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 04 h 12, heure de Paris.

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

- `batch1-build-apk.ps1` (PID 20768, 14 min). Whisper terminé pour les deux architectures. Moteur de texte x86_64 terminé, ARM64 en cours. Les trois bibliothèques recompilées ne contiennent plus de chemin de profil Windows.
- Le premier lancement depuis l’icône a planté. L’optimiseur avait renommé RustWebView. Les nouvelles règles protègent les classes natives. Le contrôle rejette le paquet défectueux et identifie trois classes manquantes.
- TypeScript et les 11 tests d’empaquetage sont passés. La nouvelle recette exige l’autorisation Android par tap, une actualisation confirmée par le serveur et une vérification du profil après mise à jour. Nouveau lancement encore à vérifier. Aucun APK publié.

## Accès distant Tailscale PC 32 Go

En attente PC 32 Go / téléphone. Tailscale installé, service actif, connexion non établie au dernier contrôle. IP Tailscale indisponible. Scripts et notice déposés, 4 tests Rust et 2 tests Python réussis. Aucune preuve QA-Tailscale-Report.json pour le moment.

## Décisions ou actions attendues de Samy

- Pour le test distant, connecter Tailscale sur le PC 32 Go puis activer le VPN sur le téléphone avec le même compte. Aucun secret à transmettre.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
