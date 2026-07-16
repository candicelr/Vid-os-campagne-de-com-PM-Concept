# Mes Vidéos — Site prêt à héberger

## 📁 Structure
```
mes-videos-site/
├── index.html
├── css/style.css
├── js/script.js
└── videos/
    └── METTRE_TES_VIDEOS_ICI.txt   ← remplace par tes 4 vidéos
```

## ✅ Étapes pour l'utiliser

1. **Ajoute tes vidéos**
   Place tes 4 fichiers vidéo dans le dossier `videos/` et renomme-les :
   `video-1.mp4`, `video-2.mp4`, `video-3.mp4`, `video-4.mp4`
   (ou modifie les noms dans `index.html`, balises `<source src=...>`).

2. **Personnalise les titres et descriptions**
   Dans `index.html`, change les textes "Vidéo 1", "Vidéo 2"... et les
   descriptions sous chaque vidéo.

3. **Teste en local**
   Ouvre simplement `index.html` dans ton navigateur pour vérifier que
   tout fonctionne avant de mettre en ligne.

## 🚀 Héberger sur GitHub Pages (gratuit)

1. Crée un compte sur [github.com](https://github.com) si tu n'en as pas.
2. Crée un nouveau dépôt (repository), par exemple nommé `mes-videos-site`.
3. Mets tous les fichiers de ce dossier (`index.html`, `css/`, `js/`, `videos/`)
   dans ce dépôt :
   - soit en les glissant-déposant sur la page du dépôt GitHub (bouton
     **"Add file" → "Upload files"**),
   - soit en ligne de commande :
     ```
     git init
     git add .
     git commit -m "Premier envoi de mon site vidéo"
     git branch -M main
     git remote add origin https://github.com/TON-PSEUDO/mes-videos-site.git
     git push -u origin main
     ```
4. Une fois les fichiers en ligne, va dans **Settings → Pages** du dépôt.
5. Dans "Branch", choisis `main` et le dossier `/ (root)`, puis clique sur **Save**.
6. Après une minute ou deux, ton site sera visible à l'adresse :
   ```
   https://TON-PSEUDO.github.io/mes-videos-site/
   ```
7. Partage ce lien avec qui tu veux 🎉

## ⚠️ À savoir sur la taille des vidéos
GitHub n'aime pas les gros fichiers (limite stricte de 100 Mo par fichier,
et attention si le dépôt total dépasse quelques Go — avec 4 vidéos ça peut
vite arriver). Si tes vidéos sont lourdes :
- compresse-les (HandBrake, format H.264/mp4, résolution plus basse),
- ou héberge-les sur YouTube/Vimeo et remplace les balises `<video>` dans
  `index.html` par des balises `<iframe>` d'intégration (YouTube te la
  fournit via le bouton "Partager → Intégrer").
