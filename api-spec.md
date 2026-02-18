# GET /config
Returns platform configs.

{
  "defaultActiveDays": 30,
  "defaultAlgorithm": "ma@v1"
}

# PATCH /config
changes the default configs of the platform.

{
  "defaultAlgorithm": "ma@v2"
}

# POST /jobs
Upsert one or many jobs.

{
  "jobs": [
    {
      "id": "123456789",
      "title": "...",
      "description": "...",
      "companyName": "...",
      "expiresAt": "2026-03-17T00:00:00Z",
      "extra": {}
    }
  ]
}

The id, title, and the description are mandatory.
response body:

```json 
{
  "accepted": 1,
  "rejected": 0,
  "errors": [
    {
      "id": "1234",
      "reason": "missing id"
    }
  ]
}
```

# POST /search
Creates a search and returns searchId and results

```json 
{
  "text": "java backend",
  "location": "Barcelona", 
  "candidate": { "skills": ["java","spring"], "seniority": "senior" },
  "extra":{},  
  "algorithm":"",
  "pagination": { "offset": 0, "limit": 50 }
}
```

response body 
```json 
{
  "searchId": "12345",
  "matches": [
    {"id":  1, "score": 12.34},
    {"id":  2, "score": 1.234}
  ]
}
```

# POST /feedback
Records a specific result for a given searchId.

```json
{ "searchId": "...", "jobId": "...", "action": "impression|click|apply", "timeOfAction": "2026-03-17T00:00:00Z"  }
```

# GET /datasets?start=2026-01-01&end=2026-01-03
Returns the uri of a list of objects containing the dataset from the start time to the end time. Each object 
contains the data for all the searches performed in one specific day.

Response:

```json
{
  "dataSet": [
    {
    "date": "2026-01-01",
    "uri": "s3://somebucket/2026/01/01"
    },
    {
    "date": "2026-01-02",
    "uri": "s3://somebucket/2026/01/02"
    }
  ]
}

```

