# PUT: question_answer

## Details
Update a value of an existing survey instance

## Notes
Requires a survey instance Id and a question Id

## Endpoint
http://<<akvoflowdomain>>.appspot.com/rest/question_answers/[Question_Answer_Id]

## Request payload

| field | description | type |
| --- | --- | --- |
| `value`| The new value | Type depends on question type | 
| `arbitratyNumber`| ??? | |
| `collectionDate`| Date the value is collected | Unix timestamp |
| `keyId`| _Question_answer Id = Unique Id for this value_ | Integer | 
| `oldValue` | Appears not to be used| |
| `questionID`| Id of the question | Integer | 
| `questionText` | Question text | String | 
| `surveyId`| Survey Id | Integer |
| `surveyInstanceId`| Survey Instance Id | Integer | 
| `type`| Type of answer expected | String | 


## Example 

http://akvoflowsandbox.appspot.com/rest/question_answers/8703018
	
    {"question_answer": { 
        "value": "abcdefg"               //The new value
        "arbitratyNumber": null, 
        "collectionDate": 1398244347036,
        "keyId": 8703018,
        "oldValue": null,
        "questionID": "4893003",
        "questionText": "free text question",
        "surveyId": 4913002,
        "surveyInstanceId": 8723018,
        "type": "VALUE",
        }
    }

