### Translation process 
Below, we describe the different steps in the process to add new translation keys.

1. In the code, we use translatable string keys starting with an underscore, such as `\_please_click_save`
2. After the code is saved, we run `ant translate` from the GAE folder in the repo, to scan the whole code for such strings, and put the resulting keys in the file `GAE/src/locale/ui-strings.properties` in alphabetical order. The translate ant task also creates the `en.properties` file from all key-value pairs in `ui-strings.properties`
3. When this is complete, the text value for the key (in this case `Please click save`) is added manually to the `ui-strings.properties` file.
4. After adding the value, we run `ant translate` again, so the newly added values are copied to the `en.properties` file 
5. In the Transifex translation ui, the resource file en.properties is reloaded, and new translation keys can be translated by native speakers. This process results in new translation files, in this case `fr.properties` and `es.properties`. The whole process is described in the Transifex section below.
6. The new translation files `fr.properties` and `es.properties` are added to the `GAE/src/locale` folder and committed to the repo.

### Transifex
