- JUnit v.4.13.2, utilisé pour écrire les tests. Il s'agit d'un des frameworks de tests les plus utilisés et pratique pour les tests unitaires (ce que nous visons sur ce projet). Comme nous avons une bonne expérience sur ce framework et qu'il est souvent conseillé (bonne documentation, on trouve beaucoup d'aide sur le net) nous avons décidé de continuer à l'utiliser.

- aws-sdk-java v.2.18.11, utilisé pour avoir accès à l'API d'AWS facilement. Nous sommes passés à la version 2 du SDK car nous avions quelques soucis avec la version 1. Par exemple pour vérifier si un bucket existait, la recherche se faisait sur l'entièreté des buckets de la région et non ceux qui nous appartenaient. De plus il est conseillé d'utiliser la version 2 pour des raisons de sécurité et de maintenance.

- slf4j-api v.2.0.3, cette dépendance a été ajoutée pas par besoin mais parce que nous avions un message d'erreur qui s'affichait lors de l'utilisation du SDK 2 d'AWS. Nous avons donc décidé de l'intégrer aussi au projet même si nous le l'utilisons pas explicitement pour l'instant.

- java 17 temurin, nous avons décidé d'utiliser cette version de java car elle est LTS.

- Gson v.2.10, utilisé pour permettre la sérialisation et dé-sérialisation de JSON. Nous avons décidé de l'utiliser car lors de nos recherches il nous a semblé être relativement simple d'utilisation et nous avions trouvé beaucoup de documentation pour nous aider.

- maven 3.8, nous avons choisis cet outil pour build notre projet car il est simple à utiliser et nous avons une bonne expérience dessus.
Nous avons ajouté le plug-in maven-assembly-plugin, qui nous permet de faire un package facilement et d'avoir les dépendances intégrées à l'intérieur