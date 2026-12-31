# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 17 h 49, heure de Paris.

**Canal public de préversion temporaire — signature optionnelle.** La vente passera par le portail client Actelyo, avec compte, licence Ed25519 et téléchargement temporaire depuis un stockage privé. Ce dépôt sera retiré lors de la mise en vente.

| Produit | État | Version visée | Tag prévu | Téléchargement public | SHA-256 vérifié après téléchargement | Parcours en vrais clics réussis |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Legal Link Mobile | Publié | 0.2.10 | [legallink-v0.2.10-rc1](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/tag/legallink-v0.2.10-rc1) | [Télécharger l’APK](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/download/legallink-v0.2.10-rc1/Legal-Link-Actelyo-Mobile-0.2.10-rc1-android.apk) | Oui | 5/5 |
| 2. Actelyo ERP | En cours | 1.8.6 | erp-v1.8.6-rc1 | Aucun | Non | 1/7 |
| 3. Actelyo Law Harness | En cours | 2026.12.1 | law-v2026.12.1-rc1 | Aucun | Non | 0/6 |
| 4. Actelyo LLM Studio | En cours | 3.0.44 | studio-v3.0.44-rc1 | Aucun | Non | 0/5 |
| 5. Actelyo RAG Desktop | En cours | 1.0.30-rc1 | rag-v1.0.7-rc1¹ | Aucun | Non | 0/5 |

Chaque fraction compte les parcours validés sur le logiciel installé. Les essais sur les sources et les simulations sont exclus. Un dernier essai sur le fichier téléchargé est obligatoire.

## Actions en cours à l’instant T

