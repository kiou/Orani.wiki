### Créer un bundle:
* php bin/console generate:bundle

### Créer une entité:
* php bin/console generate:doctrine:entity

### Mettre à jour une entité: 
* php bin/console doctrine:generate:entities AppActualiteBundle:Actualite

### Mettre à jour la base de donnée:
* php bin/console doctrine:schema:update --force
* php bin/console doctrine:schema:update --dump-sql

### Afficher la liste des services disponible:
* php app/console container:debug

### Nettoyer le cache:
* php bin/console cache:clear
* php bin/console cache:clear --env=prod

### Load fixture:
* php bin/console doctrine:fixtures:load
(utiliser l’option --append pour ajouter à la base de donnée sans écraser le reste)

### Créer un formulaire type:
* php bin/console doctrine:generate:form UserBundle:User

### Afficher la liste des routes:
* php bin/console debug:router
