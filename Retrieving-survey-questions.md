# GET: questions

## Details
Retrieves a list of questions from a selected survey

## Notes
Requires a survey Id

## Endpoint
http://<<akvoflowdomain>>.appspot.com/rest/questions?surveyId=XYZ 


## Request data
| parameter    | description    |
| --- | --- |
| surveyId			| The Id of the survey of which you want to retrieve the questions |

## Response fields
| field | description | type |
| --- | --- | --- |
| `questions.type`		        | The type of the question, choices are FREE_TEXT, OPTION, NUMBER, GEO, PHOTO, VIDEO, DATE, SCAN| String  |
| `questions.path`			| Logical path to the question | String  |
| `questions.displayName`	        | The name of the question as shown on screen	| String  |
| `questions.order` | position (order) of the question in this question group  |   |
| `questions.text ` | name of the question (REDUNDANT?)  | String  |
| `questions.questionTypeString` | The type of the question (REDUNDANT?) | String  |
| `questions.tip` | A question hint that can be shown to the user  | String  |

//identifiers
| `questions.keyId` | The Id of the question  | Integer  |
| `questions.surveyId` | The Id of the survey the question belongs to | Integer  |
| `questions.questionGroupId` | The Id of the question group the question belongs to | Integer  |
| `questions.metricId` | ??  | Integer  |

| `questions.questionOptions` | Contains an array of question options if the question type = OPTIONS  | Array |
| `questions.questionHelpList` | ??  | |
| `questions.questionDependency` | QuestionId of the question this question is dependent on , null otherwise | Integer |
| `questions.optionList` | IDENTICAL TO questionOptions?? | |
| `questions.translationMap` | ??  | |





| `survey.version`		| version of the survey                         | String?? |
| `survey.description`		| Survey description                      	| String   |
| survey.status                 | Status                                        | String   |
| survey.code			| "1.6.8 All Questions" ?			| String   |
| survey.createdDateTime	| Date survey was created                       | Unix timestamp | 
| survey.sector			| ?                                             |   |
| survey.pointType		| ? Point?                                      |   |
| survey.defaultLanguageCode	| Language of the survey                        | Language code (ISO?)|
| survey.requireApproval	| Approval needed to... 			| Boolean |
| survey.lastUpdateDateTime	| Date survey group was last updated		| Unix timestamp | 
| survey.surveyGroupId		| Survey group Id                         	| Integer  |
| survey.questionGroupList	| ??                                            |    |
| survey.sourceID		| 	??                                      |    |
| survey.instanceCount		| null = count of # instances??                 |    |
| survey.keyId			| survey Id                        		| Integer |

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
