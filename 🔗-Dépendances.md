Le projet repose sur les dépendances suivantes:

* [Java JDK 18](https://www.oracle.com/java/technologies/javase/jdk18-archive-downloads.html)
* [Apache Maven 3.8.6](https://maven.apache.org/)
* [AWS SDK Java](https://github.com/aws/aws-sdk-java-v2):
    * Avec sous-dépendances: s3, rekognition, regions
* [dotenv-java](https://github.com/cdimascio/dotenv-java)
    > Nous permet de conserver des informations utiles (tels que des credentials) dans des fichiers `.env` afin de faciliter le changement de configuration entre plusieurs infrastructures (dev, prod...). Cette librairie est très simple à mettre en place et très lègère.

* [Jackson](https://github.com/FasterXML/jackson)
   > Jackson est une librairie permettant la sérialisation de données dans différents format en Java. Cette libraire est très populaire dans le monde Java.

