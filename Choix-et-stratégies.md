# Configuration

Nous avons choisis la stratégie d'utiliser les variables d'environnement pour stocker les paramètres de configuration du projet.
Nous avons aussi implémenter le chargement des variables d'environnement avec un fichier `.env` pour une simplification de la mise en production.
Après une discussion avec l'équipe de développement, le fait d'avoir le fichier de configuration à proximité de l'exécutable est pratique.  

# Environnement de production

L'environnement de production est une instance AWS EC2. Nous avons choisi de faire tourner notre application dans un container Docker pour permettre une facilité de configuration et d'adaptation aux prochaines mise à jour et également de préparer une séparation en microservices.