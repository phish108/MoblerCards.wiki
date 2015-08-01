# Signals

MoblerCards uses Signals to inform the Models and Views on the result of asynchronous processes elsewhere in the business logic. 

This page lists all app related signals by Model and explains their purpose. 

## IdentityProvider

### LMSModel

* LMS_INVALID           - Parameter: ServerURL - The ServerURL does not deliver a valid RSD.
* LMS_AVAILABLE         - Parameter: ServerID  - The ServerID is available for requests.
* LMS_UNAVAILABLE       - Parameter: ServerID  - The ServerID is unavailable for requests.
* LMS_DEVICE_READY      - Parameter: ServerID  - The ServerID provided a Request Token 
* LMS_DEVICE_NOTALLOWED - Parameter: ServerID  - The ServerID rejects a Request Token

### UserModel

* ID_AUTHENTICATION_OK       - Parameter: ServerID  - The ServerID accepted the provided user credentials
* ID_AUTHENTICATION_FAILED   - Parameter: ServerID  - The ServerID rejected the user credentials
* ID_AUTHENTICATION_REJECTED - Parameter: ServerID  - The ServerID refuses to authenticate users
* ID_LOGOUT_REQUESTED        - Parameter: ServerID  - The user wishes to disconnect from the ServerID

ID_LOGOUT_REQUESTED is used to signal the last opportunity for the other models synchronising data with the backend. 
The actual logout will continue if the other models respond with *_LOGOUT_READY

## ContentBroker

* CONTENT_LOGOUT_READY - Parameter: ServerID - The content broker has finished cleaning up server related data

## LearningRecordStore

* LRS_LOGOUT_READY - Parameter: ServerID - The LRS has synchronised all remaining data with the backend. 

