# Retrieving questions

| Endpoint                                | Description                                     |
| ---                                     | ---                                             |
| `/questions/<id>`                       | Retrieve a question by id                       |
| `/questions?surveyId=<id>`              | Retrieve a list of questions for a survey       |

A question contains the following data:

| Field                                 | Description                                       | Type           |
| ---                                   | ---                                               | ---            |
| `question.type`                       | The type of the question. One of `"OPTION", ...`  | String         |
| `question.path`                       | ?                                                 | String         |
| `question.displayName`                | The name of the question as shown on screen       | String         |
| `question.immutable`                  | `true` if this question can not be changed        | Boolean        |
| `question.optionList`                 | ?                                                 | ?              |
| `question.questionTypeString`         | Textual representation of the question type       | String         |
| `question.questionGroupId             | ?                                                 | Integer        |
| `question.maxVal`                     | ?                                                 | Number         |
| `question.isName`                     | ?                                                 | Boolean        |
| `question.dependentQuestionAnswer`    | ?                                                 | ?              |
| `question.dependentQuestionId`        | ?                                                 | Integer/null   |
| `question.dependentFlag`              | ?                                                 | Boolean        |
| `question.allowMultipleFlag`          | ?                                                 | Boolean        |
| `question.allowOtherFlag`             | ?                                                 | Boolean        |
| `question.mandatoryFlag`              | `true` if the question is mandatory               | Boolean        |
| `question.tip`                        | Descriptive help text                             | String         |
| `question.collabseable`               | ?                                                 | Boolean        |
| `question.geoLocked`                  | ?                                                 | Boolean        |

WIP!

