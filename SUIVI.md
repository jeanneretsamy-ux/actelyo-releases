# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 19 h 00, heure de Paris.

**Canal public de préversion temporaire — signature optionnelle.** La vente passera par le portail client Actelyo, avec compte, licence Ed25519 et téléchargement temporaire depuis un stockage privé. Ce dépôt sera retiré lors de la mise en vente.

| Produit | État | Version visée | Tag prévu | Téléchargement public | SHA-256 vérifié après téléchargement | Parcours en vrais clics réussis |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Legal Link Mobile | Publié | 0.2.10 | [legallink-v0.2.10-rc1](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/tag/legallink-v0.2.10-rc1) | [Télécharger l’APK](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/download/legallink-v0.2.10-rc1/Legal-Link-Actelyo-Mobile-0.2.10-rc1-android.apk) | Oui | 5/5 |
| 2. Actelyo ERP | En cours | 1.8.6 | erp-v1.8.6-rc1 | Aucun | Non | 2/7 |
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
- ERP, installation et ouverture en mode local validées dans le profil standard isolé. Le premier pilote s’est interrompu après le lancement depuis le menu Démarrer. Au deuxième essai, le clic « Continuer sans compte » a ouvert le cabinet local. Les six captures et les journaux concordent. Le premier plan a été perdu après Ctrl + K, avant toute saisie client. Aucun doublon. Les droits ont été rétablis à l’identique.
- ERP, 65 refus de lecture des identifiants de session rendent le relevé réseau insuffisant. Les pilotes corrigés utilisent le bouton Rechercher et limitent l’observation à la session de test (branche privée f3a90b63). Deux séries de 65 relevés techniques réussies, à confirmer sur l’exécutable installé. Essai repris sur le 32 Go. Le pilote a ouvert Clients, saisi une fiche et cliqué sur Créer. Une seule fiche est visible avec son email et zéro dossier. La recherche automatique du texte de la cellule a échoué. Les trois pilotes corrigés sont sur la branche privée f67aa233. 24 contrôles de sélection réussis hors application. Le 32 Go a retrouvé la fiche et le courriel. Le pilote a confondu deux compteurs à zéro avant toute création de dossier. Le correctif ddc31984 distingue les colonnes sur le relevé réel. Les droits ont été restaurés à l’identique à l’issue du précédent essai. Après reconnexion, l’essai sur la fiche existante a repris sous RecetteQA à 18 h 59 (LIENS.cmd, vérifications en cours). Treize relevés TCP valides pendant la reprise, aucun échantillon externe. Les réglages IA restent à vérifier.
- Law Harness 223, branche privée contrôlée. Les quatre démarrages de Python 3.14.10 avec import de la gestion des dossiers et des mandats ont réussi hors installation, dans deux emplacements différents. Six contrôles techniques du lanceur sont réussis. L’installation et la réparation restent à tester.
- Law, compilation des 17 748 modules et validation technique de l’image réussies. Les 2 247 fichiers du pilote sont vérifiés. Le contrôle PDF a distingué deux loyers et refusé l’accès après révocation. Contrôle réussi des 127 259 fichiers. Compilation Inno interrompue au bout de 65 min pendant le deuxième volume. Le paquet incomplet est écarté. Nouvelle vérification des 127 259 fichiers réussie. La deuxième tentative s’est arrêtée à 872 Mio libres. Trois fichiers incomplets retirés après contrôle. Nouvelle vérification réussie des 127 259 fichiers. Assemblage repris seul (batch1-law-build-local.py --retry-space, PID 15004 depuis 33 min). Compression Inno en cours depuis 18 h 50 (ISCC, PID 33188, 9 min).
- La revue de mandat entre deux comptes Windows est bloquée dans la version actuelle. Le réviseur ne reçoit aucune demande du collaborateur. Les registres sont séparés par profil Windows. La révocation d’un avis ne retire pas le droit de lecture d’un dossier déjà ouvert. Les pilotes pour les homonymes, le PDF, la messagerie, la réparation et la désinstallation sont préparés.
- Studio 3.0.44-rc1, 144 fichiers sources vérifiés, moteur CPU b12202 et 358 tests techniques réussis. L’installateur x64 non signé est construit, 208 002 297 octets, SHA-256 `4d28dd9bac7f7829e49b520f002a67de1d85e29cd75fd07fd48c3733a0aef1b7`. Les 20 alertes sur le contenu correspondent à des fichiers d’origine vérifiés. Les deux pilotes de recette sont versionnés dans la branche privée. L’ancien installateur Studio 3.0.39 de 207 773 339 octets a été retrouvé et son empreinte confirmée. Le kit de recette est prêt sur le 32 Go. Empreinte de l’installateur confirmée sur place. Les cinq outils et les 32 fichiers du Python de recette concordent. Aucune installation ni mise à jour testée.
- RAG, recherche d’extraits par espace et références avec tirets intégrées à la branche privée. 47 tests ciblés réussis. Les 23 683 empreintes des bibliothèques QuShu correspondent. Après une interruption, la préparation hors ligne de l’interface a réussi. Les 731 archives d’interface, 1 043 archives serveur et 593 dépendances du collecteur sont vérifiées. La compilation de l’interface a produit 255 fichiers. La préparation hors ligne du collecteur a réussi en 30 min. Les 73 fichiers d’Electron et Node 26.13.1 sont vérifiés. La préparation hors ligne du serveur a réussi en 18 min. Les 64 fichiers natifs sont vérifiés et le client Prisma est généré. Le contrôle statique des deux services a réussi. Le contrôle des bibliothèques a expiré après 21 321 fichiers. Nouvelle vérification complète réussie en 457 s. Moteur Python autonome assemblé, empreinte du manifeste conforme et 23 716 fichiers relus avec succès. Contrôle préalable de l’image réussi. 1,23 Go récupéré sur les archives npm utilisées. La compression NTFS de 640 fichiers a libéré 794 Mo supplémentaires. Les 640 empreintes concordent. Assemblage arrêté à 808 s pour protéger le volume. Les 116 900 fichiers incomplets ont été retirés. Nouvelle fabrication prévue après Law. Le retrait de l’image temporaire ERP vérifiée a rendu 1,29 Go. L’installateur est conservé. Le chargement des moteurs, l’indexation E5 et la recherche après redémarrage restent à valider.
- Espace prévu pour les essais successifs, marge comprise, environ 3 Gio pour l’ERP déjà déposé et 3,2 Gio pour Studio avec le GGUF de 491 Mo vérifié. Prévoir davantage pour Law, environ 8,4 Gio hors fichiers d’installation selon l’inventaire provisoire.
- ¹ Le tag prévu par le plan est antérieur à la version des sources RAG retenues. Le numéro du logiciel installé sera conservé. Aucune version Windows publiée.

## Accès distant Tailscale PC 32 Go

En attente PC 32 Go / téléphone. IP Tailscale du PC vérifiée `100.91.34.62`. Dernière connexion constatée sur le 32 Go. La nouvelle vérification réseau ne permet pas de confirmer sa disponibilité. Aucun Android du même compte signalé en ligne. Le pont interne sur le port 8445 ne répond pas encore. Scripts et notice déposés, 4 tests Rust et 2 tests Python réussis. Aucune preuve QA-Tailscale-Report.json pour le moment.

## Décisions ou actions attendues de Samy

- Garder la session de recette ouverte sans intervenir pendant les essais.
- Law, privilégier la revue de mandat via le serveur du cabinet pour séparer les deux comptes Windows. Cette correction reste à arbitrer avant publication.
- Pour le test distant, activer Tailscale sur le téléphone avec le même compte que le 32 Go. Aucun secret à transmettre.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
