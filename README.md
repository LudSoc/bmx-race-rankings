# BMX-Race · Classements

**[🇬🇧 English](#english) · [🇫🇷 Français](#français)**

> 🏗️ Architecture de la suite (dépôts, flux de données, workflow hebdo, RGPD) : [docs/ARCHITECTURE.md](https://github.com/LudSoc/bmx-race-stats/blob/main/docs/ARCHITECTURE.md) · Suite architecture (repos, data flow, weekly workflow, GDPR): same link.


---

## English

National BMX Race pilots ranking by performance index: who dominates their
competition most — by category and by club. Built on public
[Sqorz](https://our.sqorz.com) data.

### Live

**[ludsoc.github.io/bmx-race-rankings](https://ludsoc.github.io/bmx-race-rankings/)**

### Tech

Single-file HTML/CSS/JS — no framework, no build step. Hosted on GitHub Pages.
Ranking precomputed weekly (`perf-rankings.json`, built in bmx-race-stats,
vendored copy here). See `spec.md`.

> Community project, not affiliated with Sqorz.

---

## Français

Classement national des pilotes BMX Race par indice de performance : qui domine
le plus sa concurrence — par catégorie et par club. Données publiques
[Sqorz](https://our.sqorz.com).

### Accès

**[ludsoc.github.io/bmx-race-rankings](https://ludsoc.github.io/bmx-race-rankings/)**

### Technique

HTML/CSS/JS en fichier unique — pas de framework, pas d'étape de build. Hébergé
sur GitHub Pages. Classement pré-calculé chaque semaine (`perf-rankings.json`,
construit dans bmx-race-stats, copie versionnée ici). Voir `spec.md`.

> Projet communautaire non officiel, non affilié à Sqorz.

## Licence

Ce projet est sous licence **GNU Affero General Public License v3 (AGPLv3)** — voir `LICENSE`.

Concrètement : vous pouvez utiliser, modifier et repartager ce code (y compris hébergé
sur le web), **à condition de repartager vos modifications sous la même licence**.
© 2026 ludovic.socie — versions antérieures au 14/09/2026 diffusées sous licence MIT.
