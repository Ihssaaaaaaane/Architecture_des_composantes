# Architecture des composants — Travaux pratiques

Exercices Java et Spring Boot autour des services REST, de Spring Data REST et de GraphQL.

## Parcourir les travaux

| Travail pratique | Emplacement | Contenu |
| --- | --- | --- |
| Service REST avec Spring Boot | `Développement d'un Service Web REST avec Spring BOOT/` | Archive `tprest.zip` et compte rendu PDF |
| Service GraphQL | `Développement d'un Service Web avec GraphQL et Spring Boot/Architecture-de-composant-TPs-main/bank-service/` | Gestion de clients, comptes bancaires et transactions |
| Spring Data REST | `Développement d'un Service Web avec Spring Data Rest/tpdatarest/` | Entités Article et Categorie, repositories et documentation d'API |

Chaque projet possède sa propre configuration. Il n'y a pas de build Maven à la racine du dépôt.

## Prérequis

- JDK 17.
- Connexion internet pour le premier lancement du Maven Wrapper.
- Les versions de Spring Boot sont propres à chaque projet : 4.0.0 pour GraphQL et 3.1.4 pour Spring Data REST.

## Lancer Spring Data REST

Depuis la racine du dépôt :

```sh
cd "Développement d'un Service Web avec Spring Data Rest/tpdatarest"
sh mvnw spring-boot:run
```

La configuration utilise une base H2 en mémoire. Sur le port Spring Boot par défaut, la documentation est configurée sur `http://localhost:8080/docs-ui` et la console H2 sur `http://localhost:8080/h2`.

## Lancer le service GraphQL

Depuis la racine du dépôt :

```sh
cd "Développement d'un Service Web avec GraphQL et Spring Boot/Architecture-de-composant-TPs-main/bank-service"
sh mvnw spring-boot:run
```

Le service est configuré sur le port `8082`, avec GraphiQL activé. Le schéma se trouve dans `src/main/resources/graphql/schema.graphqls`.

## Tests et vérification

Dans le dossier de chaque projet Maven :

```sh
sh mvnw test
```

Sur Windows, remplacer `sh mvnw` par `mvnw.cmd`. Les chemins et versions ci-dessus ont été vérifiés dans les fichiers du dépôt ; les applications n'ont pas été exécutées pendant cette mise à jour documentaire.

Le travail REST est conservé sous forme d'archive. Il doit être extrait localement avant d'en examiner le code ou de le lancer.
