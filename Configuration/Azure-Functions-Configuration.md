# PoliceIncidents Azure Functions

You can find PoliceIncidents Azure function in Azure Portal in PoliceIncidents resource group. There is only one resource of "Function App" type. It contains all functions.

There are 5 Azure Functions in the app.

In case you need any HTTP triggered function's url, you have to click on the name of that function, and click "Get function url" in opened page:
![Function Url](/.attachments/Screenshot%202021-04-02%20163828-a7a38477-2c46-4103-a400-2dd4224de804.png)


## Application Settings


|Key|Value|
|--|--|
| PoliceIncidentsConnectionString | Azure database connection string |


## Create incident function contract.

To create a new incident in the SitMan app, you have to send HTTP POST request to the "CreateIncident" function with Content-Type: application/json and next JSON body:

```
{
  "id": "string",
  "title": "test",
  "description": "string",
  "webEOCLink": "string",
  "location": "string"
}

```
|Key|Value|
|--|--|
| id | Incident Id |
| title | Incident title |
| description | Incident description|
| webEOCLink | Link to the incident |
| location | Incident location |



Postman examle:
![Postman](/.attachments/Screenshot%202021-04-02%20165820-8472d354-207c-45c2-a099-902d3d79251b.png)
