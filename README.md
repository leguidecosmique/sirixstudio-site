# Sirix Studio

Site public de Sirix Studio, servi par GitHub Pages.

- Dépôt : `leguidecosmique/sirixstudio-site` (public, gratuit)
- Adresse définitive, une fois le DNS chez OVH en place : https://sirixstudio.fr/
- Adresse provisoire : https://leguidecosmique.github.io/sirixstudio-site/
- Convention d'URL d'un cabinet : `https://sirixstudio.fr/{slug}/`
  - slug = nom en minuscules, tirets pour un nom composé, **sans** préfixe `maitre-`
  - exemples : `/hassler/`, `/chieudji-kakanou/`

Les aperçus portent le bandeau « Aperçu commercial non officiel » et une balise `noindex,nofollow`. Ils ne doivent contenir que des faits sourcés. Pas de prix, pas d'avis, pas de spécialité inventée.

Pour ajouter une maquette : déposer le HTML autonome dans un nouveau dossier à la racine, ajouter une ligne `Disallow` dans `robots.txt`, laisser le bandeau et la balise noindex.

Le fichier `CNAME` fixe le domaine `sirixstudio.fr`. Ne pas toucher aux enregistrements mail du domaine (MX, SPF, DKIM, DMARC) chez OVH.
