# Actelyo · Suivi des préversions

Mise à jour le 1er janvier 2027 à 21 h 42, heure de Paris.

**Canal public de préversion temporaire. Signature optionnelle.** La vente passera par le portail client Actelyo avec licence et téléchargement privé.

| Produit | État | Version visée | Tag | Téléchargement public | SHA-256 vérifié après téléchargement | Parcours validés dans l’application |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Legal Link Mobile | Publié | 0.2.10 | [legallink-v0.2.10-rc1](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/tag/legallink-v0.2.10-rc1) | [Télécharger l’APK](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/download/legallink-v0.2.10-rc1/Legal-Link-Actelyo-Mobile-0.2.10-rc1-android.apk) | Oui | 5/5 |
| 2. Actelyo ERP | En cours | 1.8.6 | erp-v1.8.6-rc1 | Aucun | Non | 0/7 sur la version candidate |
| 3. Actelyo Law Harness | En cours | 2026.12.1 | law-v2026.12.1-rc1 | Aucun | Non | 0/6 |
| 4. Actelyo LLM Studio | En cours | 3.0.44 | studio-v3.0.44-rc1 | Aucun | Non | 0/5 |
| 5. Actelyo RAG Desktop | En cours | 1.0.30-rc1 | À confirmer | Aucun | Non | 0/5 |

Seule l’application Android est disponible en préversion publique. Les compteurs Windows concernent la version candidate de chaque logiciel. Une vérification hors application ne compte pas comme un parcours utilisateur.

## Résultats

- **Legal Link** a réussi les cinq parcours sur émulateur Android. Le téléchargement anonyme des cinq fichiers a de nouveau réussi. Les 135 captures et 30 vidéos référencées dans le [rapport de recette](https://github.com/jeanneretsamy-ux/actelyo-releases/releases/download/legallink-v0.2.10-rc1/QA-Report.json) sont présentes dans l’archive. Les empreintes des captures concordent.
- Les empreintes **Windows** des quatre installateurs, des deux volumes et du lanceur de Law Harness concordent avec les fichiers de fabrication. Les rapports et les archives de preuves sur les versions candidates manquent encore. Les sommes de contrôle définitives seront établies après ces essais.
- **ERP** a réussi deux parcours sur une version précédente. Une fiche et ses deux dossiers ont été retrouvés après redémarrage. La facture est restée en brouillon. L’export du PDF et la conservation d’un acompte après réparation restent à démontrer.
- **Law Harness** reste à vérifier avec deux comptes distincts pour la demande et la revue d’un mandat. Il reste aussi à vérifier le retrait effectif des droits.
- **Studio et RAG** attendent les essais d’installation et les contrôles fonctionnels sur Windows.

## Facturation et actes de sociétés

En développement, les deux sélecteurs proposés ont trouvé la fiche attendue pour les 30 mêmes demandes. Les installateurs ne contiennent pas ces modifications. **Aucun des 120 essais autonomes** prévus dans les dix juridictions n’a encore été validé dans les applications installées. La conformité juridique reste à vérifier.

## Actions en cours à l’instant T

Les 39 tests techniques du contrôle de distribution ont réussi. Aucun essai Windows interactif en cours. Le bureau de recette reste nécessaire pour exporter le brouillon existant sans l’émettre ni le dupliquer.

## Accès distant Tailscale PC 32 Go

Les contrôles hors ligne des règles d’accès ont réussi. En attente PC 32 Go / téléphone pour vérifier la connexion depuis un autre réseau, puis le refus lorsque le réseau privé est désactivé. Les paramètres du réseau et les preuves techniques demeurent privés.

## Décisions ou actions attendues

- Prévoir une session Windows de recette pour la reprise du brouillon et les essais des quatre applications.
- Confirmer le scénario de revue du mandat entre comptes distincts.
- Prévoir un téléphone sur un réseau différent pour la recette à distance.
- Confirmer le tag `rag-v1.0.30-rc1` correspondant à la version compilée. Le contrôle de publication refuse `rag-v1.0.7-rc1` pour ce fichier.

## Backlog post-livraison

La qualification des boîtes réelles, iOS et les options payantes de messagerie restent hors de ce lot.
