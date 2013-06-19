**fixOptions2Values**

This action fixes wrong Types in questionAnswerStore objects.
Usage: http://FLOWINSTANCE_HOST/rest/actions?action=fixOptions2Values

The problem this action addresses is that when cleaned data is uploaded using an excel file, the type of the answer is set according to the type of the question, while the device sets the type according to a different convention. 
 
The action runs through all the questionAnswerStore objects in the data store and makes the following substitutions in the type field:
* PHOTO => IMAGE
* VIDEO => VIDEO
* FREE_TEXT => VALUE
* OPTION => VALUE
* GEO => GEO
* DATE => DATE
* NUMBER => VALUE
* SCAN => VALUE

The action handles 500 items in one call, and invokes new tasks as necessary if there are more items.