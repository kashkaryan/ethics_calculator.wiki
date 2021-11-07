## CRUD for Registration
| Function Name|   Paramters  |  Description |
| ------------ | -------------- | ------------- |
| createUser   | | (CREATE) Submit form data to the registration page to register the user, and then redirects to login page |
| loginUser    | | (CREATE) Submits from data to login page to log in and authenticate the user, then redirects to the main page |
| getUser      | | (READ) Fetches both the username and email of the current user              |
| logoutUser   | | (DELETE) Logs out of the user's session and redirects to the login page.        |

## CRUD for Conversation
| Function Name |   Paramters  |  Description |
| ------------ | -------------- | ------------- |
| getAllUserConversations |  | (READ) Fetches all the conversation of user with userId, messages in reverse order, message limit is 10 - 20 for now |
| findSingleConversation |  |  (READ) Fetches a single conversation with consersationId, messages in reverse order, message limit is 10-20 for now |
| createConversation | |  (CREATE) Creates a new conversation with userId and contactId |
| deleteSingleConversation | | (DELETE) Delete a conversation with contactId |

## CRUD for Messages
| Function Name |   Paramters  |  Description |
| ------------ | -------------- | ------------- |
| /message/:id |  | Create a message to a conversation, if unsuccessful send an err |
| /message/:id |  | Deletes a message from a conversation |

## CRUD for Profile
|Function Name |   Paramters  |  Description |
| ------------ | -------------- | ------------- |
| getUser      | | (READ) Retrive the profile information of the user with userId (without password) |
| updateUser   | | (UPDATE) Update the profile information of the user with userId |

## CRUD for Contacts
| Function Name |   Paramters  |  Description |
| ------------ | -------------- | ------------- |
| /contact | | Fetch all the contacts of that user with userId|
| /contact/:id | | Add a new contact of that user with userId to db |
| /contact/:id |  | Delete a contact of that user with userId from db |

## CRUD for Status
| Function Name |   Paramters  |  Description |
| ------------ | -------------- | ------------- |
| /status | | Fetch all the statuses of the user with userId |
| /status/:id |  | Fetch a single status of the user with userId |
| /status/:id | | Add a status of the user with userId in to db | 
| /status/:id |  | Delete a status of the user with userId in to db |
