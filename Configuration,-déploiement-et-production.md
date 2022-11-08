# Configuration

Nous avons choisis la stratégie d'utiliser les variables d'environnement pour stocker les paramètres de configuration du projet.
Nous avons aussi implémenter le chargement des variables d'environnement avec un fichier `.env` pour une simplification de la mise en production.
Après une discussion avec l'équipe de développement, le fait d'avoir le fichier de configuration à proximité de l'exécutable est pratique.  

# Environnement de production

L'environnement de production est une instance AWS EC2. Nous avons choisi de faire tourner notre application dans un container Docker pour permettre une facilité de configuration et d'adaptation aux prochaines mise à jour et également de préparer une séparation en microservices.

# Déploiement

Nous avons choisis d'utiliser Docker pour exécuter notre délivrable sur l'instance en production. Nous utilisons un `Dockerfile` pour créer une image et un `docker-compose.yml` pour configurer l'exécution.

Le `docker-compose.yml` est le suivant:
```yml
version: '3.9'
services:
  amt-10-rekognition:
    build:
      context: .
      dockerfile: Dockerfile
#   Si on veut utiliser un .env, utiliser la ligne ci-dessous au lieu du tableau environment
#   env_file: .env
    environment:
      AWS_BUCKET_NAME: XXX
      AWS_ACCESS_KEY_ID: XXX
      AWS_SECRET_ACCESS_KEY: XXX
      AWS_REGION: XXX
```

La version actuelle de notre `Dockerfile` utilise le `jar` compilé localement. Nous utilisons une base `amazoncorretto:18-alpine` qui est une version AWS allégé avec Java 18.

Pour la version actuelle, il n'y a pas de CLI donc nous copions l'image d'exemple `main.jpeg` directement dans l'image Docker.
 
```Dockerfile
FROM amazoncorretto:18-alpine
WORKDIR /app
COPY *.jar ./app.jar
COPY main.jpeg ./main.jpeg
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## Pour le futur

Pour le futur, nous avons préparé un `Dockerfile` avec l'étape de build Maven intégré: 

```Dockerfile
FROM maven:3.8-amazoncorretto-18 AS build
WORKDIR /app
COPY . .
RUN mvn install -DskipTests
RUN mvn package -DskipTests

FROM amazoncorretto:18-alpine
WORKDIR /app
COPY --from=build *.jar ./app.jar
COPY main.jpeg ./main.jpeg
ENTRYPOINT ["java", "-jar", "app.jar"]
```

# Execution
Après s'être connecté sur l'instance, entrer les commandes suivantes:

```bash
$ cd app
$ docker compose up
```

L'application s'exécutera dans un container, et son résultat sera affiché en fin d'exécution.