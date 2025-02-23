# Description
To validate a SurveyJS form submission a SurveyJS Schema is required. Provide the schema as `schema` under the JSON post body:

```json
{
    "schema": { }
}
```

_Only the pages portion of the schema is required._

Example:
```json
{
  "schema": {
    "pages": [
      {
        "name": "page1",
        "elements": [
          {
            "type": "text",
            "name": "question",
            "isRequired": true,
            "validators": [
              {
                "type": "text",
                "text": "what",
                "minLength": 1
              }
            ]
          }
        ]
      }
    ]
  },
  "data": {
    "question":"answer"
  }
}
```


# Error Details
```
type: "https://github.com/LimeLightPlatform/surveyjs-validator/wiki/SchemaMissingError"
title: "Schema Missing"
detail: "Request payload must contain `schema`, a SurveyJS schema"
```