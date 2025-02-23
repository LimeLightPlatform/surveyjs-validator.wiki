# Description
To validate a SurveyJS form submission a SurveyJS form submission (`data`) is required. Provide the data as `data` under the JSON post body:

```json
{
    "schema": {...},
    "data": {...}
}
```

A valid request example can be found here: 
https://github.com/LimeLightPlatform/surveyjs-validator/wiki/Valid-Request-Example


# Error Example
```json
{
  "type": "https://github.com/LimeLightPlatform/surveyjs-validator/wiki/DataMissingError",
  "title": "Data Missing",
  "detail": "Request payload must contain `data`, a SurveyJS form submission"
}
```