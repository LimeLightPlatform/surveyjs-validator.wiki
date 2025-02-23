Here's an example of a valid request body for a simple form:

`POST /`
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