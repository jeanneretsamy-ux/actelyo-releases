# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 06 h 08, heure de Paris.

**Canal public de préversion temporaire — signature optionnelle.** La vente passera par le portail client Actelyo, avec compte, licence Ed25519 et téléchargement temporaire depuis un stockage privé. Ce dépôt sera retiré lors de la mise en vente.

| Produit | État | Version visée | Tag prévu | Téléchargement public | SHA-256 vérifié après téléchargement | Parcours en vrais clics réussis |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Legal Link Mobile | En cours | 0.2.10 | legallink-v0.2.10-rc1 | Aucun | Non | 4/5 |
| 2. Actelyo ERP | En attente | 1.8.6 | erp-v1.8.6-rc1 | Aucun | Non | 0/7 |
| 3. Actelyo Law Harness | En attente | 2026.12.1 | law-v2026.12.1-rc1 | Aucun | Non | 0/6 |
| 4. Actelyo LLM Studio | En attente | 3.0.44 | studio-v3.0.44-rc1 | Aucun | Non | 0/5 |
| 5. Actelyo RAG Desktop | En attente | 1.0.7 | rag-v1.0.7-rc1 | Aucun | Non | 0/5 |

Chaque fraction compte les parcours validés sur le logiciel installé. Les essais sur les sources et les simulations sont exclus. Un dernier essai sur le fichier téléchargé est obligatoire.

## Actions en cours à l’instant T

- APK universel 0.2.10 installé et comparé par SHA-256. Démarrage depuis l’icône, permission Android et navigation dans cinq écrans vérifiés. Le plantage du premier APK est corrigé sur Android 35.
- Création d’un dossier et import d’un document fictif par le sélecteur Android. Après retrait de l’original, la recherche a retrouvé le texte dans la copie chiffrée, puis de nouveau après arrêt complet et relance par l’icône.
- Import par le sélecteur Android, suppression de la copie temporaire, validation du tunnel WireGuard et du certificat, puis connexion à Keycloak avec retour vérifié dans l’application. Les saisies d’identité sont exclues des vidéos.
- Le texte saisi est revenu à l’identique après changement d’onglet et actualisation depuis le cabinet. Le modèle a ajouté un détail absent du message. La synthèse reste à qualifier. Aucune action déléguée.
- Paquet de mise à jour compilé et vérifié. Au premier essai, le document a été retrouvé mais le bouton de navigation était hors écran. Cet essai incomplet est conservé.
- `android_taps.py --phase prepare-upgrade` (PID 396, 3 min) recrée le dossier et importe le profil pour rejouer la mise à jour. `batch1-qa-transport.py` (PID 29636, 9 min) assure la liaison avec le cabinet de test isolé. Aucun APK publié.

## Accès distant Tailscale PC 32 Go

En attente PC 32 Go / téléphone. Tailscale installé, service actif, connexion non établie au dernier contrôle. IP Tailscale indisponible. Scripts et notice déposés, 4 tests Rust et 2 tests Python réussis. Aucune preuve QA-Tailscale-Report.json pour le moment.

## Décisions ou actions attendues de Samy

- Pour le test distant, connecter Tailscale sur le PC 32 Go puis activer le VPN sur le téléphone avec le même compte. Aucun secret à transmettre.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
