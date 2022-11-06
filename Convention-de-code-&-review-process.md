Pour apporter une modification à la codebase, nous utilisons le principe suivant:

1. Créer une branche pour le travail allant être effectué. Cette branche doit être créée à partir de `develop` et le nommage de la branche doit respecter le format suivant:

* `fb/<descriptive_name>` s'il s'agit d'ajout d'une nouvelle fonctionnalité (feature branch).
* `ref/<descriptive_name>` s'il s'agit de refactoring de fonctionnalité existante.
* `fix/<descriptive_name>` s'il s'agit d'une correction de bug

## Review

Lorsque le travail est terminé, ouvrir une pull request vers la branche `develop`, y décrire le travail effectué et demander le review d'un collaborateur. Un autre collaborateur effectuera la review du code et effectuera un merge de la branche si les tests passent et que le code est accepté.