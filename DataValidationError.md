# Description
The given SurveyJS form submission (`data`) failed to validate using SurveyJS against the given `schema`. SurveyJS validation errors will be reported under `data_errors`. The format of `data_errors` is controlled by SurveyJS as this utility simply dumps the errors without processing. They should be useful for figuring out the issue but you shouldn't try to parse them as the format is subject to change with library changes.

A valid request example can be found here: 
https://github.com/LimeLightPlatform/surveyjs-validator/wiki/Valid-Request-Example


# Error Example
```json
{
  "type": "https://github.com/LimeLightPlatform/surveyjs-validator/wiki/DataValidationError",
  "title": "Data Validation Failed",
  "detail": "See data_errors",
  "data_errors": [ ]
}
```