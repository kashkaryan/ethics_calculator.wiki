# 1. Entity-Relationship Model
Note: In table definitions, attributes in _italics_ are primary keys
## Entities and Attributes
* User (_email_, full_name, username, password, avatar)
* Status (_user-id_, text, image)
* Conversation ()
* Message (_message-id_, sender-id, reciever-id, text, audio, image, video, max_size)
* Video ()
* Mention ()

## Relationships Between Entities
### Binary Relationships
1. Contact: User and User (one to many)
2. Status: User and Status (one to many)
3. Voice: User and User (one to one)
4. Conversation: User and Messages (one to many)

# 2. Diagram for Relational Schema
![](https://i.ibb.co/J2M5hFb/er-diagram.png)

# 3. NoSQL Version of ER Model
### Collection #1: Users
The documents within this collection are structured as follows:
```
  User: {
    _id: string,
    email: string,
    full_name: string,
    username: string,
    password: string,
    avatar: string (binary image data),
    statuses: [ { status_id: string, 
                  user-id: string, 
                  text: string, 
                  image: string 
                }, 
                { status_id: string, 
                  user-id: string, 
                  text: string, 
                  image: string 
                },
                ... ],
    contacts: [ user_id: string, 
                user_id: string, 
                user_id: string, 
               ... ],
    conversations: [ conversation_id: string,
                     conversation_id: string,
                     conversation_id: string,
                     ...],
  }
```

### Collection #2: Converstations
The documents within this collection are structured as follows:
```
  Conversation: {
    members: [ user:{
                      userDetails
                      },  
             ...]
    messages: [ message-id: string, 
                message-id: string, 
                message-id: string,
             ...]
  }
```

### Collection #3: Messages
The documents within this collection are structured as follows:
```
  Message: {
    message-id: string,
    sender-id: string,
    reciever-id: string,
    text: string,
    media: string (binary),
    mentions: [ mentioner-id: string, 
                mentioner-id: string,
                mentioner-id: string, 
               ...]
    max_size: number
  }
```

### Collection #4: Voice
The documents within this collection are structured as follows:
```
  Voice: {
    voice-id: string,
    sender-id: string,
    reciever-id: string,
    duration: number,
  }
```
### Collection #5: Statuses
The documents within this collection are structured as follows:
```
Status: {
    status_id: string,
    user-id: string,
    text: string,
    image: string (binary image data),
  }
```

# 4. Next Steps
We will be using MongoDB Atlas as our cloud database service provider and Mongoose dependency to create a schema and handle queries, official mongoose documentation can be found here: [Mongoose](https://mongoosejs.com/docs/)