# README — Site pédagogique (Examen)

## Contenu
Le fichier `index.html` contient un site one-page prêt à l'emploi. Il couvre :
- Timeline du Web (dates + impact)
- Structure & exemples d'URL, redirections HTTP
- Noms de domaine, DNS et acteurs
- Standards du Web (W3C, WHATWG, ECMA)
- Sécurité : attaques + bonnes pratiques
- Checklist finale et sources

## Étapes rapides pour publier (GitHub -> Vercel)
1. Crée un repo public sur GitHub (ex : `examen-web-2025`).
2. Place `index.html` à la racine.
3. Commandes Git (local) :

```bash
git init
git add index.html README.md
git commit -m "Initial commit — site examen"
git branch -M main
git remote add origin https://github.com/<ton-compte>/<ton-repo>.git
git push -u origin main
