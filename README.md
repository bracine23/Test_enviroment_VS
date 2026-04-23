# Mon Projet Python

Un projet Python moderne et bien structuré pour démarrer rapidement.

## 📋 Prérequis

- Python 3.8+
- pip (gestionnaire de paquets Python)

## 🚀 Mise en Marche

### 1. Créer l'environnement virtuel

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 3. Exécuter le projet

```bash
python src/main.py
```

## 📁 Structure du Projet

```
./
├── src/              # Code source principal
│   ├── main.py      # Point d'entrée
│   └── __init__.py  # Package Python
├── tests/           # Tests unitaires
├── requirements.txt # Dépendances du projet
├── pyproject.toml   # Configuration du projet
└── README.md        # Ce fichier
```

## 🧪 Exécuter les Tests

```bash
pip install pytest
pytest tests/
```

## 📦 Ajouter des Dépendances

Pour ajouter une nouvelle dépendance:

```bash
pip install nom_du_package
pip freeze > requirements.txt
```

## 🔧 Configuration Recommandée

### Extensions VS Code
- Python (Microsoft)
- Pylance
- Prettier - Code formatter

### Formatage du Code
```bash
pip install black
black src/
```

### Linting
```bash
pip install pylint
pylint src/
```

## 📝 Licence

Ce projet est libre d'utilisation.

---

Prêt à commencer ? Modifiez `src/main.py` et lancez votre aventure Python ! 🐍
