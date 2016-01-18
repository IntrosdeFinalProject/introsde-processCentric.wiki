Welcome to the introsde-processCentric wiki!

# Process Centric Service

This service serves all requests coming directly from a user (from application interface). This is the gateway to all other modules/services in an application context. This layer is doing nothing but redirecting a request to a proper underlying service or a set of services. 

## Endpoints

### PUT/processCentric/updateHP

https://damp-sea-9180.herokuapp.com/introsde/processCentric/updateHP

**Description**

Updates the health profile measure and checks if the goal is hit. Gets also motivational quote and picture that will be shown to the user when the goal is hit/ not hit (depending on the outcome).
**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Body example**

` {`
      `"measureName": "steps",`
      `"value": "3000"`
    `}`

**Response example**

`{`
  `"comparisonInfo": {`
    `"result": "ok",`
    `"measure": "steps",`
    `"goalValue": 3000,`
    `"lifeStatusValue": 3000`
  `},`
  `"updatedHP": {`
    `"measureValueUpdated": 3000,`
    `"measureName": "steps"`
  `},`
  `"resultInfo": {`
    `"picture_url": "https://scontent.cdninstagram.com/hphotos-xap1/t51.2885-15/s640x640/sh0.08/e35/12393746_1569758549915767_1726773952_n.jpg",`
    `"quote": "Where I come from, gettin' visual is habitual."`
  `}`
`}`


### PUT/processCentric/updateGoal

https://damp-sea-9180.herokuapp.com/introsde/processCentric/updateGoal

**Description**

Updates the goal.

**Content type**

APPLICATION_JSON

**Success response**

Code 200

**Error response**

Code 204

**Body example**

`{`
      `"type": "steps",`
      `"value": "3000",`
      `"idGoal": "1"`
      
    `}`

**Response example**

`{`
      `"type": "steps",`
      `"value": "3000",`
      `"idGoal": "1"`
      
    `}`