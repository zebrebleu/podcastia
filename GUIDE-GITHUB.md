# Guide : mettre Studio·IA sur GitHub Pages

## Ce qu'il te faut au départ

- Un compte GitHub (gratuit) → https://github.com/signup
- C'est tout. Pas besoin d'installer Git, pas besoin de ligne de commande.

---

## Étape 1 — Créer un nouveau dépôt GitHub

1. Connecte-toi sur https://github.com
2. En haut à droite, clique sur le **+** puis **New repository**
3. Donne-lui un nom : par exemple `studio-ia` ou `mon-podcast-ia`
4. Coche **Public** (obligatoire pour GitHub Pages gratuit)
5. **Ne coche pas** "Add a README file" (on va envoyer nos propres fichiers)
6. Clique sur **Create repository**

## Étape 2 — Envoyer tes fichiers

Sur la page de ton dépôt vide, tu vas voir un lien **uploading an existing file**. Clique dessus.

Ensuite, glisse-dépose ces 3 fichiers dans la zone qui apparaît :

- `index.html`
- `episodes.json`
- `README.md`

En bas, clique sur **Commit changes**.

## Étape 3 — Activer GitHub Pages

1. Sur la page de ton dépôt, clique sur l'onglet **Settings** (en haut à droite)
2. Dans le menu de gauche, clique sur **Pages**
3. Sous "Build and deployment", "Source", choisis **Deploy from a branch**
4. Sous "Branch", choisis **main** et **/ (root)**, puis clique sur **Save**

## Étape 4 — Attendre 1 à 2 minutes

GitHub publie ton site. Reviens sur la page **Settings → Pages** au bout d'une minute. Tu verras apparaître :

> Your site is live at https://TON-PSEUDO.github.io/studio-ia/

Clique sur le lien. C'est ton site ! 🎉

## Étape 5 — Sur ton téléphone

Ouvre l'URL dans Safari (iPhone) ou Chrome (Android).

**Pour avoir une icône sur l'écran d'accueil :**

- **iPhone (Safari)** : icône Partager (carré avec flèche) → "Sur l'écran d'accueil"
- **Android (Chrome)** : menu ⋮ → "Ajouter à l'écran d'accueil"

Et voilà, ton podcast IA est sur ton téléphone, comme une vraie app.

---

## Pour ajouter un nouvel épisode plus tard

1. Dans Claude, demande-moi : *"Écris-moi un épisode sur [sujet] au format JSON"*
2. Je te donnerai un bloc JSON
3. Sur GitHub, va dans ton dépôt → ouvre `episodes.json`
4. Clique sur l'icône crayon ✏️ en haut à droite pour éditer
5. Avant le `]` final, ajoute une virgule puis colle le nouvel épisode
6. En bas, clique sur **Commit changes**

Le site se met à jour tout seul en quelques secondes.

---

## Format d'un épisode JSON

Pour information, voici la structure attendue :

```json
{
  "id": "identifiant-court",
  "title": "Titre de l'épisode",
  "description": "Description courte",
  "level": "Débutant",
  "duration": "~20 min",
  "lines": [
    {"speaker": "LEA", "text": "..."},
    {"speaker": "MARC", "text": "..."}
  ]
}
```

## Astuce — tester en local avant d'envoyer

Pour tester sur ton ordi avant de mettre en ligne, tu ne peux pas juste double-cliquer sur `index.html` (le navigateur bloque le chargement de `episodes.json` à cause d'une règle de sécurité).

**Solution simple** avec Python :

```bash
cd dossier-du-site
python3 -m http.server 8000
```

Puis ouvre http://localhost:8000 dans ton navigateur.

Ou alternative : envoie directement sur GitHub, c'est rapide à tester en ligne.
