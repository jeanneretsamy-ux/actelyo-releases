# Actelyo · Suivi des préversions

Mise à jour le 31 décembre 2026 à 09 h 57, heure de Paris.

**Canal public de préversion temporaire — signature optionnelle.** La vente passera par le portail client Actelyo, avec compte, licence Ed25519 et téléchargement temporaire depuis un stockage privé. Ce dépôt sera retiré lors de la mise en vente.

| Produit | État | Version visée | Tag prévu | Téléchargement public | SHA-256 vérifié après téléchargement | Parcours en vrais clics réussis |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Legal Link Mobile | Publié | 0.2.10 | [legallink-v0.2.10-rc1](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/tag/legallink-v0.2.10-rc1) | [Télécharger l’APK](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/download/legallink-v0.2.10-rc1/Legal-Link-Actelyo-Mobile-0.2.10-rc1-android.apk) | Oui | 5/5 |
| 2. Actelyo ERP | En cours | 1.8.6 | erp-v1.8.6-rc1 | Aucun | Non | 0/7 |
| 3. Actelyo Law Harness | En attente | 2026.12.1 | law-v2026.12.1-rc1 | Aucun | Non | 0/6 |
| 4. Actelyo LLM Studio | En attente | 3.0.44 | studio-v3.0.44-rc1 | Aucun | Non | 0/5 |
| 5. Actelyo RAG Desktop | En attente | 1.0.7 | rag-v1.0.7-rc1 | Aucun | Non | 0/5 |

Chaque fraction compte les parcours validés sur le logiciel installé. Les essais sur les sources et les simulations sont exclus. Un dernier essai sur le fichier téléchargé est obligatoire.

## Actions en cours à l’instant T

- Android 35 sur émulateur, préversion 0.2.10-rc1. Les cinq parcours locaux ont réussi. L’essai de mise à jour a retrouvé le document après installation par-dessus et le certificat après relance. La réinstallation propre a retrouvé un coffre vide.
- Les cinq fichiers publics ont été récupérés sans connexion, HTTP 200 et SHA-256 conformes. APK `d0754ab9884aa24b10655f98b29e125107617fd53f453b2652edb76eb419b4cb`. Le [rapport](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/download/legallink-v0.2.10-rc1/QA-Report.json) couvre 214 étapes, 135 captures et 30 vidéos.
- La relecture du message depuis le serveur est validée. La synthèse a ajouté une information absente du texte. La transcription et le RAG étaient indisponibles. Le téléphone physique reste à tester.
- Après téléchargement, 24 étapes de réinstallation et 26 étapes de création, import et recherche hors connexion ont réussi sur l’APK public.
- ERP, préparation de la version 1.8.6-rc1. La branche privée est synchronisée. Les 2 247 empreintes du pilote, le graphe contractuel, les fichiers de reconnaissance vocale et les huit scripts de la passerelle sont vérifiés.
- Premier arrêt de sécurité avant l’assemblage. Les 54 références de travail privées sont exclues de la copie de fabrication. Les originaux restent conservés dans le dépôt privé.
- Compilation corrigée pour le lecteur PDF et les types de la licence. Les 43 tests techniques passent, ainsi que les deux contrôles TypeScript. Le poste de recette confirme un compte standard. Les essais sur l’EXE restent à établir.

- Le paquet initial omettait les dépendances des pilotes de navigation. Après correction, le SDK MCP, Playwright et Puppeteer se chargent depuis le paquet. Le contrôle des 79 fichiers et des 84 dépendances de la passerelle a réussi. Le premier essai interrompu reste exclu des livrables.
- Reprise ERP avec affichage HT, TVA et TTC sur les bons et les factures. Le typage et les 28 tests de montants passent. Après exclusion des fichiers d’essai de Python, les 14 864 fichiers livrables sont vérifiés.
- Installateur Inno x64 non signé, 749 734 100 octets, SHA-256 `ea526db31e03101a1e08b7df37b5962f20b7d40e5e98a12d4498a8ad05cae958` vérifié sur les deux postes. Le kit du compte standard est en lecture seule.
- Les contrôles de réparation, de relecture de la facture et de désinstallation sont versionnés. Le test prévu après téléchargement rejette le reçu d’un autre produit ou une empreinte de reçu erronée. Aucun de ces parcours n’est encore validé sur le bureau Windows.
- Le 32 Go a vérifié les dix fichiers du kit. Le contrôle prévu compare la sélection du moteur dans la conversation et les réglages IA, avec un relevé TCP limité à la durée des observations.
- À 9 h 56, Windows n’avait pas créé le profil du compte de recette. Le lanceur a terminé sans toucher aux permissions. Aucun essai en cours.

## Accès distant Tailscale PC 32 Go

En attente PC 32 Go / téléphone. Tailscale installé, service actif, connexion non établie au dernier contrôle. IP Tailscale indisponible. Scripts et notice déposés, 4 tests Rust et 2 tests Python réussis. Aucune preuve QA-Tailscale-Report.json pour le moment.

## Décisions ou actions attendues de Samy

- Sur le 32 Go, ouvrir la session de recette en conservant la session habituelle ouverte. Signaler quand le bureau est visible avant de relancer le contrôle.
- Pour le test distant, connecter Tailscale sur le PC 32 Go puis activer le VPN sur le téléphone avec le même compte. Aucun secret à transmettre.

## Backlog post-livraison

La qualification des boîtes réelles, iOS, les options payantes de messagerie et l’entraînement automatique restent hors de ce lot.
