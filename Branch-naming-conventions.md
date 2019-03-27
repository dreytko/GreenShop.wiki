For the sake of standardization, we are using these conventions in branch names:
1. Branch names consist of lowercase words, separated by slash '/', splitting branches into groups.
2. In case we need a group to have several words in its name, we use '-' as a separator.
3. As the first part of the branch we are using these labels:
* **models** - changes in Entities and their Interfaces
* **service** - work made for business logic and micro service
* **ui** - front-end part of the project, as well design and layout
* **tests** - for branches made for test maintenance.
  > **NOTA BENE**: tests should be made in service branches, testing every new or changed method. This label is only for work with the test project (like dependencies, migrations, etc).
* **devops** - different enhancement, related to the configuration of the project, like CI, DB maintenance, writing configs, etc.
* **hotfix** - for bugfixes.
* **refactor** - for refactoring, that couldn't be referred to any type above.