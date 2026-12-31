# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 03 h 00, heure de Paris.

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

- `batch1-build-apk.ps1` (PID 4884, 1 h 03). Bibliothèque x86_64 compilée en 47 min 15 s. Après refus du lien symbolique Windows, la vérification de l’interface et la copie de la bibliothèque ont réussi.
- `cargo build --target aarch64-linux-android --release` (PID 27520, 12 min 27 s). Le journal ARM64 mentionne 143 paquets de la liste de 284. Ce nombre ne mesure pas le temps restant.
- Menu Dossiers de préversion versionné et vérifié par TypeScript et Vite. Prochaine vérification sur les deux architectures après réassemblage, puis essais par gestes Android.
- Tunnel WireGuard de test établi lors du contrôle préalable. 132 tests préalables de l’application et 35 contrôles de publication réussis. Aucun APK publié.

## Accès distant Tailscale PC 32 Go

En attente PC 32 Go / téléphone. Le PC répond. Tailscale absent au dernier relevé, aucun téléphone physique connecté. IP Tailscale indisponible. Scripts et notice déposés, 4 tests Rust et 2 tests Python réussis. Aucune preuve QA-Tailscale-Report.json pour le moment.

## Décisions ou actions attendues de Samy

- Pour le test distant, installer Tailscale sur le PC 32 Go et le téléphone, connecter les deux appareils au même compte et activer le VPN Android. Aucun secret à transmettre.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
