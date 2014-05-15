# POST: survey_instances

## Details
Post new instances through the write API //DOES NOT EXIST YET

## Notes
Requires a survey Id and an array of question IDs & value IDs

## Endpoint
http://<<akvoflowdomain>>.appspot.com/rest/survey_instances/[Survey_Id]

## Request payload

| field | description | type |
| --- | --- | --- |
| `surveyId`| Id of the survey that is posted  | Integer | 
| `userId`| ??? | |
| `collectionDate`| Date the value is collected | Unix timestamp |
| `source` | Whether the instance comes from a device or a system | String: "system" or "device"|
| `question_answers`| Holds an array of question-answer pairs | Array |
| `questionID`| Unique ID of the question | Integer | 
| `value`| Value | String | 
| OPTIONAL: `external_questionId` | Possible addition to allow external IDs for questions | Integer |

## Example 

http://akvoflowsandbox.appspot.com/rest/survey_instances/[surveyID]
	
    {"survey_instances": 
        { 
        "surveyId": 4913002,
        "collectionDate": 1398244347036,
        "userID": <userID>, 
        "source": "system",   //NEW: maybe differentiate between systems & devices?
        {"question_answers":
            [{"questionID": "4893003",
            "value": "abcdefg"},
            {"questionID": "4943002",
            "value": "3"},
            {"questionID": "4913002",
            "value": "10"},             
            {...}
            ]
        }
        }
    }
