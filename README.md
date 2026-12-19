<div align="center">

# FunnelFlow

**L’espace de mission de notre équipe pour réussir le projet 1 : analyser le parcours d’achat du Google Merchandise Store avec GA4.**
Six pôles équilibrés, des étapes à cocher, un planning de 7 jours, une relecture croisée en anneau et une banque de questions pour s’entraîner à l’oral, réunis dans une seule page.

[![Démo](https://img.shields.io/badge/Démo_en_ligne-7c6cff?style=for-the-badge)](https://samah-boudallaa.github.io/FunnelFlow/)

![HTML5](https://img.shields.io/badge/HTML5-e34f26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572b6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-f7df1e?logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/déployé_sur-GitHub_Pages-222?logo=github&logoColor=white)

[Contexte](#contexte) · [Équipe](#équipe-et-répartition) · [Fonctionnalités](#fonctionnalités) · [Démarrage](#démarrage-rapide) · [Déploiement](#déploiement-sur-github-pages) · [Personnalisation](#personnalisation)

</div>

---

## Contexte

Projet réalisé dans le module **Analyse de données Web** du Bachelor **Sciences des données** (École Supérieure de Technologie, Université Cadi Ayyad), sous l’encadrement de **Pr. Wafae LAHLAYL**.

**Projet 1 : analyser le parcours d’achat avec GA4.**
Le terrain d’étude est la propriété de démonstration GA4 du **Google Merchandise Store**. Le tunnel à analyser :

```text
Session → view_item → add_to_cart → begin_checkout → purchase
```

Chaque transition est une perte à mesurer : où perd-on les visiteurs, pourquoi (hypothèses, sans conclure à une cause) et que tester pour l’améliorer ? Le projet va du plan de mesure jusqu’à un protocole de test A/B et des recommandations. Les événements disponibles dans GA4 sont toujours à confirmer avant toute analyse, et rien n’est déployé sur le vrai site.

FunnelFlow est l’outil qui nous permet de nous organiser : chacune sait ce qu’elle doit faire, quand, avec quoi, et ce qu’elle doit être capable d’expliquer devant l’enseignante.

---

## Équipe et répartition

Pas de cheffe d’équipe : **six responsables, six pôles, 12 h chacune (72 h au total)**, quatre étapes par pôle. Chaque pôle est relu par une autre membre.

| # | Pôle | Responsable | GitHub | Livrable principal |
|---|---|---|---|---|
| 1 | Cadrage & plan de mesure | **Khadija Rizqy** | [khadija-rizqy](https://github.com/khadija-rizqy) | Plan de mesure + journal de décisions |
| 2 | Acquisition & qualité du trafic | **Khadija El Basri** | [KhadijaElBasri](https://github.com/KhadijaElBasri) | Tableau comparatif des canaux + section Acquisition |
| 3 | Produits & événements e-commerce | **Nezha En-Naji El Idrissi** | [Nezha-en-naji-el-idrissi](https://github.com/Nezha-en-naji-el-idrissi) | Analyse produits + dictionnaire des KPI |
| 4 | Tunnel d’achat & abandons | **Majda Chaaboun** | [majda-chaaboun](https://github.com/majda-chaaboun) | Tunnel chiffré + section Tunnel + contrôle des chiffres |
| 5 | Segmentation & cohortes | **Samah Boudallaa** | [Samah-boudallaa](https://github.com/Samah-boudallaa) | Tunnels segmentés + comparaisons interprétées |
| 6 | Diagnostic, A/B & recommandations | **Chaymae El Bahloul** | [Chaymae-El-Bahloul](https://github.com/Chaymae-El-Bahloul) | Diagnostic, hypothèses, protocole A/B, recommandations |

**Relecture croisée en anneau** : chaque pôle *i* relit le pôle *i + 1* (le pôle 6 relit le pôle 1). Les rôles peuvent tourner (bouton « Faire tourner les pôles » ou tirage au sort) sans changer la charge de travail. Chacune doit pouvoir expliquer tout le projet à l’oral.

---

## Fonctionnalités

### Piloter
- **Tableau de bord** : avancement global, entonnoir animé du tunnel, tâches du jour (J1 à J7) et carte de chaque pôle avec sa progression
- **Ma mission** : choix de son profil, objectif, quatre étapes à cocher (jour, durée, lien utile), livrable, outils, rôle d’équipe, notions à maîtriser pour l’oral, relectrice et relue
- **Planning** en trois vues : diagramme de Gantt sur 7 jours, parcours par pôle, vue jour par jour

### Équipe et données
- **Équipe et relecture** : anneau de relecture, rotation des pôles, tirage au sort et vérification automatique de l’équilibre (étapes, heures, relit, relu par)
- **Livrables** : un livrable principal par pôle, avec statut (À faire, En cours, Terminé) et le dashboard Looker Studio en option, si validé par l’enseignante
- **Données GA4** : où trouver chaque rapport (Événements, Acquisition, Achats e-commerce, Exploration du tunnel, Exploration de cohorte) avec liens vers l’aide Google

### S’entraîner
- **Flashcards Q&R** : 12 questions réparties par pôle, avec filtre par pôle
- **Simulation orale** : une question tirée au hasard et adressée à l’une d’entre nous, chronomètre de 90 secondes, réponse à révéler

### Confort
- Thème **clair** ou **sombre** (suit le système par défaut), adapté au mobile, à la tablette et à l’ordinateur
- Aucune dépendance externe : une seule page HTML

---

## Démarrage rapide

```bash
git clone https://github.com/Samah-boudallaa/FunnelFlow.git
cd FunnelFlow
```

Ouvrir ensuite `index.html` dans le navigateur. Aucune installation n’est nécessaire.

---

## Architecture

```text
FunnelFlow/
├── index.html    # plateforme complète (HTML, CSS et JavaScript)
└── README.md
```

**Choix techniques** : JavaScript sans framework, variables CSS pour les thèmes clair et sombre, icônes SVG intégrées, `localStorage` pour la progression.

---

## Personnalisation

Les données se trouvent au début du script de `index.html`.

```js
// Membres : [nom complet, nom court, identifiant GitHub, couleur 1, couleur 2]
["Nom Prénom", "Prénom", "github-id", "#7c6cff", "#c25bff"],

// Répartition par défaut : décalage entre la liste des membres et les pôles
var S = { off: 2, /* … */ };
```

Chaque pôle (objet de la liste `P`) contient son objectif, ses quatre étapes `[jour, titre, détail, heures, lien]`, son livrable, ses outils, son rôle d’équipe, les notions à maîtriser et ses questions de flashcards.

Avec `off: 2`, la répartition par défaut est celle du tableau ci-dessus (Rizqy au pôle 1, Samah au pôle 5, Chaymae au pôle 6).

---

## Données et confidentialité

- L’avancement, les statuts des livrables et les choix de répartition sont enregistrés **uniquement dans le navigateur** de la personne qui utilise la page : ils ne sont **pas partagés** entre nous
- Aucun compte, aucun serveur, aucun outil d’analyse
- Les données de la démo GA4 sont **historiques** : les chemins de menu et la disponibilité des événements peuvent varier selon la version de l’interface

---

## Roadmap

- [ ] Avancement partagé entre les six membres
- [ ] Export et import de la progression
- [ ] Intégration du dashboard final et de ses captures
- [ ] Questions supplémentaires issues des retours de répétition

---

## Équipe

| | |
|---|---|
| **Samah Boudallaa** | [GitHub](https://github.com/Samah-boudallaa) |
| **Chaymae El Bahloul** | [GitHub](https://github.com/Chaymae-El-Bahloul) |
| **Khadija Rizqy** | [GitHub](https://github.com/khadija-rizqy) |
| **Khadija El Basri** | [GitHub](https://github.com/KhadijaElBasri) |
| **Nezha En-Naji El Idrissi** | [GitHub](https://github.com/Nezha-en-naji-el-idrissi) |
| **Majda Chaaboun** | [GitHub](https://github.com/majda-chaaboun) |


## Licence

Projet pédagogique distribué sous licence **MIT**. Ajoutez un fichier `LICENSE` au dépôt si vous souhaitez l’appliquer.
