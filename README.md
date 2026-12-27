# Plateforme de révision en ligne

Application web de révision qui réunit des ressources pédagogiques payantes dans une bibliothèque personnelle. Les apprenants peuvent parcourir un catalogue organisé par matières, acheter un pack de contenus et retrouver les ressources auxquelles leur accès leur donne droit.

## Fonctionnalités

### Catalogue et gestion des contenus

- Catalogue de matières, examens, packs et ressources pédagogiques.
- Organisation administrable de l’ordre des matières, ressources et packs.
- Packs avec niveau, prix, contenu et période de disponibilité propres.
- Annonces de contenus à venir sans exposer les ressources ni permettre leur achat avant publication.
- Bibliothèque privée qui contrôle l’accès aux ressources en fonction du compte et de la période de validité du pack.

### Révision et consultation

- Ressources consultables dans une bibliothèque personnelle après activation des droits.
- Lecteur PDF intégré avec affichage continu des documents.
- QCM interactifs avec correction et vérification des réponses côté serveur.
- Suivi de progression des ressources.
- Vidéos pédagogiques et parcours de bienvenue configurables.
- Filigrane optionnel sur certains documents pour rappeler leur usage personnel.

### Comptes et parcours d’achat

- Achat possible sans créer un compte au préalable, puis activation du compte par email.
- Connexion, récupération sécurisée de compte et gestion de session unique.
- Paiement par Stripe Checkout avec confirmation par webhook signé ; le retour du navigateur ne suffit pas à valider une commande.
- Codes promotionnels, parrainage avec remise sur le premier achat éligible et accès dédié à certaines offres.
- Attribution d’accès liée aux droits achetés, distincte de la simple confirmation de paiement.

### Outils de gestion

- Interface d’administration pour gérer les matières, ressources, packs, offres, commandes et accès.
- Ordre de présentation et disponibilité des contenus configurables.
- Emails transactionnels de compte et de commande traités par une file dédiée.
- Documents de commande archivés et exports administratifs contrôlés.
- Indicateurs agrégés de fréquentation, avec rétention limitée et sans suivi des parcours individuels.

## Architecture et technologies

- Python et Django pour l’application, les règles métier et l’administration.
- PostgreSQL pour les données en production.
- Stripe pour le parcours de paiement et la confirmation des transactions.
- JavaScript et CSS pour l’interface et les interactions dans la bibliothèque.
- PDF.js pour la consultation des documents PDF.
- Docker, Gunicorn et Nginx pour le déploiement de l’application.
- Tests automatisés couvrant notamment les comptes, les paiements, les accès, les ressources et les règles de sécurité.

## À propos de ce dépôt

Ce dépôt public est une présentation fonctionnelle du projet et de ses choix techniques. Le code source, les supports pédagogiques et les détails opérationnels restent privés. Les descriptions ci-dessus résument les fonctionnalités implémentées ; elles ne constituent ni une promesse de disponibilité permanente ni une certification de sécurité ou de conformité.
