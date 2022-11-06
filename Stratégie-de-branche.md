Nous utilisons git flow pour la gestion de notre repository. Nous avons donc deux branches principales (main et develop), la branche main est utilisée pour les releases et la branche develop est utilisée pour l'intégration continue.

Des features branches sont créées à chaque fois que des modifications/ajouts doivent être fait à l'application (feature/nom de la branche mais cela est géré par git flow automatiquement). Ces branches doivent être créées sur la branche develop et non la branche main. une fois le travail sur la branche terminée, il faut merge la branche sur develop et supprimer la branche.

Une explication plus détaillée sur git flow et sur la manière dont il faut utiliser les branches est disponible dans la bibliographie.