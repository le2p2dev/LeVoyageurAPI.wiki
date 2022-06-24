Technologies:
* NodeJs : https://nodejs.org/en/
* ExpressJs : https://expressjs.com
* Sequelize : https://sequelize.org

***

Architecture:

Le projet est structuré selon le design pattern MVC, le model, contient l'entité, le contrôleurs logique, et la routes fait le lien entre la vue utilisateur et les contrôleurs.

***

Model:

Un model est la definition d'une entité, qui sera générée en base de donnée par Sequelize, un exemple est disponible [ici](https://github.com/le2p2dev/LeVoyageurAPI/blob/main/models/model.exemple)

Controller:

Le contrôleur défini le fonctionnement attendu lors d'un appel a une route de l'API, un exemple est disponible [ici](https://github.com/le2p2dev/LeVoyageurAPI/blob/main/controllers/controller.exemple) 

Route:

Les routes sont les fonctions appelées par le client lorsqu'il veut faire un action sur une entité de la base de données, un exemple est disponible [ici](https://github.com/le2p2dev/LeVoyageurAPI/blob/main/routes/route.exemple) 

Middleware:

Les middleware permettent de limiter les appels BDD, par exemple tout les routes qui commenceront par /api/user/:id/, auront stockées dans l'object request, un object User, qui contiendra toutes les informations de l'utilisateur portant l'ID.
Pour l'utiliser, il suffit de le créer, et de l'ajouter dans le fichier [index.js](https://github.com/le2p2dev/LeVoyageurAPI/blob/main/src/index.js) dans la section MIDDLEWARE, a la suite de ceux existant.
***

