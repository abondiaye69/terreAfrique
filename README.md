# Terre Afrique (Symfony)

Site vitrine inspiré de la maquette “Association Terre Afrique” avec animations GSAP, héro, sections infos, partenaires, galerie animée et contact.

## Démarrer en local
```bash
cd association
symfony serve -d   # ou php -S localhost:8000 -t public
```

## Dépendances clés
- Symfony 7 (skeleton + Twig)
- GSAP (CDN, animations d’entrée + scroll)

## Git : initialiser et pousser vers GitHub
```bash
cd association
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/abondiaye69/terreAfrique.git
git push -u origin main
```

## Notes
- Images utilisées depuis `public/` (ex: `ecolier.png`, `sarr.png`, `IMG_3337.PNG`).
- Si la fonction Twig `asset()` est utilisée, installer le composant : `composer require symfony/asset` (réseau requis).
