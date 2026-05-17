# TP1 - IA Générative et Agentique

Ce dépôt contient le notebook `tp1.ipynb`, où j'ai testé plusieurs fonctionnalités LLM: tokenisation, génération de texte, génération d'image, vision multimodale et analyse de sentiment.

## Ce que j'ai fait dans `tp1.ipynb`

1. Chargement de l'environnement avec `python-dotenv`.
2. Analyse de tokens avec `tiktoken` sur un prompt en français.
3. Appel de `ChatOpenAI (gpt-4o-mini)` pour expliquer ce qu'est un agent IA.
4. Appel de `ChatOllama (qwen3.5:397b-cloud)` avec sortie en Markdown.
5. Génération d'image via un tool `image_generation` (chien qui danse).
6. Chargement et affichage d'une image locale `rag.png`.
7. Encodage en base64 et description d'image (vision multimodale).
8. Prompting zéro-shot pour faire une analyse de sentiment par aspects (`screen`, `keybloard`, `pad`) avec sortie JSON.

## Méthode pour que ça marche

### 1) Installer les dépendances

```bash
uv sync
```

### 2) Préparer les variables d'environnement

Créer un fichier `.env` et ajouter les clés API nécessaires selon les modèles utilisés (ex: OpenAI, Ollama cloud, etc.).

### 3) Lancer le notebook

```bash
uv run jupyter notebook tp1.ipynb
```

### 4) Exécuter les cellules dans l'ordre

Exécuter de la cellule 1 jusqu'à la dernière pour éviter les erreurs de variables non définies.

## Résultats obtenus

- Tokenisation: le prompt `"vous etes un expert en ia agentique"` donne `9` tokens.
- Génération de texte: réponse correcte sur la définition d'un agent IA.
- Réponse Markdown: explication de l'ENSET.
- Génération d'image: image d'un chien qui danse.
- Vision: description de l'image `rag.png`.
- Analyse de sentiment (JSON): catégories et polarités retournées correctement.

Exemple de sortie sentiment:

```json
{
  "category": ["screen", "keybloard", "pad"],
  "polarity": ["positive", "negative", "negative"]
}
```

## Captures d'écran des résultats



### Résultat 1 - Tokenisation

![alt text](screenshots\image.png)

### Résultat 2 - Réponse LLM (Agent IA / ENSET)

![alt text](screenshots\image-1.png.png)

### Résultat 3 - Génération d'image

![alt text](screenshots\image-2.png)

### Résultat 4 - Analyse de `rag.png`

![alt text](screenshots\image-3.png)
### Résultat 5 - JSON de sentiment
![alt text](screenshots\image-4.png)


