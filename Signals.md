# Signals

MoblerCards uses Signals to inform the Models and Views on the result of asynchronous processes elsewhere in the business logic. 

This page lists all app related signals by Model and explains their purpose. 

## Controller (index.js)

* **APP_READY**

  _Parameter_: none

  _Description_

  The controller triggers the APP_READY signal after all models and views were properly initialised. 

## IdentityProvider

### LMSModel

* **LMS_INVALID**     
      
  _Parameter_: ServerURL
 
  _Description_

  The ServerURL does not deliver a valid RSD.

* **LMS_AVAILABLE**   
      
  _Parameter_: ServerID 
 
  _Description_

  The ServerID is available for requests. This is called if the ServerID returns a valid RSD.

* **LMS_UNAVAILABLE**       

  _Parameter_: ServerID  

  _Description_

  The ServerID is unavailable for requests.

* **LMS_DEVICE_READY**      

  _Parameter_: ServerID  

  The ServerID provided a Request Token 

* **LMS_DEVICE_NOTALLOWED** 

  _Parameter_: ServerID  

  _Description_

  The ServerID rejects a Request Token

### UserModel

* **ID_AUTHENTICATION_OK**     
  
  _Parameter_: ServerID

  _Description_

  The ServerID accepted the provided user credentials

* **ID_AUTHENTICATION_FAILED**   

  _Parameter_: ServerID

  _Description_

  The ServerID rejected the user credentials

* **ID_AUTHENTICATION_REJECTED**

  _Parameter_: ServerID 

  _Description_

  The ServerID refuses to authenticate users

* **ID_TOKEN_REJECTED**

  _Parameter_: ServerID

  _Description_

  The ServerID rejects the provided Request or Access Token. The LMSModel needs to handle token updates appropriately. 

* **ID_CONNECTION_FAILURE**
 
  _Parameter_: ServerID

  _Description_

  The connection to the server has been interrupted. 

* **ID_LOGOUT_REQUESTED**   
     
  _Parameter_: ServerID  

  _Description_

  The user wishes to disconnect from the ServerID. _ID_LOGOUT_REQUESTED_ is used to signal the last opportunity for the other models synchronising data with the backend. The actual logout will continue if the other models respond with *_LOGOUT_READY

* **ID_LOGOUT_OK**

  _Parameter_: ServerID

  _Description_

  A logout request has been completed and all tokens were removed.

* **ID_SERVER_UNAVAILABLE**

  _Parameter_: ServerID

  _Description_

  The server is temporarily unavailable. 

* **ID_SERVER_FAILURE** 

  _Parameter_: ServerID
  
  _Description_

  The server failed inappropriately to respond to authentication the request (either 500 or 404)

* **ID_PROFILE_OK**

  _Parameter_: ServerID

  _Description_

  The user profile at ServerID has been updated.

## ContentBroker

* **CONTENT_LOGOUT_READY** 

  _Parameter_: ServerID 

  _Description_

  The content broker has finished cleaning up server related data

* **CONTENT_SERVER_FAILURE**

  _Parameter_: ServerID 

  _Description_

  The ServerID responded inappropriately to our request (500).

* **CONTENT_TOKEN_REJECTED**

  _Parameter_: ServerID 

  _Description_

  The ServerID rejected the Token. THE LMSModel needs take appropriate responses  

* **CONTENT_ACCESS_FORBIDDEN**

  _Parameter_: ServerID 

  _Description_

  The ServerID accepts the token but refuses to serve the request. 

* **CONTENT_COURSELIST_UPDATED**

  _Parameter_: ServerID 

  _Description_

  The ServerID provided a course list. This is triggered AFTER the content broker filtered the courses without appropriate content, but BEFORE fetching the content itself. 

  This Signal is also triggered if the content broker updates the course list (e.g. when courses become unavailable). 

* **CONTENT_COURSE_UPDATED**

  _Parameter_: ServerID, CourseID

  _Description_

  The content for CourseID on ServerID has been updated. This Signal is triggered whenever something changes in the course.

* **CONTENT_QUESTION_READY**

  _Parameter_: none

  _Description_

  The next question has been calculated.
  
## LearningRecordStore

* **LRS_LOGOUT_READY** 

  _Parameter_: ServerID

  _Description_

  The LRS has synchronised all remaining data with the backend. 

* **LRS_BADGE_ACHIEVED**
  
  _Parameter_: ServerID, CourseID

  _Description_

  (UNUSED) - This Signal is triggered whenever a new Badge is issued. 

* **LRS_CALCULATION_DONE** 
 
  _Parameter_: ServerID, CourseID

  _Description_

  This signal informations the entire system that the LRS calculations are done. This is ONLY used for delayed transitions to the statistics view and will be used be changed to a Promised call. 