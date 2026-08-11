# 📊 Dashboard Finance Personnelle | Excel

Un tableau de bord interactif pour suivre revenus, dépenses, épargne et budget — adapté au contexte sénégalais (FCFA, Wave, Orange Money).

![Dashboard Preview](dashboard-preview.png)

 **Tutoriel vidéo complet** : [lien YouTube à ajouter]

---

##  Objectif du projet

Beaucoup de tutoriels de dashboards Excel utilisent des données US/européennes (dollars, cartes de crédit) peu représentatives du quotidien financier en Afrique de l'Ouest. Ce projet propose un outil de suivi budgétaire pensé pour le contexte local : FCFA, Wave, Orange Money, et des catégories de dépenses réalistes (transport en car rapide, factures SENELEC/SDE, envois familiaux...).

##  Fonctionnalités

- **6 indicateurs clés (KPI)** : Revenu total, Dépenses totales, Épargne nette, Taux d'épargne, Utilisation du budget, Solde actuel
- **8 visualisations interactives** :
  - Revenus vs Dépenses (évolution mensuelle)
  - Dépenses par catégorie (donut)
  - Répartition par moyen de paiement
  - Revenus par catégorie
  - Progression de l'épargne (cumul annuel)
  - Répartition par compte
  - Budget vs Réel par catégorie
  - Suivi des objectifs d'épargne
- **Filtres dynamiques (segments)** : Mois et Moyen de paiement, connectés à l'ensemble des graphiques
- **100% basé sur des Tableaux Croisés Dynamiques** et des formules (`SOMME.SI`, `RECHERCHEV`) — aucune donnée codée en dur

## 🛠️ Compétences techniques démontrées

| Compétence | Application dans le projet |
|---|---|
| Structuration de données | Table source unique et normalisée (325 transactions annuelles) |
| Tableaux Croisés Dynamiques | 8 TCD construits pour alimenter chaque visualisation |
| Formules Excel | `SOMME.SI`, `RECHERCHEV`, cumuls avec `SOMME($X$1:X1)` |
| Data visualisation | Choix de graphique adapté à chaque type de donnée (tendance, répartition, comparaison) |
| Interactivité | Segments (slicers) connectés à plusieurs TCD simultanément |
| Design de dashboard | Grille cohérente, palette de couleurs maîtrisée, hiérarchie visuelle claire |

##  Structure du fichier

```
dashboard-finance-perso.xlsx
├── Dashboard          → Vue d'ensemble avec KPI, graphiques et filtres
├── Data               → Table source (transactions brutes)
├── Budget             → Budgets mensuels de référence par catégorie
├── Objectifs_Epargne  → Objectifs d'épargne et montants atteints
├── TCD_*              → Tableaux croisés dynamiques (un par visualisation)
└── Lisez-moi          → Documentation de la structure des données
```

##  Comment l'utiliser

1. Télécharge le fichier `.xlsx`
2. Remplace les données de la feuille `Data` par tes propres transactions (même structure de colonnes)
3. Actualise les Tableaux Croisés Dynamiques (`Données → Tout actualiser`)
4. Ajuste tes budgets et objectifs d'épargne dans les feuilles dédiées
5. Filtre par mois ou moyen de paiement directement depuis le Dashboard

##  Prochaines améliorations possibles

- [ ] Version Power BI pour une interactivité renforcée
- [ ] Automatisation de l'import des relevés Wave/Orange Money
- [ ] Ajout d'un slicer par catégorie de dépense

---

**Auteure** : Kine Seye
 [Portfolio](https://kine-seye.github.io) · [LinkedIn](https://linkedin.com/in/kine-seye-b513b13ba)
