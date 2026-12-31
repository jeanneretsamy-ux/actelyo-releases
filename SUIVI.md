# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 19 h 33, heure de Paris.

**Canal public de préversion temporaire — signature optionnelle.** La vente passera par le portail client Actelyo, avec compte, licence Ed25519 et téléchargement temporaire depuis un stockage privé. Ce dépôt sera retiré lors de la mise en vente.

| Produit | État | Version visée | Tag prévu | Téléchargement public | SHA-256 vérifié après téléchargement | Parcours en vrais clics réussis |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Legal Link Mobile | Publié | 0.2.10 | [legallink-v0.2.10-rc1](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/tag/legallink-v0.2.10-rc1) | [Télécharger l’APK](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/download/legallink-v0.2.10-rc1/Legal-Link-Actelyo-Mobile-0.2.10-rc1-android.apk) | Oui | 5/5 |
| 2. Actelyo ERP | En cours | 1.8.6 | erp-v1.8.6-rc1 | Aucun | Non | 3/7 |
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
- ERP, une seule fiche, deux dossiers. Après correction du repérage de la colonne, le compteur est passé de 0 à 1 puis 2. Fermeture par la croix, aucun processus résiduel après 15,071 s, relance depuis le menu Démarrer. Les deux références et le même client sont visibles après relance. Les captures sont vérifiées. Les droits Windows ont été rétablis à l’identique. La facturation s’est interrompue en lisant la liste « Dossier financier », avant toute saisie de montant. Les réglages IA restent à vérifier. Le contrôle de facturation attend deux positions stables du menu avant le clic. Le contrôle de réparation a refusé la trace incomplète et quatre tentatives interdites en lecture seule. Aucune demande unique reçue sur le bureau de recette avant 19 h 30. Aucun changement de droits. Le circuit local prévu passe par un bon à facturer. Aucun paiement ni PDF vérifié.
- Law Harness 223, branche privée contrôlée. Les quatre démarrages de Python 3.14.10 avec import de la gestion des dossiers et des mandats ont réussi hors installation, dans deux emplacements différents. Six contrôles techniques du lanceur sont réussis. L’installation et la réparation restent à tester.
- Law, compilation des 17 748 modules et validation technique de l’image réussies. Les 2 247 fichiers du pilote sont vérifiés. Le contrôle PDF a distingué deux loyers et refusé l’accès après révocation. Contrôle réussi des 127 259 fichiers. Compilation Inno interrompue au bout de 65 min pendant le deuxième volume. Le paquet incomplet est écarté. Nouvelle vérification des 127 259 fichiers réussie. La deuxième tentative s’est arrêtée à 872 Mio libres. Trois fichiers incomplets retirés après contrôle. Nouvelle vérification réussie des 127 259 fichiers. Assemblage repris seul (batch1-law-build-local.py --retry-space, PID 15004 depuis 67 min). Compression du deuxième volume en cours (ISCC, PID 33188, 42 min).
- La revue de mandat entre deux comptes Windows est bloquée dans la version actuelle. Le réviseur ne reçoit aucune demande du collaborateur. Les registres sont séparés par profil Windows. La révocation d’un avis ne retire pas le droit de lecture d’un dossier déjà ouvert. Les cinq pilotes de test sont réunis avec le contrôle des processus limité à la session de recette. Quinze fichiers vérifiés, commandes d’aide des cinq pilotes réussies. Aucun parcours Law validé sur poste.
- Studio 3.0.44-rc1, 144 fichiers sources vérifiés, moteur CPU b12202 et 358 tests techniques réussis. L’installateur x64 non signé est construit, 208 002 297 octets, SHA-256 `4d28dd9bac7f7829e49b520f002a67de1d85e29cd75fd07fd48c3733a0aef1b7`. Les 20 alertes sur le contenu correspondent à des fichiers d’origine vérifiés. Les deux pilotes de recette sont versionnés dans la branche privée. L’ancien installateur Studio 3.0.39 de 207 773 339 octets a été retrouvé et son empreinte confirmée. Le kit de recette est prêt sur le 32 Go. Empreinte de l’installateur confirmée sur place. Les cinq outils et les 32 fichiers du Python de recette concordent. Aucune installation ni mise à jour testée.
- RAG, recherche d’extraits par espace et références avec tirets intégrées à la branche privée. 47 tests ciblés réussis. Les 23 683 empreintes des bibliothèques QuShu correspondent. Après une interruption, la préparation hors ligne de l’interface a réussi. Les 731 archives d’interface, 1 043 archives serveur et 593 dépendances du collecteur sont vérifiées. La compilation de l’interface a produit 255 fichiers. La préparation hors ligne du collecteur a réussi en 30 min. Les 73 fichiers d’Electron et Node 26.13.1 sont vérifiés. La préparation hors ligne du serveur a réussi en 18 min. Les 64 fichiers natifs sont vérifiés et le client Prisma est généré. Le contrôle statique des deux services a réussi. Le contrôle des bibliothèques a expiré après 21 321 fichiers. Nouvelle vérification complète réussie en 457 s. Moteur Python autonome assemblé, empreinte du manifeste conforme et 23 716 fichiers relus avec succès. Contrôle préalable de l’image réussi. 1,23 Go récupéré sur les archives npm utilisées. La compression NTFS de 640 fichiers a libéré 794 Mo supplémentaires. Les 640 empreintes concordent. Assemblage arrêté à 808 s pour protéger le volume. Les 116 900 fichiers incomplets ont été retirés. Nouvelle fabrication prévue après Law. Le retrait de l’image temporaire ERP vérifiée a rendu 1,29 Go. L’installateur est conservé. Le chargement des moteurs, l’indexation E5 et la recherche après redémarrage restent à valider.
- Espace prévu pour les essais successifs, marge comprise, environ 3 Gio pour l’ERP déjà déposé et 3,2 Gio pour Studio avec le GGUF de 491 Mo vérifié. Prévoir davantage pour Law, environ 8,4 Gio hors fichiers d’installation selon l’inventaire provisoire.
- ¹ Le tag prévu par le plan est antérieur à la version des sources RAG retenues. Le numéro du logiciel installé sera conservé. Aucune version Windows publiée.

## Accès distant Tailscale PC 32 Go

En attente PC 32 Go / téléphone. IP Tailscale du PC vérifiée `100.91.34.62`. Dernière connexion constatée sur le 32 Go. La nouvelle vérification réseau ne permet pas de confirmer sa disponibilité. Aucun Android du même compte signalé en ligne. Le pont interne sur le port 8445 ne répond pas encore. Scripts et notice déposés, 4 tests Rust et 2 tests Python réussis. Aucune preuve QA-Tailscale-Report.json pour le moment.

## Décisions ou actions attendues de Samy

- Signaler quand le bureau de recette est disponible pour l’essai de facturation. Attendre le prochain signal avant de relancer un fichier.
- Law, privilégier la revue de mandat via le serveur du cabinet pour séparer les deux comptes Windows. Cette correction reste à arbitrer avant publication.
- Pour le test distant, activer Tailscale sur le téléphone avec le même compte que le 32 Go. Aucun secret à transmettre.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
