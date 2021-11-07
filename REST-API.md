##  [Swagger](https://app.swaggerhub.com/apis/teamzjyd/teamzjyd-chat-app/1)
Account Username: teamzjyd <br />
Account Password: 5K%AnS&Y)V2(a5}y

## Routes for Registration
| URI          |   HTTP Method  |  Request body | Response body                     | Description    |
| ------------ | -------------- | ------------- | --------------------------------- | -------------- |
| account/register    |     POST       |{username, password, full_name, email} | Redirect             | Submit form data to the registration page to register the user, and then redirects to login page |
| account/login       |     POST       |{email, password}        | Redirect             | Submits from data to login page to log in and authenticate the user, then redirects to the main page |
| account/user        |     GET        |     N/A                    | {id, username, email, img}    | Fetches both the username and email of the current user              |
| account/logout      |     DELETE     |     N/A                    | Redirect             | Logs out of the user's session and redirects to the login page.        |

## Routes for Conversation
| URI          |   HTTP Method  |  Request body | Response body                                | Description    |
| ------------ | -------------- | ------------- | -------------------------------------------- | -------------- |
| /conversation | GET          | {userId} | {conversations} | Fetches all the conversation of user with userId, messages in reverse order, message limit is 10 - 20 for now |
| /conversation/:id | GET | {conversationId} | {contactId, messages} | Fetches a single conversation with consersationId, messages in reverse order, message limit is 10-20 for now |
| /conversation/:id | POST | {userId, contactId} | Redirect| Creates a new conversation with userId and contactId |
| /conversation/:id | DELETE | {contactId, conversationId} | Redirect | Delete a conversation with contactId |

## Routes for Messages
| URI          |   HTTP Method  |  Request body | Response body                                | Description    |
| ------------ | -------------- | ------------- | -------------------------------------------- | -------------- |
| /message/:id | POST | {contactId, messageBody} | {message} or {err} | Create a message to a conversation, if unsuccessful send an err |
| /message/:id | DELETE |  {contactId, messageId} | N/A | Deletes a message from a conversation |
| /message/fetchMentionData | GET |  {} | { allUsers }| Gets the users to be used in mention search |
 /message/msgDetails/:details | GET |  { [messageId] } | { [message object] }| Gets metadata for all details in the array passed |

## Routes for Profile
| URI          |   HTTP Method  |  Request body | Response body                                | Description    |
| ------------ | -------------- | ------------- | -------------------------------------------- | -------------- |
| /profile/:username     | GET            | {username} | {user} | Retrive the profile information of the user with userId (without password) |
| /profile | POST | {username, password, avatar} | {user}  | Update the profile information of the user with userId |

## Routes for Contacts
| URI          |   HTTP Method  |  Request body | Response body                                | Description    |
| ------------ | -------------- | ------------- | -------------------------------------------- | -------------- |
| /contact | GET | {userId} | {contacts} | Fetch all the contacts of that user with userId|
| /contact/:id | POST | {userId, contactId} | {contact} | Add a new contact of that user with userId to db |
| /contact/:id | DELETE | {userId, contactId} | N/A | Delete a contact of that user with userId from db |

## Routes for Status
| URI          |   HTTP Method  |  Request body | Response body                                | Description    |
| ------------ | -------------- | ------------- | -------------------------------------------- | -------------- |
| /status | GET | {userId} | {statuses} | Fetch all the statuses of the user with userId |
| /status/:id | GET |  {userId} | {status} | Fetch a single status of the user with userId |
| /status/:id | POST | {userId} | {status} | Add a status of the user with userId in to db | 
| /status/:id | DELETE | {userId} | {status} | Delete a status of the user with userId in to db |

NOTE /status/:id GET {userId} {status} get a single status (may not be needed)

