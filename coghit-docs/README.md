# Coghit - Documentation Site Web

Projet MkDocs avec thème Material pour le site web **coghit.fr** - Formations à la souveraineté numérique.

## 📁 Structure du projet

```
coghit-docs/
├── docs/
│   ├── index.md                  # Page d'accueil
│   ├── contact.md                # Page de contact
│   ├── formations/
│   │   └── index.md              # Page des formations
│   └── legal/
│       ├── accessibilite.md      # Accessibilité et handicap
│       ├── cgv.md                # Conditions Générales de Vente
│       ├── mentions.md           # Mentions légales
│       ├── rgpd.md               # Politique de confidentialité
│       └── reclamation.md        # Réclamation
├── mkdocs.yml                    # Configuration MkDocs
├── requirements.txt              # Dépendances Python
├── overrides/
│   └── main.html                 # Template personnalisé
└── assets/
    ├── css/
    │   └── custom.css            # CSS personnalisé
    └── js/
        └── custom.js              # JavaScript personnalisé (optionnel)
```

## 🚀 Installation et exécution

### 1. Cloner le dépôt

```bash
git clone https://github.com/Coghit/coghit.fr.git
cd coghit.fr
```

### 2. Installer les dépendances

```bash
# Créer un environnement virtuel (recommandé)
python -m venv venv
source venv/bin/activate  # Sur Linux/Mac
# ou
venv\Scripts\activate  # Sur Windows

# Installer les dépendances
pip install -r requirements.txt
```

### 3. Lancer le serveur de développement

```bash
mkdocs serve
```

Le site sera accessible à l'adresse : [http://localhost:8000](http://localhost:8000)

### 4. Générer le site statique

```bash
mkdocs build
```

Le site généré sera dans le dossier `site/`.

## 📝 Ajouter du contenu

### Ajouter une nouvelle page

1. Créer un fichier `.md` dans le dossier `docs/` ou un sous-dossier
2. Ajouter la page dans la navigation dans `mkdocs.yml`

### Exemple de structure Markdown

```markdown
---
title: Titre de la page
description: Description pour le SEO
date: 2025-06-23
---

# Titre principal

Contenu de la page...

## Sous-section

Plus de contenu...

[:material-icon: Texte du lien]{: .md-button .md-button--primary }
```

## 🎨 Personnalisation

### Thème Material

La configuration du thème est dans `mkdocs.yml`. Vous pouvez modifier :

- **Couleurs** : `palette.primary` et `palette.accent`
- **Polices** : `font.text` et `font.code`
- **Fonctionnalités** : `features` (navigation, recherche, etc.)

### CSS personnalisé

Ajoutez vos styles dans `assets/css/custom.css`.

### JavaScript personnalisé

Ajoutez vos scripts dans `assets/js/custom.js`.

## 📦 Déploiement

### Déploiement sur GitHub Pages

1. Activer GitHub Pages dans les paramètres du dépôt
2. Sélectionner la branche `gh-pages` ou `main`
3. Configurer l'action GitHub pour le déploiement automatique

### Déploiement manuel

```bash
# Générer le site
mkdocs build

# Déployer sur un serveur (exemple avec rsync)
rsync -avz site/ user@server:/path/to/deploy
```

## 🔧 Configuration avancée

### Plugins activés

- **search** : Recherche dans le site
- **minify** : Minification du HTML
- **social** : Cartes sociales pour les réseaux

### Extensions Markdown

- **admonition** : Blocs d'avertissement (note, warning, etc.)
- **pymdownx.emoji** : Support des emojis
- **pymdownx.tabbed** : Onglets
- **pymdownx.details** : Sections repliables
- **tables** : Support des tableaux

## 📄 Licence

Ce projet est sous licence [MIT](LICENSE).

## 🤝 Contribution

Les contributions sont les bienvenues ! Ouvrez une Pull Request ou un Issue pour proposer des améliorations.

## 📞 Contact

Pour toute question : [contact@coghit.fr](mailto:contact@coghit.fr)
