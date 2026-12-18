# SAFAR ÉLECTROMÉNAGER — Version 2

Boutique responsive de téléphones et d'électroménager, avec demandes d'achat par facilité et espace d'administration. Le projet conserve l'identité visuelle SAFAR fournie dans le projet initial (bleu marine, violet, blanc cassé, typographies Manrope / DM Sans).

## Fonctionnalités

- Deux univers distincts : Téléphones et Électroménager.
- Catalogue, recherche/filtrage existants et fiches produits.
- Prix de vente et simulation indicative mensuelle calculée à partir du prix et de la durée.
- Formulaire de demande par facilité par produit : nom, téléphone, commune, adresse facultative, durée souhaitée, avance et note.
- Stockage local des demandes et messages dans `data/store.json`.
- Administration protégée par session : ajout, modification et suppression des produits ; consultation des demandes ; changement de statut ; consultation et suppression des messages.
- Données initiales de démonstration créées au premier lancement.

## Installation locale

1. Installer Node.js 18 ou plus récent.
2. Ouvrir un terminal dans le dossier du projet.
3. Exécuter `npm install`.
4. (Recommandé) Copier `.env.example` vers `.env` et modifier les identifiants d'administration ainsi que `SESSION_SECRET`.
5. Exécuter `npm start`.
6. Ouvrir `http://localhost:3000`.

## Administration

- URL : `http://localhost:3000/admin`
- Identifiant initial : `admin@safar.dz`
- Mot de passe initial : `Safar@2026!`

**Changez immédiatement ces valeurs avant toute mise en ligne.** Les variables `ADMIN_USER`, `ADMIN_PASSWORD` et `SESSION_SECRET` sont lues depuis l'environnement. Le fichier `.env` est chargé automatiquement au démarrage.

## Données

Les données sont conservées dans `data/store.json`, créé automatiquement au premier lancement. Ce fichier contient les produits, demandes par facilité et messages. Il est ignoré par Git afin de ne pas publier les données clients. Faites des sauvegardes régulières et limitez strictement l'accès au serveur.

## Limites à connaître avant une utilisation réelle

- La demande par facilité est une **demande de contact**, pas une validation automatique de financement ni un contrat.
- Le calcul mensuel affiché est une simulation simple `prix / durée` ; il ne prend pas en compte des frais, marges ou conditions particulières du magasin. Le commerçant doit confirmer les montants définitifs.
- Le panier actuel reste une fonctionnalité côté navigateur ; il ne constitue pas encore une commande enregistrée ni un paiement en ligne.
- Les images ajoutées via l'administration sont fournies par URL ; l'upload de fichiers locaux n'est pas implémenté.
- Pour une mise en production, remplacer le stockage JSON par une base de données adaptée, utiliser un stockage de session persistant, HTTPS, protection CSRF et limitation des tentatives de connexion, politique de confidentialité et sauvegardes. Ne demandez pas de pièces d'identité ou documents sensibles via ce formulaire public.
