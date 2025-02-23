# Description
The given SurveyJS schema failed to validate using SurveyJS. SurveyJS errors will be reported under `schema_errors`. The format of `schema_errors` is controlled by SurveyJS as this utility simply dumps the errors without processing. They should be useful for figuring out the issue but you shouldn't try to parse them as the format is subject to change with library changes.

A valid request example can be found here: 
https://github.com/LimeLightPlatform/surveyjs-validator/wiki/Valid-Request-Example


# Error Example
```json
{
  "type": "https://github.com/LimeLightPlatform/surveyjs-validator/wiki/SchemaValidationError",
  "title": "Schema Validation Failed",
  "detail": "See schema_errors",
  "schema_errors": [ ]
}
```