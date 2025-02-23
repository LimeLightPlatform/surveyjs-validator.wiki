# Description
The given POST body was not a valid JSON document. This service requires both the SurveyJS schema and a form submission payload sent via a JSON document. The reason for the parsing error will be provided as `details`.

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
type: "https://github.com/LimeLightPlatform/surveyjs-validator/wiki/JsonParsingError"
title: "Invalid JSON"
detail: "describes the per instance JSON parsing error"
```