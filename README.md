# 📊 Tableau de bord des ventes – Superstore (Excel)

Projet 1 de mon parcours « 12 projets pour devenir Data Analyst ».

![Aperçu du tableau de bord](images/dashboard.png)

## 🎯 Problématique métier

Une entreprise de vente de fournitures de bureau, de meubles et de matériel informatique veut **suivre ses performances commerciales par région et par catégorie**, afin d'**identifier les zones à améliorer**.

## 🧭 Objectif

Construire un **tableau de bord interactif sous Excel** qui présente les KPI clés (ventes, bénéfice, marge), les performances régionales et l'évolution des ventes dans le temps, avec des filtres cliquables.

## 🗂️ Données

- **Jeu de données :** *Sample – Superstore* (Kaggle, jeu d'exemple issu de Tableau)
- **Volume :** 9 994 lignes de commandes, 21 colonnes
- **Période :** 2014 à 2017
- **Principales colonnes :** date de commande, région, segment client, catégorie et sous-catégorie de produit, ventes, quantité, remise, bénéfice

## 🛠️ Outils et compétences

| Domaine | Ce que j'ai utilisé |
|---|---|
| Nettoyage | Power Query (conversion des dates et des nombres au format américain) |
| Formules | SOMME, SOMME.SI, MOYENNE, MOYENNE.SI, MAX, MIN, RECHERCHEV, INDEX + EQUIV |
| Analyse | Tableaux croisés dynamiques (TCD) |
| Visualisation | Graphiques croisés dynamiques, mise en forme conditionnelle des pertes |
| Interactivité | Segments (Région, Catégorie, Année) reliés à tous les TCD |

## 🔎 Démarche

1. **Import et nettoyage** : import du CSV avec Power Query. Les dates (format mois/jour/année) et les montants (séparateur décimal « . ») étaient lus comme du texte par Excel en français. Je les ai convertis avec les paramètres régionaux *Anglais (États-Unis)*.
2. **Vue d'ensemble** : calcul des KPI globaux (ventes, bénéfice, marge, vente moyenne, remise moyenne).
3. **Découpage** : ventes, bénéfice, marge et remise moyenne par région et par catégorie (SOMME.SI / MOYENNE.SI).
4. **Recherche des causes** : analyse par sous-catégorie avec des TCD, puis comparaison avec les remises.
5. **Tableau de bord** : 3 KPI, 3 graphiques et 3 segments, tous reliés entre eux.

## 📈 Résultats clés

**Vue d'ensemble**

| Ventes | Bénéfice | Marge |
|---|---|---|
| 2 297 201 $ | 286 397 $ | 12,5 % |

**Par région**

| Région | Ventes | Bénéfice | Marge | Remise moyenne |
|---|---|---|---|---|
| West | 725 458 $ | 108 418 $ | 15 % | 11 % |
| East | 678 781 $ | 91 523 $ | 13 % | 15 % |
| South | 391 722 $ | 46 749 $ | 12 % | 15 % |
| **Central** | 501 240 $ | 39 706 $ | **8 %** | **24 %** |

**Par catégorie**

| Catégorie | Ventes | Bénéfice | Marge |
|---|---|---|---|
| Technology | 836 154 $ | 145 455 $ | 17,4 % |
| Office Supplies | 719 047 $ | 122 491 $ | 17,0 % |
| **Furniture** | 742 000 $ | 18 451 $ | **2,5 %** |

### Ce que montrent les données

- **Central est la région à améliorer.** Elle a la marge la plus faible (8 %) et accorde les remises les plus fortes (24 % en moyenne, plus du double de West). À Central, 7 sous-catégories sont en perte.
- **La faible marge des meubles vient de deux sous-catégories.** Les **Tables** (-17 725 $) et les **Bookcases** (-3 473 $) perdent de l'argent, avec des remises moyennes de 26 % et 21 %. Les chaises et la décoration, elles, sont rentables.
- **L'effet des remises dépend du produit.** Une remise fait perdre de l'argent quand elle dépasse la marge du produit. Les classeurs (Binders) restent rentables avec 37 % de remise en moyenne, mais passent en perte à Central, où leur remise moyenne atteint 51 %.
- **Les ventes sont en croissance** : de 484 248 $ en 2014 à 733 215 $ en 2017 (+51 %).
- **Les ventes sont saisonnières** : février est le mois le plus faible, avec des pics en mars, septembre, novembre et décembre.

![Tableau de bord filtré sur la région Central](images/dashboard-central.png)

## 💡 Recommandations

1. **Revoir la politique de remise de la région Central**, nettement plus généreuse que celle des autres régions.
2. **Limiter les remises sur les Tables et les Bookcases**, ou revoir leurs prix, car elles sont vendues à perte.
3. **Anticiper la fin d'année** (septembre à décembre) : prévoir plus de stock et de personnel.

## 📁 Contenu du dépôt

| Fichier | Description |
|---|---|
| `dashboard_superstore.xlsx` | Classeur Excel : tableau de bord, TCD, calculs et données nettoyées |
| `images/` | Captures du tableau de bord |
| `README.md` | Présentation du projet |

## 👤 Auteur

**Joseph Baegne** – en reconversion vers le métier de Data Analyst
