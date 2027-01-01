# Actelyo · Suivi des préversions

Mise à jour le 1er janvier 2027 à 02 h 43, heure de Paris.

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
- **ERP 1.8.6-rc1**. Nouvel installateur non signé de 749 738 495 octets fabriqué localement en 696 s, SHA-256 `e1d6cc70890ac6922f3bf2b7098b82bae5d1023dfea277187ab6229c20b1e0a9`. Le lancement en mode local est vérifié sur ce fichier. Deux parcours validés sur la première fabrication, installation isolée et démarrage local depuis le menu Démarrer.
- L’ancien test de facture s’est arrêté avant toute saisie de montant. Correctif 47e55bfc vérifié sur la branche privée. Le correctif ajoute l’ouverture de la fiche du client et le bouton « Nouvelle facture » en local. Les 29 tests regroupés, les contrôles TypeScript et la comparaison de 690 fichiers ont réussi. Les 16 contrôles de l’IA locale et du consentement cloud sont statiques.
- Après l’échec du téléchargement du paquet Mémoire, l’assemblage a utilisé la copie locale de même SHA-256. Le contrôle initial a signalé 15 fichiers de test Python et deux chaînes de texte de bibliothèques. Les 14 864 fichiers restants ont été vérifiés sans alerte après retrait des 1 578 fichiers de test. Le PDF, l’acompte et le cycle complet d’installation restent à vérifier à l’écran.
- Les 17 empreintes du kit ERP sont conformes. Clics « Suivant » et « Installer » observés, puis interruption du pilote 2,8 s plus tard. L’utilisateur confirme la fin de l’assistant. Il manque la capture finale. Les empreintes de l’application installée et de ses ressources sont conformes. Le raccourci du menu Démarrer ouvre l’accueil en mode local. Le premier essai des réglages a buté sur deux contrôles superposés.
- **Clients et dossiers validés sur le nouvel ERP installé**. Une seule fiche, deux dossiers créés depuis cette fiche et les deux références retrouvées après fermeture complète et redémarrage. Vérification croisée de 51 fichiers dont 26 captures. Dans l’application installée, le pilote a préparé puis validé un bon et créé un unique brouillon de facture de test. L’essai s’est arrêté avant l’enregistrement de la date de prestation. L’émission, le PDF, le règlement partiel et les parcours agent et Dots restent à vérifier. Les droits du profil de recette ont été rétablis.
- **Réglages IA de l’ERP**. L’application installée affiche une erreur de chargement dans « Modèle et fournisseurs ». Dix archives sur onze manquaient dans le paquet. Les dix archives rétablies ont les empreintes exactes du catalogue. Le contrôle bloque désormais une archive absente ou altérée, y compris dans le paquet final. Trois tests techniques réussis, correctif a2e73ba9 sur la branche privée. La compilation et le contrôle de 700 fichiers, dont les 11 archives, ont réussi. L’image client a passé le contrôle de ses 14 864 fichiers. L’assemblage de l’installateur a repris à 02 h 36 après un arrêt par manque d’espace. L’installation et les réglages restent à retester.
- **Law Harness 223**. Python embarqué a réussi quatre démarrages à deux emplacements. Sur les sources, le contrôle du PDF distingue les loyers et refuse la lecture après retrait des droits. Les 127 259 fichiers de l’image sont vérifiés. Les deux premiers assemblages se sont arrêtés sur la limite de durée puis sur l’espace disque. Windows s’est arrêté à 20 h 26 puis à 22 h 09 pendant les deux tentatives suivantes. L’arrêt du processus de compression est confirmé. Les cinq fichiers interrompus ont été retirés après contrôle des empreintes. Gain de 2,93 Go. Le nouveau plan conserve les 127 259 destinations et évite de comprimer deux fois 40 540 fichiers identiques. Les 127 259 fichiers ont été contrôlés à nouveau. La compression a abouti en 40 min 13 s. Le premier contrôle du lanceur a refusé un changement de date de lecture. Les deux vérifications du contenu ont retrouvé les mêmes empreintes. Huit tests du lanceur réussis. L’EXE, les deux volumes et le lanceur représentent 2 408 647 652 octets. L’essai Windows exige 19,2 Go libres sur le poste de recette, qui en avait 8,59 au dernier relevé.
- La revue des mandats reste bloquée entre deux comptes Windows. Le serveur ERP gère la revue partagée, mais le panneau Law ne lui transmet pas les demandes. Elles restent dans le profil du demandeur. Suspendre un avis ne retire pas l’accès au dossier. Le serveur protège aussi les droits du créateur. Les cinq pilotes restent à exécuter sur l’application installée.
- **Studio 3.0.44-rc1**. 358 tests techniques réussis. L’installateur non signé de 208 002 297 octets est disponible sur le 32 Go. SHA-256 `4d28dd9bac7f7829e49b520f002a67de1d85e29cd75fd07fd48c3733a0aef1b7`. Huit fichiers de test corrigés et vérifiés sur la branche privée. Le contrôle des processus est limité à la session de recette. Le kit de test a été vérifié sur le 32 Go. Le GGUF de 491 Mo est vérifié sur le poste de fabrication. Son téléchargement depuis Studio reste à observer. Installation, réponse IA et migration depuis la 3.0.39 restent à tester.
- **RAG**. 47 tests ciblés réussis. Interface, services, 64 fichiers natifs et client Prisma préparés. Le moteur Python autonome a passé la relecture des 23 716 fichiers. L’assemblage s’est arrêté à 808 s pour protéger le disque. Les fichiers temporaires incomplets ont été retirés. Deuxième assemblage interrompu par un redémarrage du poste à 01 h 17, avant le contrôle final. L’inventaire retrouve 116 902 fichiers intermédiaires. Le retrait des copies de travail ERP déjà archivées a libéré 1,70 Go. Les deux pilotes et cinq pièces de recette ont passé les contrôles statiques. L’indexation E5 et la recherche après relance restent à tester.
- ¹ Le tag prévu par le plan est antérieur à la version des sources RAG retenues. Le numéro du logiciel installé sera conservé. Aucune version Windows publiée.

## Accès distant Tailscale PC 32 Go

En attente PC 32 Go / téléphone. IP Tailscale du PC vérifiée `100.91.34.62`. Le 32 Go a signalé une connexion à 00 h 24. Le contrôle ultérieur n’a pas pu la confirmer. La liaison avec le téléphone reste à établir. Ce poste ne détecte aucun téléphone Android via USB. Aucun Android du même compte signalé en ligne. Le pont interne sur le port 8445 ne répond pas encore. Scripts et notice déposés, 4 tests Rust et 2 tests Python réussis. Aucune preuve QA-Tailscale-Report.json pour le moment.

## Décisions ou actions attendues de Samy

- Laisser le PC de recette sur secteur et le bureau visible. Inutile de cliquer pour maintenir l’écran allumé pendant un essai.
- Law, privilégier la revue de mandat via le serveur du cabinet pour séparer les deux comptes Windows. Cette correction reste à arbitrer avant publication.
- Pour le test distant, vérifier que le téléphone utilise le même compte Tailscale que le 32 Go. Aucun secret à transmettre.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
