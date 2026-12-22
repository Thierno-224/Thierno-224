# Thierno Mawiatou Bah

**Développeur full-stack Java / Angular** · Je recherche un CDI à Lyon ou en Île-de-France.

Je développe des API REST avec Spring Boot et des interfaces Angular. J’aime suivre une fonctionnalité de bout en bout, de la règle métier aux tests automatisés et à la livraison avec GitHub Actions et Docker.

## Projets sélectionnés

### [Monde de Dev](https://github.com/Thierno-224/Monde-de-dev) · Java 21, Spring Boot, Angular et MySQL

Sur ce réseau social, les développeurs suivent des thèmes, publient des articles et échangent en commentaires. J’ai testé la publication à deux niveaux. Côté Java, je vérifie que l’article est associé au bon auteur et au bon thème. Côté navigateur, Cypress vérifie qu’un formulaire incomplet bloque la publication et qu’un article valide peut être créé.

[Tests du service Java](https://github.com/Thierno-224/Monde-de-dev/blob/main/back/src/test/java/com/openclassrooms/mddapi/article/ArticleServiceTest.java) · [Scénarios Cypress](https://github.com/Thierno-224/Monde-de-dev/blob/main/front/cypress/e2e/articles/article-create.cy.ts)

### [MicroCRM](https://github.com/Thierno-224/fullstack-devops-pipeline) · GitHub Actions, Docker et ELK

À partir d’une application fournie, j’ai automatisé les tests et la compilation du frontend Angular et du backend Spring Boot. Le pipeline rassemble les rapports de couverture pour SonarQube Cloud et publie les images Docker sur GitHub Container Registry. Pour suivre les erreurs, j’ai centralisé les journaux de Spring Boot et de Caddy dans Kibana via Logstash et Elasticsearch.

[Workflow CI/CD](https://github.com/Thierno-224/fullstack-devops-pipeline/blob/main/.github/workflows/ci.yml) · [Exécutions du pipeline](https://github.com/Thierno-224/fullstack-devops-pipeline/actions) · [Configuration ELK](https://github.com/Thierno-224/fullstack-devops-pipeline/blob/main/docker-compose-elk.yml)

### [ChaTop](https://github.com/Thierno-224/chatop) · Spring Security, JPA et OpenAPI

Cette API permet aux propriétaires de publier une annonce avec une photo et aux locataires de les contacter. J’ai mis en place l’authentification par JWT, la validation des données et la persistance des annonces dans MySQL.

[Service de gestion des annonces](https://github.com/Thierno-224/chatop/blob/main/src/main/java/com/chatop/chatop/rental/RentalService.java) · [Routes de l’API](https://github.com/Thierno-224/chatop#endpoints-de-lapi)

---

Ces trois projets ont été réalisés dans le cadre de mon parcours Java / Angular chez OpenClassrooms.
