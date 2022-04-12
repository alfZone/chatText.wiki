# Welcome to the chatText wiki!

## Installation

### 1. Classes

The four class ChatText, LayerDB, Database and Authentication should be copy to your web site. The namespace and use path should also be redefine acording to your foldes.

`namespace classes\chat;`

`use classes\db\LayerDB;`

**The LayerDB, Database and Authentication classes may already exist in your project. Be careful if you decide to change them. Make a backup of that first.**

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


### 4. Javascript functions

A js file (`chat.js`) must be added to `/js/code folder` to provide funcions to do all the task needed tor the system.


### 5. Table admin

An optional improvement is to create a script to manage the `TABLE `chatText` `. It can be done using the TableDB object (find more in the other projects I have)

Add the TableDB class to the classes and add `chatManage.php` to the admin folder.

The directive `$tabela->setTemplate(_CAMINHO_TEMPLATE_ADMIN . "tables.html");` should point to the HTML template for tables (See `tableDB `for more details)

The lines

`$tabela->setCampoLista("idSender",1,"SELECT `id`,`name` FROM `jos_users` order by `name`");`

`$tabela->setCampoLista("idDestination",1,"SELECT `id`,`name` FROM `jos_users` order by `name`");`

shoud be adapte to your system. 

### 6. Routes

6 new routes musk be add to route.php file

`//chat`
`Route::get('/chat/manutencao', function(){  require _CAMINHO_ADMIN. "chatGerir.php";});`

`Route::post('/chat/manutencao', function(){  require _CAMINHO_ADMIN. "chatGerir.php";});`

`Route::get(['set' => '/chat/listaMensagens', 'as' => 'users.ListaMensagensTrocadas'], 'ControllerChat@ListaMensagensTrocadas');`

`Route::post(['set' => '/chat/addMsg', 'as' => 'users.addMsg'], 'ControllerChat@addMsg');`

`Route::get(['set' => '/chat/read/{id}', 'as' => 'users.read'], 'ControllerChat@read');`

`Route::get(['set' => '/chat/news', 'as' => 'users.newsMsg'], 'ControllerChat@newsMsg');`


The constant `_CAMINHO_ADMIN` may not exist and must be adapted to your system, according to the folder where you place `chatGerir.php`.