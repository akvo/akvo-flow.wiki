# GET: question_groups

## Details
Retrieves a list of question groups of the selected survey

## Notes
Requires a survey Id

## Endpoint
http://<<akvoflowdomain>>.appspot.com/rest/question_groups?surveyId=XYZ 


## Request data
| parameter    | description    |
| --- | --- |
| `surveyId`			| The Id of the survey of which you want to retrieve the question groups |

## Response fields
| field | description | type |
| --- | --- | --- |
| `question_groups.name`	        | The name of the group | String  |
| `question_groups.path`	        | Logical path to the group | String  |
| `question_groups.displayName`	        | The name of the group as shown on screen	| String  |
| `question_groups.description`		| Survey description                      	| String   |
| `question_groups.code`		| The name of the survey (REDUNDANT?)		| String   |
| `question_groups.keyId`		| survey Id                        		| Integer |
| `question_groups.surveyId`            | ??	| String   |
| `question_groups.questionMap`   	| ??              |  | 
| `question_groups.order`       	| position (order) of the question group in this survey	| Integer | 


## Example request

http://akvoflowsandbox.appspot.com/rest/question_groups&surveyId=4913002

    {"question_groups":
        [{
        "name":"Group 1",
        "path":"1.6.8 Ruarcc Test Group/1.6.8 All Questions",
        "displayName":"Group 1",
        "description":null,
        "code":"Group 1",
        "keyId":4923002,
        "surveyId":4913002,
        "questionMap":null,
        "order":1}
        ]
    }
