## Users
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id | integer | pk, not null | 
| name | varchar | not null |  
| username | varchar | not null, unique |                       
| hashedPassword | varchar | not null, unique |              
| createdAt| datetime | not null |   
| updatedAt| datetime | not null | 
***
## Entries
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id | integer | pk, not null | 
| prompt | varchar | not null |  
| response | varchar | not null |  
| type | varchar | not null |  
| userId | integer | fk, not null |                              
| createdAt| datetime | not null |   
| updatedAt| datetime | not null | 
***
## Ratings
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id | integer | pk, not null | 
| rating | integer | not null |  
| userId | integer | not null |                                 
| createdAt| datetime | not null |   
| updatedAt| datetime | not null | 
***
## Affirmations
| **columnName** | **dataTypes** | **constraints**  |
| -------------- | ------------- | ---------------- |
| id | integer | pk, not null | 
| affirmation | varchar | not null |  
| userId | integer | fk, not null | 
| createdAt| datetime | not null |   
| updatedAt| datetime | not null | 