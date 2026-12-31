# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 23 h 30, heure de Paris.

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
- **ERP 1.8.6-rc1**. Le score de 2/7 concerne la première fabrication. Installateur non signé de 749 734 100 octets, SHA-256 `ea526db31e03101a1e08b7df37b5962f20b7d40e5e98a12d4498a8ad05cae958` identique sur les deux postes. Installation isolée, menu Démarrer et mode local validés.
- Sur le premier installateur, une fiche client et deux dossiers ont été créés. Le compteur est passé de 0 à 1 puis 2. Après fermeture par la croix, aucun processus après 15 s. Les deux références sont toujours liées au même client à la relance. Les droits du compte de recette ont été rétablis à l’identique. Relecture croisée de quatre archives réussie, 92 fichiers dont 47 captures et 34 journaux. Le troisième parcours reste à refaire car il manque la preuve de l’ouverture de la fiche avant la création des dossiers.
- Le test de facturation s’est arrêté avant la saisie de montant. L’ancien pilote passait par des frais refacturables. Les sources corrigées prévoient l’ouverture de la fiche et le bouton « Nouvelle facture » en local avec quantité, prix et TVA. Correctif 47e55bfc vérifié sur la branche privée. Les 29 tests regroupés de fiche client, calcul, formulaire et affichage ont réussi. Les contrôles TypeScript, la compilation et la relecture des 688 fichiers de l’interface et des 2 fichiers Electron ont réussi. Après un échec du téléchargement du paquet Mémoire, l’assemblage avec sa copie locale de même SHA-256 a réussi en 257 s. Les 690 fichiers concordent dans l’archive. Les 16 vérifications du réglage local et du consentement cloud sont statiques. Sur les 16 442 fichiers initiaux, le contrôle a signalé 15 fichiers de test Python et deux chaînes de texte dans des bibliothèques. Après retrait des 1 578 fichiers de test, les 14 864 fichiers restants ont été vérifiés sans alerte. Inno Setup assemble le fichier unique (ISCC.exe, PID 23760, 3 min). La fiche, la facture, le PDF, l’acompte et la réparation restent à tester sur ce fichier. Aucune activation demandée sur la première installation.
- Les deux contrôles FINANCES se sont terminés sans modifier les droits. Le premier a expiré sans demande unique. Le second a trouvé le profil de recette déchargé. Le lanceur du 32 Go répond de nouveau. Contrôle de 23 h 21, profil de recette déchargé, 14,27 Go libres. Ne pas relancer l’ancien test.
- **Law Harness 223**. Python embarqué a réussi quatre démarrages à deux emplacements. Sur les sources, le contrôle du PDF distingue les loyers et refuse la lecture après retrait des droits. Les 127 259 fichiers de l’image sont vérifiés. Les deux premiers assemblages se sont arrêtés sur la limite de durée puis sur l’espace disque. Windows s’est arrêté à 20 h 26 puis à 22 h 09 pendant les deux tentatives suivantes. L’arrêt du processus de compression est confirmé. Les cinq fichiers interrompus ont été retirés après contrôle des empreintes. Gain de 2,93 Go. Le nouveau plan conserve les 127 259 destinations et évite de comprimer deux fois 40 540 fichiers identiques. La fabrication reste à faire. Aucun essai Windows de Law validé.
- La revue des mandats reste bloquée entre deux comptes Windows. Les demandes sont stockées par profil. Le réviseur ne reçoit rien et la révocation de l’avis ne retire pas l’accès au dossier. Les cinq pilotes restent à exécuter sur l’application installée.
- **Studio 3.0.44-rc1**. 358 tests techniques réussis. L’installateur non signé de 208 002 297 octets est disponible sur le 32 Go. SHA-256 `4d28dd9bac7f7829e49b520f002a67de1d85e29cd75fd07fd48c3733a0aef1b7`. Huit fichiers de test corrigés et vérifiés sur la branche privée. Le contrôle des processus est limité à la session de recette. Kit vérifié localement avec le GGUF de 491 Mo. Installation, réponse IA et migration depuis la 3.0.39 restent à tester.
- **RAG**. 47 tests ciblés réussis. Interface, services, 64 fichiers natifs et client Prisma préparés. Le moteur Python autonome a passé la relecture des 23 716 fichiers. L’assemblage s’est arrêté à 808 s pour protéger le disque. Les fichiers temporaires incomplets ont été retirés. Nouvelle fabrication prévue après Law. Les deux pilotes et cinq pièces de recette ont passé les contrôles statiques. L’indexation E5 et la recherche après relance restent à tester.
- ¹ Le tag prévu par le plan est antérieur à la version des sources RAG retenues. Le numéro du logiciel installé sera conservé. Aucune version Windows publiée.

## Accès distant Tailscale PC 32 Go

En attente PC 32 Go / téléphone. IP Tailscale du PC vérifiée `100.91.34.62`. Le 32 Go indique désormais qu’une connexion à Tailscale est nécessaire. Ce poste ne détecte aucun téléphone Android via USB. Aucun Android du même compte signalé en ligne. Le pont interne sur le port 8445 ne répond pas encore. Scripts et notice déposés, 4 tests Rust et 2 tests Python réussis. Aucune preuve QA-Tailscale-Report.json pour le moment.

## Décisions ou actions attendues de Samy

- Garder la session habituelle ouverte sur le 32 Go. Le prochain essai ERP demandera de changer d’utilisateur vers le profil de recette.
- Law, privilégier la revue de mandat via le serveur du cabinet pour séparer les deux comptes Windows. Cette correction reste à arbitrer avant publication.
- Pour le test distant, reconnecter Tailscale sur le 32 Go et le téléphone avec le même compte. Aucun secret à transmettre.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
