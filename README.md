# FitZone · Segmenter des abonnés pour mieux les fidéliser

**Comment la data change la façon de fidéliser des abonnés en salle de sport.**

FitZone est une chaîne de salles de sport fictive. Elle traite tous ses abonnés de la même façon : mêmes offres, mêmes messages. L'objectif de ce projet est de faire émerger, à partir des seules données d'usage, des profils d'abonnés distincts, puis d'associer à chacun une action de fidélisation et un indicateur de suivi.

Projet réalisé dans le cadre du Mastère 2 de l'ESIIA Torcy (Bloc IA, apprentissage non supervisé).

---

## Les données

540 abonnés, décrits par 5 variables :

| Variable | Description |
|---|---|
| `age` | Âge de l'abonné |
| `anciennete_mois` | Ancienneté de l'abonnement, en mois |
| `visites_semaine` | Nombre moyen de visites par semaine |
| `depense_mois_eur` | Dépense mensuelle moyenne, en euros |
| `cours_collectifs_mois` | Nombre de cours collectifs suivis par mois |

Aucune étiquette n'est fournie : il n'existe pas de « bonne réponse » à prédire. C'est un problème d'apprentissage non supervisé.

## La méthode

1. **Standardisation** des 5 variables, pour qu'aucune ne pèse plus qu'une autre dans le calcul des distances.
2. **Méthode du coude** pour choisir le nombre de groupes.
3. **K-means** pour regrouper les abonnés.
4. **Lecture des profils** : moyenne de chaque variable par segment.
5. **ACP** pour visualiser les segments sur un plan et vérifier qu'ils se distinguent bien.

Outils : Python, pandas, scikit-learn, matplotlib.

## Le choix du nombre de groupes

![Méthode du coude](images/methode_du_coude.png)

L'inertie baisse fortement jusqu'à 4 groupes (d'environ 2 700 à 900), puis presque plus au-delà. Passer à 5 groupes reviendrait à scinder un segment existant : on gagnerait en précision, mais sans faire apparaître de nouveau comportement, donc sans nouvelle action marketing à mener.

## Les 4 profils d'abonnés

| Segment | Âge | Ancienneté | Visites / sem. | Dépense / mois | Cours / mois | Effectif |
|---|---|---|---|---|---|---|
| **0 · Les nouveaux inscrits** | 25,6 | 5,5 mois | 3,9 | 55,9 € | 6,0 | 128 |
| **1 · Les anciens fidèles** | 53,5 | 60,2 mois | 2,6 | 75,3 € | 8,7 | 94 |
| **2 · Les abonnés qui ne viennent plus** | 40,7 | 23,0 mois | 1,2 | 32,0 € | 1,1 | 172 |
| **3 · Les sportifs réguliers** | 30,2 | 42,5 mois | 4,7 | 88,7 € | 9,9 | 146 |

![Les segments vus par l'ACP](images/acp_segments.png)

Les deux premières composantes de l'ACP conservent 79 % de l'information des 5 variables. Les 4 segments s'y détachent nettement (violet : nouveaux inscrits · bleu : anciens fidèles · vert : abonnés qui ne viennent plus · jaune : sportifs réguliers), ce qui confirme que la segmentation est solide.

**Le constat principal :** près d'un abonné sur trois (172 sur 540) ne vient presque plus. C'est le segment le plus important, et celui qui présente le plus fort risque de résiliation.

## Une action et un KPI par segment

| Segment | Action de fidélisation | KPI |
|---|---|---|
| **Les nouveaux inscrits** | Programme d'accueil de 3 mois : bilan initial, challenge de 30 jours, puis engagement d'un an proposé au tarif actuel garanti. | Taux de rétention à 3 mois |
| **Les anciens fidèles** | Accès prioritaire aux nouveaux cours et à la réservation, invitation à une soirée membres. La reconnaissance plutôt que la remise. | Taux de renouvellement annuel |
| **Les abonnés qui ne viennent plus** | Relance bienveillante après 14 jours sans visite, avec une séance de reprise offerte. Formule heures creuses proposée uniquement au moment d'une demande de résiliation, pour éviter de cannibaliser les autres offres. | Taux de réactivation (abonnés relancés revenus au moins 1 à 2 fois dans le mois) |
| **Les sportifs réguliers** | Programme de parrainage plafonné, récompensé par une séance privée avec un coach plutôt qu'en argent, et sollicitation d'avis Google. | Nombre de nouveaux abonnés issus du parrainage par mois |

**Priorité recommandée :** agir d'abord sur les abonnés qui ne viennent plus, le segment le plus important et le plus à risque, puis sur les nouveaux inscrits, pour éviter qu'ils ne glissent vers ce même profil.

## Contenu du dépôt

```
fitzone_segmentation.ipynb   Notebook complet, exécuté
images/                      Courbe du coude et projection ACP
```

Les données (`fitzone_abonnes.csv`) proviennent du jeu de données Kaggle « Données TP IA · clustering, ACP et évaluation ». Pour relancer le notebook, ouvrez-le sur Kaggle avec ce jeu de données en entrée, ou placez le fichier CSV à côté du notebook.

## Crédits

Énoncé et données : Mme F. Diallo, formatrice à l'ESIIA Torcy (notebook d'origine publié sous licence Apache 2.0).
Analyse, segmentation et recommandations marketing : Rita Baatote, réalisées avec l'aide d'un assistant IA.
