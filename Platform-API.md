Platform API


ntegrate native app message communication to your product without developing and maintaining any infrastructure.
Are you looking for platform-native Sdks to integrate into your app. All you need to do is include the Applozic SDK as a library in your project and a couple of lines of code. We will take care of rest things from server hosting, database, maintenance to analytics.

Create User Account
Create User Account URL: https://applozic.appspot.com/rest/ws/registration/v1/register
Method Type: POST
Content-Type: application/json, application/xml

Parameters: user (json object) will be passed as a parameter with following properties :-

Parameter	Required	Default	Description
userId

Yes

User name

emailId

No

null

User email address

password

No

null

User account password

registrationId

No

null

User device registrationId

contactNumber

No

null

User contact number

countryCode

No

null

User country code

emailVerified

No

false

If user email address is verified then true or else false

timezone

No

Asia/Calcutta

User device timezone

roleName

No

USER

Value should be USER

applicationId

Yes

Id of the application which you had created.

deviceType

Yes

Value should be 1

Parameter Example:

{"userId":"userUniqueId","password":"password","deviceType":1,"emailId":"abc@gmail.com","applicationId":"applozic-sample-app","emailVerified":1}
Response: registrationResponse (json object) will be passed as a response to request with following properties :-

Response	Description
message

Description whether user successfully registered or not. One of the following :REGISTERED, INVALID_EMAILID, INVALID_APPLICATIONID, PASSWORD_REQUIRED, UPDATED

deviceKeyString

User device key

suUserKeyString

User key

lastSyncTime

Time in miliseconds when user device last synced with server

*Note :- If registration process failed then only message property come in json response with description

Create Account Response Example:

{"deviceKeyString":"ahBzfm1vYmktY29tLWFscGhhciYLEgZTdVVzZXIYgICAgNXOoQgMCxIGRGV2aWNlGICAgICAgIAKDA","lastSyncTime":"1437221081897","message":"UPDATED","suUserKeyString":"ahBzfm1vYmktY29tLWFscGhhchMLEgZTdVVzZXIYgICAgNXOoQgM"}

Send Message
SEND MESSAGE URL: https://applozic.appspot.com/rest/ws/mobicomkit/v1/message/send
Method Type: POST
Content-Type: application/json, application/xml

Parameters: messagePxy (json object) will be passed as a parameter with following properties :-

Parameter	Required	Default	Description
to

Yes

User id to which you want to send message

deviceKeyString

Yes

User unique device key

message

Yes

Text Message

type

Yes

Message type

sendToDevice

Response:-

Response	Description
message key

Request is successfully processed

error

In case of any exception contact devashish@applozic.com

UnAuthorized Access

This will come if the emailId and apiKey doesn't match or your API Pack got expired.

DAILY_QUOTA_LIMIT_EXCEEDED

This will come if the 600 API calls per day is crossed

NUMBERS_PER_SMS_LIMIT_CROSSED

This will come if more than 50 numbers are added in a single API call

Limitations:

In order to provide consistent service to all the users, there is a limitation of 600 API calls per day. Per API call, upto 50 comma separated phone numbers are allowed. In case you want to send sms to lets say 100 phone numbers then send 2 separate requests with 50 phone numbers in each request.

Message List
MESSAGE LIST URL: https://applozic.appspot.com/rest/ws/mobicomkit/v1/message/list
Method Type: GET

Parameters:

Parameter	Required	Default	Description
contactNumber

No

Contact Number for which you want to fetch the message

startTime

No

Start Time from when you want to fetch message list. It is number of milliseconds since January 1, 1970, 00:00:00 GMT.

endTime

No

End Time upto when you want to fetch message list. It is number of milliseconds since January 1, 1970, 00:00:00 GMT.

startIndex

Yes

0

Starting Index to fetch messages from list.

pageSize

Yes

200

Number of messages per page you want to fetch.

smsType

No

One of the following : INBOX, OUTBOX, DRAFT, OUTBOX_SENT_FROM_DEVICE, MT_INBOX, MT_OUTBOX.

Note: For fetching the next page of your message list startIndex value should be equal to the sum of pageSize value of all the previous calls.

Response:

{"message":[{"keyString":"agpzfmFwcGxvemljchALEgNTbXMYgICAgK_huQsM","deviceKeyString":"agpzfmFwcGxvemljciYLEgZTdVVzZXIYgICAgK_hmQoMCxIGRGV2aWNlGICAgICAgIAKDA","suUserKeyString":"agpzfmFwcGxvemljchMLEgZTdVVzZXIYgICAgK_hmQoM","to":"123","message":"Hi, how r u??","sent":false,"sendToDevice":true,"shared":false,"createdAtTime":1437565530994,"type":5,"source":1,"contactIds":"9738150...","storeOnDevice":true,"fileMetaKeyStrings":[],"read":true},{"keyString":"agpzfmFwcGxvemljchALEgNTbXMYgICAgPiJrAsM","deviceKeyString":"agpzfmFwcGxvemljciYLEgZTdVVzZXIYgICAgK_hmQoMCxIGRGV2aWNlGICAgICAgIAKDA","suUserKeyString":"agpzfmFwcGxvemljchMLEgZTdVVzZXIYgICAgK_hmQoM","to":"123","message":"i m fine! what about u?","sent":false,"sendToDevice":true,"shared":false,"createdAtTime":1437565473333,"type":5,"source":1,"contactIds":"9738150..","storeOnDevice":true,"fileMetaKeyStrings":[],"read":true}]}

Response	Description
error

In case of any exception contact devashish@applozic.com

null

This will come if message list is empty

UnAuthorized Access

This will come if the emailId and apiKey doesn't match or your API Pack got expired.

Delete Message
DELETE MESSAGE URL: https://applozic.appspot.com/rest/ws/mobicomkit/v1/message/delete
Method Type: GET

Parameters:

Parameter	Required	Default	Description
key

Yes

Message unique key

contactNumber

Yes

Contact Number for which you want to delete message

Response:

Response	Description
success

Request is successfully processed

error

This will come if any exception occurs on server or all the parameters are null. In case of any exception contact devashish@applozic.com

UnAuthorized Access

This will come if the emailId and apiKey doesn't match or your API Pack got expired.

Delete Conversation Thread
DELETE CONVERSATION THREAD URL: https://applozic.appspot.com/rest/ws/mobicomkit/v1/message/delete/conversation.task?contactNumber=userId
Method Type: GET

Parameters:

Parameter	Required	Default	Description
userId

Yes

User for which you want to delete thread

Response:

Response	Description
success

Request is successfully processed

error

This will come if parameter is null or exception. If In case of any exception contact devashish@applozic.com

UnAuthorized Access

This will come if the emailId and apiKey doesn't match or your API Pack got expired.

