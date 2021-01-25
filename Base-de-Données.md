# Base de Données
Pour le stockage des données nous avons utilisé une base de données MySQL hebergée sur une machine linux EC2 dans le cloud AWS.  
Nous utilisons 3 tables pour stocker les données : 
* users
* mobilities
* partners

## Users
Représente un compte utilisateur de l'application.
### Colonnes :
* user_id -> ID
* username -> nom d'utilisateur
* password -> mot de passe hashé
* created_at -> date de création du compte
* admin -> booléen indiquant les droits de l'utilisateur
* promotion -> promotion de l'utilisateur
* firstname -> prénom
* lastname -> nom
* email -> adresse mail
* comment -> commentaire sur l'utilisateur

## Mobilities
Associe un utilisateur et un partenaire avec une date de début et une date de fin pour décrire une demande de mobilité
### Colonnes
* mobility_id -> ID
* date_start -> date de début
* date_stop -> date de fin
* partner_id -> ID de la destination de la mobilité
* user_id -> ID de l'utilisateur

## Partners
Représente un partenaire de l'école, par exemple une université.
### Colonnes
* partner_id -> ID
* name -> nom du partenaire
* location1 -> coordonnée latitude
* location2 -> coordonnée longitude
* country -> pays du partenaire
* city -> ville du partenaire