This is the Survey data model:
![data model](http://fieldleveloperationswatch.s3.amazonaws.com/images/WFPDomainModel.png)

Tables:
## common fields
* Key key
* Date createdDateTime
* Date lastUpdateDateTime
* Long lastUpdateUserId
* Long createUserId

## SurveyGroup
* String name
* String code
* String description

## Survey
* String code
* String name
* String desc
* Status status
* Double version
* String path
* Long surveyGroupId
* String pointType
* String defaultLanguageCode
* Boolean requireApproval

## QuestionGroup
* String name
* String desc
* String code
* String path
* Long surveyId
* Integer order

## Question
* Type type
* String tip
* String text
* Boolean dependentFlag
* Boolean allowMultipleFlag
* Boolean allowOtherFlag
* Boolean Collapseable
* Boolean immutable
* Long dependentQuestionId
* String dependentQuestionAnswer
* Long questionGroupId
* Long surveyId
* Integer order
* Boolean mandatoryFlag
* String path
* String referenceId
* Boolean allowDecimal
* Boolean allowSign
* Double minVal
* Double maxVal
* Boolean isName

## QuestionOption
* String code
* String text
* Long questionId
* Integer order

## QuestionHelpMedia
* String resourceUrl
* Type type
* String text
* Long QuestionId
