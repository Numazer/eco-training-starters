# Backlog heavy-shop

## Contexte du projet

Le projet represente une boutique catalogue avec listes, recherche, detail produit, panier et checkout simplifie.

## Format attendu

Completer au minimum 3 user stories.
Remplacer chaque champ entre crochets par votre contenu.

## User story 1

- Contexte: En tant qu'utilisateur, je veux que les images des produits se chargent rapidement avec un format optimisé, afin de réduire mon temps de chargement et ma consommation de données.
- Objectif: Réduire le poids des images de 60-70% et le temps de chargement des pages produit de 40%.
- Bonne pratique d eco-conception ciblee: Optimiser et compresser les images (WebP/AVIF, lazy loading, responsive images).
- KPI associe: Poids moyen des images par page, temps de chargement First Contentful Paint (FCP), pourcentage d'images en format moderne.
- Repo ou ecran concerne: Pages liste de produits, pages détail produit, composant ProductImage.
- Critere de reussite: Toutes les images servies en WebP/AVIF avec fallback JPEG, lazy loading implémenté, srcset configuré pour appareils mobiles et desktop.
- Niveau de priorite: haute

## User story 2

- Contexte: En tant que développeur, je veux remplacer le défilement infini par une pagination ou un bouton "Voir plus", afin de contrôler le nombre de requêtes et réduire la consommation réseau et CPU.
- Objectif: Réduire le nombre de requêtes par session de 50% et diminuer la consommation mémoire des pages listant les produits.
- Bonne pratique d eco-conception ciblee: Supprimer le défilement infini et implémenter une pagination ou bouton "Charger plus".
- KPI associe: Nombre moyen de requêtes par session utilisateur, nombre de produits chargés par défaut, mémoire utilisée par la page.
- Repo ou ecran concerne: Pages liste de produits, composant ProductList, endpoint GET /api/products.
- Critere de reussite: Page liste affiche max 20 produits par défaut, bouton "Voir plus" implémenté, scroll infini supprimé, pagination fonctionnelle.
- Niveau de priorite: haute

## User story 3

- Contexte: En tant que responsable de la plateforme, je veux auditer et minimiser les scripts tiers (analytics, publicités), afin de réduire le poids de la page et les risques de sécurité.
- Objectif: Réduire le nombre de scripts tiers de 70%, diminuer le temps d'exécution JavaScript de 35%, charger les scripts non-critiques après consentement.
- Bonne pratique d eco-conception ciblee: Réduire et auditer les scripts et traceurs tiers, charger après consentement utilisateur.
- KPI associe: Nombre de scripts tiers, poids total des scripts tiers, Core Web Vitals (Interaction to Next Paint), taux de consentement utilisateur.
- Repo ou ecran concerne: Pages globales (base App), balise head, endpoint de gestion des consentements.
- Critere de reussite: Audit des scripts tiers complété, scripts redondants supprimés, système de consentement (CMP) implémenté, scripts non-essentiels chargés après consentement.
- Niveau de priorite: haute

## Notes

- Vous pouvez ajouter d autres user stories si necessaire.
- Le niveau de detail attendu doit permettre une priorisation exploitable.
