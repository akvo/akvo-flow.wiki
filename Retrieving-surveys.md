# GET: surveys

## Details
Retrieves a list of surveys on the current Akvo FLOW instance

## Notes
-

## Endpoint
http://<<akvoflowdomain>>.appspot.com/rest/surveys?surveyGroupId=XYZ


## Request data
| parameter | description |
| --- | --- |
| surveyGroupId			| The Id of the survey group you'd like to see the surveys of |

## Response fields
| field | description | type |
| --- | --- | --- |
| `survey.name`		        | The name of the survey                        | String  |
| `survey.path`			| Logical path to the survey                    | String  |
| `survey.displayName`	        | The name of the survey as shown on screen	| String  |
| `survey.version`		| version of the survey                         | String?? |
| `survey.description`		| Survey description                      	| String   |
| `survey.status`                 | Status                                        | String   |
| `survey.code`			| "1.6.8 All Questions" ?			| String   |
| `survey.createdDateTime`	| Date survey was created                       | Unix timestamp | 
| `survey.sector`		| ?                                             |   |
| `survey.pointType`		| ? Point?                                      |   |
| `survey.defaultLanguageCode`	| Language of the survey                        | Language code (ISO?)|
| `survey.requireApproval`	| Approval needed to... 			| Boolean |
| `survey.lastUpdateDateTime`	| Date survey group was last updated		| Unix timestamp | 
| `survey.surveyGroupId`	| Survey group Id                         	| Integer  |
| `survey.questionGroupList`	| ??                                            |    |
| `survey.sourceID`		| 	??                                      |    |
| `survey.instanceCount`	| null = count of # instances??                 |    |
| `survey.keyId`		| survey Id                        		| Integer |

## Example request

http://akvoflowsandbox.appspot.com/rest/surveys?surveyGroupId=4903002
	
    {"surveys":
        [{"name":"1.6.8 All Questions",
        "path":"1.6.8 Ruarcc Test Group",
        "displayName":"1.6.8 All Questions - v.2.0",
        "version":"2.0",
        "description":"survey containing all question types",
        "status":"PUBLISHED",
        "code":"1.6.8 All Questions",
        "createdDateTime":1386667485478,
        "sector":null,
        "pointType":"Point",
        "defaultLanguageCode":"en",
        "requireApproval":false,
        "lastUpdateDateTime":1386669854082,
        "surveyGroupId":4903002,
        "questionGroupList":null,
        "sourceId":null,
        "instanceCount":null,
        "keyId":4913002						//referred to later on as 'SurveyID'
        },
        {...}
        ]
