# Site Berinserg

https://berinserg.fr : page d’accueil, mentions légales, confidentialité, pages des e-mails de compte. La branche `main` est le site en ligne.

## Refonte 2027 (branche `refonte`, sortie le 12 janvier 2027)

- `index.html` : tout est dedans (style, textes, script). Couleurs de jour et de nuit en variables au début du style.
- `fonds/` : fonds d’ouverture des deux apps, copiés de leur dossier `assets/`. `b-nacre.webp`, `b-indigo.webp` : B de l’ouverture.
- `captures/<app>-<n>-<jour|nuit>-<428|642>.webp` : vraies captures des branches `refonte` (données d’exemple, « Léa »), 390 × 844 coupées à 760 de haut. Écran normal 428, iPhone 642. Seule la première se charge tout de suite.
- `apercu.jpg` : image des liens partagés. `icone-192.png` : icône du site. `profil.png` : logo pour Google. `curio.png`, `monbudget.png` : images des apps pour Google.
- `confirme/`, `motdepasse/`, `404.html` : même fond, B nacre la nuit et indigo le jour.

## À la sortie

1. Quand les apps répondent sur berinserg.fr : remplacer `berinserg.github.io` par `berinserg.fr` dans `index.html` (boutons, fiche pour Google, page Confidentialité). Pas avant, sinon les boutons ne mènent nulle part.
2. Vérifier la date de la page Confidentialité et celle de `sitemap.xml`.
3. Fusionner dans `main` seulement après le « oui, publie » de Loris.
