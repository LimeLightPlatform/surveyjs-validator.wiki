# Description
The given POST body was not a valid JSON document. This service requires both the SurveyJS schema and a form submission payload sent via a JSON document. The reason for the parsing error will be provided as `details`.

A valid request example can be found here: 
https://github.com/LimeLightPlatform/surveyjs-validator/wiki/Valid-Request-Example


# Error Example
```json
{
  "type": "https://github.com/LimeLightPlatform/surveyjs-validator/wiki/JsonParsingError",
  "title": "Invalid JSON",
  "detail": "describes the per instance JSON parsing error"
}
```