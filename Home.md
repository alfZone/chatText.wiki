# Welcome to the chatText wiki!

## Installation

### 1. Classes

The four class ChatText, LayerDB, Database, Authentication should be copy to your web site. the namespace and use path should also be redefine acording to your foldes.

`namespace classes\chat;`

`use classes\db\LayerDB;`

### 2. Database

The ChatText.sql is the table structure to save the massages beetwen useres. And should be add to your data base.

* `TABLE `chatText` `
> *   `id` - is the key and should be auto-increment
> *   `idSender` - is an id of the user that send a message
> *   `idDestination`  - is the id for the destination of the message
> *   `msg` - Is the text of the message
> *   `dateTime` - Is the current_timestamp() for the message
> *   `noRead` - is a flag to control the read os the message for the destination

### 3. Controllers

The controllerChat must be added to the site controllers. The controller has 4 methods to perform the operations necessary for sending messages

* `newMsg` - Finds out how many messages have not yet been read (noRead=1)
* `read($id)` - Mark a message with id as noRead=0 (indicate the you read a message)
* `addMsg` - Add a new message.
* `ListaMensagensTrocada`s - Show all messages sent or received by a user. The considered user is the one who is logged into the system


4. Javascript functions

A js file (chat.js) must be added to /js/code folder to provide funcions to do all the task needed tor the system.

