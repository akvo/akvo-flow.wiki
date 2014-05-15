# GET: survey_groups

## Details
Retrieves a list of survey groups on the current Akvo FLOW instance

## Notes
-

## Endpoint
http://<<akvoflowdomain>>.appspot.com/rest/survey_groups 


## Request data
-

## Response fields
| field | description | type |
| --- | --- | --- |
| `survey_groups.name`		        | The name of the survey                        | String  |
| `survey_groups.displayName`	        | The name of the survey as shown on screen	| String  |
| `survey_groups.description`		| Survey description                      	| String   |
| `survey_groups.code`			| The name of the survey (REDUNDANT?)		| String   |
| `survey_groups.surveyList`            | ??	| String   |
| `survey_groups.createdDateTime`	| Date survey was created               | Unix timestamp | 
| `survey_groups.lastUpdateDateTime`	| Date survey group was last updated	| Unix timestamp | 
| `survey_groups.keyId`			| survey Id                        		| Integer |

## Example request

http://akvoflowsandbox.appspot.com/rest/survey_groups

    {"survey_groups": 
        [{
        "name":"1.6.8 Ruarcc Test Group",
        "displayName":"1.6.8 Ruarcc Test Group",
        "description":"",
        "code":"1.6.8 Ruarcc Test Group",
        "surveyList":null,
        "lastUpdateDateTime":1386667262241,
        "createdDateTime":1386667262241,
        "keyId":4903002}
        ,
        {...}
        ]
