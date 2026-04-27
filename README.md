# 🏨 CommoHotel

**Pilotage achats F&B pour groupes hôteliers**

Application web de monitoring des matières premières alimentaires avec analyses de prix, tendances de marché et alertes actionnables.

## Features

- 📊 **Cockpit** - KPI global, alertes critiques, indice portefeuille
- 📈 **Marchés** - Suivi historiques commodités, tendances, comparaisons
- 🛒 **Panier Hôtel** - Indices pondérés par usage (petit-déj, restauration, bar, banquets)
- 🤝 **Fournisseurs** - Écarts prix vs marché, contrats, renégociation
- 🚨 **Alertes** - Surveillance seuils critiques (>8%), variations 30j
- 💼 **Direction** - Vue synthétique budgétaire et exposition risque

## Matières Suivies

Café • Cacao • Lait • Beurre • Farine • Sucre • Jus Orange • Huiles • Porc • Volaille

## KPIs

- Indices F&B (global, petit-déj, restauration, bar)
- Variations 7/30/90/365 jours
- Écart marché vs prix payé
- Exposition budgétaire
- Contrats expirant <30/90j

## Tech Stack

- **Frontend:** HTML5 + CSS3 + Vanilla JavaScript
- **Charts:** Chart.js
- **Data:** Mock data (prêt pour intégration API)
- **Responsive:** Mobile + Desktop

## Utilisation

1. Ouvrir `index.html` dans un navigateur
2. Naviguer avec le sidebar
3. Appliquer les filtres (hôtel, matière, période, usage)
4. Cliquer "Voir fiche" pour détails matière
5. Mode sombre disponible (🌙)

## Architecture Données

### Sources Prioritaires
- **Banque Mondiale** - Historique long commodités
- **FAO Food Price Index** - Tendance alimentaire
- **Trading Economics** - Séries marché temps réel
- **ERP interne** - Prix réellement payés

### Profils Utilisateurs
- Acheteur groupe
- Category manager F&B
- Contrôleur de gestion
- Directeur achats
- Directeur hôtel (vue limitée)
- Administrateur

## Prochaines Étapes

- [ ] Intégration API (Trading Economics, FAO)
- [ ] Backend Node.js + PostgreSQL
- [ ] Import CSV fournisseurs/contrats
- [ ] Export rapports PDF
- [ ] Alertes par email
- [ ] Audit trail des renégociations

## Licence

Propriétaire - B&B Hotels

---

Développé avec ❤️ pour optimiser la chaîne achats F&B
