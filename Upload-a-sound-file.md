# Upload a sound file

Uploads a sound file for a user's profile

## URL

POST https://api.sounddate.com/profile/sound

## Headers

| Header Name | Description | Required | Values |
| --- |  --- |  --- |  --- | 
|Bearer   | Access token  |  Required |  See Authorization section |
| Content-Type  | The format of the sound file to upload  | Optional   |  audio/mpeg or audio/x-wav. Default is auido/mpeg  |
| Accept  | The format of the returned data  | Optional  | application/xml or application/json. Default is application/json  |

## POST or PUT Body

The sound file.


## Sample Request

POSt https://api.sounddate.com/profile/sound

Bearer: (access token)
Content-type: (audio/mpeg
Accept: application/json

(sound file)

# Response

| Element | Description | Type | Notes |
| --- |  --- |  --- |  --- | 
| ID  | The ID of the new sound file  | Integer  |   |
| Length  |The length of the sound file   | float  |  length is in seconds |

# Sample Response

(Sometimes this information will be in an Objects section, and this section will just link to it.)

```
{
   "id": 3543,   
   "length": 19.8 
}

```

# Retrieve a list of sound files

Retrieves the following list of profile sound file URLs and their lengths for the specified user.

## URL

GET https://api.sounddate.com/user/{user id}/profile/sound

## Query Parameters

| Parameter | Description | Type | Required| Notes |
| --- |  --- |  --- |  --- | --- |
|sortOrder|The order to return the sound file information.|String | Optional| Valid values: mostRecent, earliest, shortest, longest. Default is most recent.|

Note:  
* mostRecent returns the most recent sound files to the earliest.  
* Earliest returns the earliest sound files to the most recent. 
* Shortest returns the shortest sound files to longest. 
* Longest returns the longest sound files to the shortest. 

## Headers 

| Header name | Description |Required | Values |
| --- |  --- |  --- |  --- | 
|Bearer| Access token| Required| See Authorization section.|
|Accept | The format of the returned data| Optional| application/xml or application/json. Default is application/json.

## Sample Request

GET

https://api.sounddate.com/user/345354/profile/sound?sortOrder=shortest 

Bearer: {access token} 
Accept: application/json 

## Response 

| Element | Description | Type | Notes |
| --- |  --- |  --- |  --- | 
|soundFiles| List of sound file information| Array|
|id| The ID of the sound file| Integer|
|URL| The URL of the sound file| String|
|Length| The length of the sound file| float|The length in seconds|

## Sample Response 

```

{   "soundFiles": [     
{              
"id": 23456,        
"url": "https://api.sounddate.com/profile/sound/23456.mp3",        
"length": 11.2     
},     
{              
"id": 24559,        
"url": "https://api.sounddate.com/profile/sound/24559.mp3",        
"length": 19.8    
 }   
]
}  
```



## Status Codes and Errors


The following table lists the returned HTTP status codes.

| Code | Description | Notes |
| --- |  --- |  --- | 
| 200  |  OK |  Sound file was successfully added |
|  401 |  Unauthorized | Access token is invalid  |
| 413  |  Request entry too large |  Uploaded sound file is longer than five minutes |


