# Contexte

Le but de ce projet est de proposer un service d’optimisation à travers le web.

# Problématique

De nombreuses entreprises ont maintenant besoin d’optimiser des services ou des productions (gestion de stocks, conception, etc.). Le projet consiste à proposer un service d’optimisation à travers le web où le client est capable de fournir la fonction à optimiser et l’application mène l’algorithme d’optimisation. L’application est conçue sur le principe de client-serveur. Le serveur dirige l’algorithme d’optimisation et demande au client la valeur du critère à optimiser. Le client ne communique pas la fonction à optimiser mais répond aux requêtes du serveur : à chaque solution candidate proposée par le serveur, le client répond par la valeur du critère. Cette architecture possède de nombreux avantages :

- elle permet de garantir la confidentialité du problème (et des licences relatives pour calculer le critère à optimiser),
- elle évite le déploiement une application côté client, — elle reporte le coût du calcul côté client,
- elle permet aussi au serveur d’enregistrer les performances d’algorithmes sur un grand ensemble de problèmes d’optimisation afin de les améliorer par la suite.


# Travail à réaliser

Les deux principaux défis technologiques de ce projet consistent à définir le protocole de communication et le stockage des solutions candidates évaluées. Les communications pourront être définies à l’aide du protocole de communication protobuf qui permet de définir un message. Les quantités de données envisagées sont potentiellement très importantes et très certainement non structurées. Une base de données de type nosql est donc envisagée. Les étapes du travail sont les suivantes :

- Réaliser le protocole de communication à l’aide de protobuf.
- Réaliser une base de données nosql pouvant stocker l’ensemble des informations de l’optimisation.
- Réaliser un serveur organisant le service ente l’algorithme d’optimisation et le client.
- Réaliser un scénario de test minimal avec un algorithme d’optimisation simple côté serveur et une fonction à optimiser simple côté client.
A noter que le sujet est suffisamment ouvert pour que les étudiants puissent proposer leur propre approche, qui pourra si le temps le permet d’ajouter une composante d’apprentissage à ce problème.

# Compétences et outils

Les compétences sont essentiellement autour des bases de données, des services web, et de l’enseignement de Recherche Opérationnelle.
