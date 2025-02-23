# Description
To validate a SurveyJS form submission a SurveyJS Schema is required. Provide the schema as `schema` under the JSON post body:

```json
{
    "schema": {...},
    "data": {...}
}
```

_Only the pages portion of the schema is required._

A valid request example can be found here: 
https://github.com/LimeLightPlatform/surveyjs-validator/wiki/Valid-Request-Example


# Error Example
```json
{
  "type": "https://github.com/LimeLightPlatform/surveyjs-validator/wiki/SchemaMissingError",
  "title": "Schema Missing",
  "detail": "Request payload must contain `schema`, a SurveyJS schema"
}
```