- Android 35 sur émulateur, préversion 0.2.10-rc1. Les cinq parcours locaux ont réussi. L’essai de mise à jour a retrouvé le document après installation par-dessus et le certificat après relance. La réinstallation propre a retrouvé un coffre vide.
- Les cinq fichiers publics ont été récupérés sans connexion, HTTP 200 et SHA-256 conformes. APK `d0754ab9884aa24b10655f98b29e125107617fd53f453b2652edb76eb419b4cb`. Le [rapport](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/download/legallink-v0.2.10-rc1/QA-Report.json) couvre 214 étapes, 135 captures et 30 vidéos.
- La relecture du message depuis le serveur est validée. La synthèse a ajouté une information absente du texte. La transcription et le RAG étaient indisponibles. Le téléphone physique reste à tester.
- Après téléchargement, 24 étapes de réinstallation et 26 étapes de création, import et recherche hors connexion ont réussi sur l’APK public.
- ERP 1.8.6-rc1, contrôles du paquet et des montants terminés. Les 14 864 fichiers de l’image corrigée sont vérifiés. L’installateur Inno x64 non signé de 749 734 100 octets a le même SHA-256 sur les deux postes, `ea526db31e03101a1e08b7df37b5962f20b7d40e5e98a12d4498a8ad05cae958`.
- ERP, installation réussie sur le compte standard isolé, dans le dossier par défaut. Les cinq écrans de l’assistant et le lancement depuis le raccourci du menu Démarrer sont vérifiés. L’écran « Continuer sans compte » est visible. Le contrôleur s’est interrompu avant l’entrée dans le cabinet local. Droits rétablis à l’identique. Les sept captures ont été récupérées. Le premier relevé réseau est insuffisant. Pilote corrigé sur la branche privée ERP (2a313566). Deuxième fenêtre de reprise ouverte à 17 h 48 (batch1-recettesuite9.py, attente plafonnée à 490 s). Aucune réinstallation nécessaire.
- Law Harness 223, branche privée contrôlée. Les quatre démarrages de Python 3.14.10 avec import de la gestion des dossiers et des mandats ont réussi hors installation, dans deux emplacements différents. Six contrôles techniques du lanceur sont réussis. L’installation et la réparation restent à tester.
- Law, compilation des 17 748 modules et validation technique de l’image réussies. Les 2 247 fichiers du pilote sont vérifiés. Le contrôle PDF a distingué deux loyers et refusé l’accès après révocation. Contrôle réussi des 127 259 fichiers. Compilation Inno interrompue au bout de 65 min pendant le deuxième volume. Le paquet incomplet est écarté. Nouvelle vérification des 127 259 fichiers réussie. Compression du premier volume en cours (batch1-law-build-local.py --retry-timeout, PID 15352, 33 min, ISCC PID 23628 depuis 17 h 46).
- La revue de mandat entre deux comptes Windows est bloquée dans la version actuelle. Le réviseur ne reçoit aucune demande du collaborateur. Retirer un avis avant ouverture ne retire pas le droit de lecture après ouverture.
- Studio 3.0.44-rc1, 144 fichiers sources vérifiés, moteur CPU b12202 et 358 tests techniques réussis. L’installateur x64 non signé est construit, 208 002 297 octets, SHA-256 `4d28dd9bac7f7829e49b520f002a67de1d85e29cd75fd07fd48c3733a0aef1b7`. Les 20 alertes sur le contenu correspondent à des fichiers d’origine vérifiés. Les deux pilotes de recette sont versionnés dans la branche privée. L’ancien installateur Studio 3.0.39 de 207 773 339 octets a été retrouvé et son empreinte confirmée. Les sept fichiers nécessaires à la préparation et les 32 fichiers du pilote ont été vérifiés. Aucune mise à jour testée.
- RAG, recherche d’extraits par espace et références avec tirets intégrées à la branche privée. 47 tests ciblés réussis. Les 23 683 empreintes des bibliothèques QuShu correspondent. Après une interruption, la préparation hors ligne de l’interface a réussi. Les 731 archives d’interface, 1 043 archives serveur et 593 dépendances du collecteur sont vérifiées. La compilation de l’interface a produit 255 fichiers. La préparation hors ligne du collecteur a réussi en 30 min. Les 73 fichiers d’Electron et Node 26.13.1 sont vérifiés. La préparation hors ligne du serveur a réussi en 18 min. Les 64 fichiers natifs sont vérifiés et le client Prisma est généré. Le contrôle statique des deux services a réussi. Le contrôle des bibliothèques a expiré après 21 321 fichiers. Nouvelle vérification complète réussie en 457 s. Moteur Python autonome assemblé, empreinte du manifeste conforme et 23 716 fichiers relus avec succès. Contrôle préalable de l’image réussi. 1,23 Go récupéré sur les archives npm utilisées. Espace encore insuffisant pour assembler l’image avec la réserve de Law. Le chargement des moteurs, l’indexation E5 et la recherche après redémarrage restent à valider.
- Espace prévu pour les essais successifs, marge comprise, environ 3 Gio pour l’ERP déjà déposé et 3,2 Gio pour Studio avec le GGUF de 491 Mo vérifié. Prévoir davantage pour Law, environ 8,4 Gio hors fichiers d’installation selon l’inventaire provisoire.
- ¹ Le tag prévu par le plan est antérieur à la version des sources RAG retenues. Le numéro du logiciel installé sera conservé. Aucune version Windows publiée.

## Accès distant Tailscale PC 32 Go

En attente PC 32 Go / téléphone. IP Tailscale du PC vérifiée `100.91.34.62`. Le 32 Go est connecté. Aucun Android du même compte signalé en ligne. Le pont interne sur le port 8445 ne répond pas encore. Scripts et notice déposés, 4 tests Rust et 2 tests Python réussis. Aucune preuve QA-Tailscale-Report.json pour le moment.

## Décisions ou actions attendues de Samy

- Garder le bureau de recette visible pour reprendre l’essai sur l’ERP installé. Ne pas réinstaller.
- Pour le test distant, activer Tailscale sur le téléphone avec le même compte que le 32 Go. Aucun secret à transmettre.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
