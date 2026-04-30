#  Dashboard Météo

![Dashboard Météo](https://img.shields.io/badge/version-1.0.0-blue?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-green?style=flat-square)
![HTML](https://img.shields.io/badge/HTML-5-orange?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-yellow?style=flat-square)
![Chart.js](https://img.shields.io/badge/Chart.js-4.4.1-pink?style=flat-square)

Un dashboard météo complet, moderne et entièrement responsive — développé en HTML, CSS et JavaScript vanilla avec Chart.js.

> Réalisé par **ANTON NELCON Steve**

<img width="1917" height="907" alt="image" src="https://github.com/user-attachments/assets/92e4855e-11c8-419a-a6b5-3e0de27e0e7c" />

---

##  Aperçu

Lien du site :  https://an-steve.github.io/Dashboard-Meteo/
---

##  Fonctionnalités

> -  **Recherche mondiale** — cherchez n'importe quelle ville dans le monde
> -  **Heure locale** — l'horloge s'adapte automatiquement au fuseau horaire de la ville affichée
> -  **Conditions actuelles** — température, ressenti, point de rosée, description météo
> -  **4 graphiques Chart.js** — températures, probabilité de pluie, humidité, vitesse du vent (24h)
> -  **Boussole animée** — direction du vent en temps réel
> -  **Prévisions 7 jours** — min/max, risque de pluie, vent max par jour
> -  **Prévisions heure par heure** — 24 prochaines heures avec icônes météo
> -  **Lever & coucher du soleil** — horaires précis dans le fuseau local
> -  **8 métriques détaillées** — humidité, vent, pression, visibilité, UV, nébulosité, précipitations, point de rosée
> -  **Dark mode automatique** — s'adapte aux préférences système
> -  **Responsive** — fonctionne sur desktop, tablette et mobile

---

##  Technologies

| Technologie | Rôle |
|---|---|
| **HTML5** | Structure de la page |
| **CSS3** | Styles, animations, dark mode, responsive |
| **JavaScript ES2020** | Logique, appels API, rendu dynamique |
| **[Chart.js 4.4.1](https://www.chartjs.org/)** | Graphiques interactifs |
| **[Open-Meteo API](https://open-meteo.com/)** | Données météo (gratuit, sans clé) |
| **[Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api)** | Géolocalisation des villes |

---

##  Installation

Aucune installation requise. C'est un fichier HTML unique autonome.

```bash
# Cloner le dépôt
git clone https://github.com/votre-utilisateur/dashboard-meteo.git

# Ouvrir dans le navigateur
cd dashboard-meteo
open weather-dashboard.html
```

Ou simplement **double-cliquer** sur `weather-dashboard.html` — ça s'ouvre directement dans votre navigateur.

---

##  Structure du projet

```
dashboard-meteo/
│
├── index.html   # Fichier principal (tout-en-un)
└── README.md                # Ce fichier
```

Tout le code (HTML, CSS, JavaScript) est contenu dans un seul fichier pour une portabilité maximale.

---

##  APIs utilisées

### Open-Meteo (météo)
```
https://api.open-meteo.com/v1/forecast
```
- ✅ Gratuite et open source
- ✅ Aucune clé API requise
- ✅ Données en temps réel

**Paramètres récupérés :**
- `current` — température, humidité, vent, pression, visibilité, UV, nébulosité, précipitations, point de rosée
- `hourly` — température, probabilité de pluie, code météo, vent, humidité (168h)
- `daily` — min/max, précipitations, vent max, UV max, lever/coucher du soleil (7 jours)
- `timezone=auto` — fuseau horaire automatique selon les coordonnées

### Open-Meteo Geocoding (géolocalisation)
```
https://geocoding-api.open-meteo.com/v1/search
```
- ✅ Gratuite et open source
- ✅ Aucune clé API requise
- ✅ Supporte toutes les langues

---

##  Données météo affichées

| Métrique | Description |
|---|---|
|  Température | Température actuelle en °C |
|  Ressenti | Température ressentie en °C |
|  Humidité | Humidité relative en % |
|  Vent | Vitesse et direction du vent en km/h |
|  Rafales | Vitesse des rafales en km/h |
|  Pression | Pression atmosphérique en hPa |
|  Visibilité | Visibilité en km |
|  Nébulosité | Couverture nuageuse en % |
|  Précipitations | Précipitations de la dernière heure en mm |
|  Indice UV | Indice UV avec niveau de risque |
|  Point de rosée | Point de rosée en °C |
|  Lever / Coucher | Horaires dans le fuseau local |

---

##  Design

- **Typographies** : [Fraunces](https://fonts.google.com/specimen/Fraunces) (titres, italique) + [DM Mono](https://fonts.google.com/specimen/DM+Mono) (données, UI)
- **Thème** : Clair par défaut, dark mode automatique via `prefers-color-scheme`
- **Couleurs** : Palette sémantique avec variables CSS
- **Animations** : Loader spinner, barres de progression animées, boussole rotative


---

##  Licence

Ce projet est sous licence **MIT** — libre d'utilisation, modification et distribution.

---

##  Auteur

**ANTON NELCON Steve**

---

*Dashboard météo — données fournies par [Open-Meteo](https://open-meteo.com/) (open source)*
