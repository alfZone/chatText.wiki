# Welcome to the chatText wiki!

## Installation

### 1. Classes

The four class ChatText, LayerDB, Database, Users and Authentication should be copy to your web site. The namespace and use path should also be redefine acording to your foldes.

`namespace classes\chat;`

`use classes\db\LayerDB;`

**The LayerDB, Database, User and Authentication classes may already exist in your project. Be careful if you decide to change them. Make a backup of that first.**

**a.** The ChartText class has an SQL statement that relates the tables: chatText and table Users (tableUsers).

SELECT idSender, idDestination, msg, s.**name** as sender, s.**photo** as senderFoto, d.**name** as destination, d.**photo** as destinationFoto, chatText.dateTime, :idS as idLog, noRead , chatText.id
FROM chatText INNER JOIN **tableUsers** as s on s.**id**=chatText.idSender 
              INNER JOIN **tableUsers** as d on d.**id**=chatText.idDestination
WHERE idSender=:idS or idDestination=:idS 
ORDER BY chatText.dateTime DESC

In bold we present the users table (tableUsers) and the name, photo and id attributes. It is necessary to customize for your case.

**b.** The Users class must have a mysql statement to display a list of valid users for the site

"listOfUsers" => 'SELECT id, name FROM **tableUsers** WHERE block=0 order by name'

If name is't the name of the field for users name mask as name for more compatability 

for exemple:

"listOfUsers" => 'SELECT id, **nameOfUser as name** FROM tableUsers WHERE block=0 order by nameOfUser '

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

The controllerChat must be added to the site controllers. The controller has 5 methods to perform the operations necessary for sending messages

* `newMsg` - Finds out how many messages have not yet been read (noRead=1)
* `read($id)` - Mark a message with id as noRead=0 (indicate the you read a message)
* `addMsg` - Add a new message.
* `ListaMensagensTrocadas` - Show all messages sent or received by a user. The considered user is the one who is logged into the system
* `LastMessageToRead` - Show the last message to read

To ensure a list of users with access to the site, a method also needs to be added to `ControllerUser.php`

       public function listOfUsers(){
         $pedidos=new Users("listOfUsers"); 
	 echo $pedidos->webService();
	}



### 4. Javascript functions

A js file (`chat.js`) must be added to `/js/code folder` to provide funcions to do all the task needed tor the system.


### 5. Table admin

An optional improvement is to create a script to manage the `TABLE `chatText` `. It can be done using the TableDB object (find more in the other projects I have)

Add the TableDB class to the classes and add `chatManage.php` to the admin folder.

The directive `$table->setTemplate(_CAMINHO_TEMPLATE_ADMIN . "tables.html");` should point to the HTML template for tables (See `tableDB `for more details)

The lines

`$table->setFieldList("idSender",1,"SELECT `id`,`name` FROM `jos_users` order by `name`");`

`$table->setFieldList("idDestination",1,"SELECT `id`,`name` FROM `jos_users` order by `name`");`

shoud be adapte to your system. 

### 6. Routes

7 new routes musk be add to route.php file

`//Users  `
`Route::get(['set' => '/users/lista', 'as' => 'users.listOfUsers'], 'ControllerUser@listOfUsers');`

`//chat`
`Route::get('/chat/manutencao', function(){  require _CAMINHO_ADMIN. "chatGerir.php";});`

`Route::post('/chat/manutencao', function(){  require _CAMINHO_ADMIN. "chatGerir.php";});`

`Route::get(['set' => '/chat/listaMensagens', 'as' => 'users.ListaMensagensTrocadas'], 'ControllerChat@ListaMensagensTrocadas');`

`Route::post(['set' => '/chat/addMsg', 'as' => 'users.addMsg'], 'ControllerChat@addMsg');`

`Route::get(['set' => '/chat/read/{id}', 'as' => 'users.read'], 'ControllerChat@read');`

`Route::get(['set' => '/chat/news', 'as' => 'users.newsMsg'], 'ControllerChat@newsMsg');`

`Route::get(['set' => '/chat/lastMessageToRead', 'as' => 'users.LastMessageToRead'], 'ControllerChat@LastMessageToRead');` 


The constant `_CAMINHO_ADMIN` may not exist and must be adapted to your system, according to the folder where you place `chatGerir.php`.

### 7. The HTML file

We presente a sample HTML file (index.html) that can be adapet to you template system.

a. Prepare the send new message space (we don't need a HTML form for that).


              `<div class="card-footer">`

               `<div class="form-group">`

                `<label>Destinatário</label>`

                `<select class="form-control select2" style="width: 100%;" id="chatTxtDest">`

                        `<option value=-1>... Seleciona um destinatário</option>`

                      `</select>`

              `</div>`

              `<div class="input-group">`

                `<input type="text" id="chatTxtMsg" placeholder="Escreva a mensagem ..." class="form-control">`

                `<span class="input-group-append">`

                      `<button type="button" class="btn btn-primary" onClick="addMsg()">Enviar</button>`

                    `</span>`

              `</div>`

            `</div>`

we need a select to choose the destination (id="chatTxtDest"), a input for type the text (id="chatTxtMsg") and a button to send de message.

**b. To fill up the combobox (select)**

`<script src="https://www.esmonserrate.org//js/code/chat.js"></script>`

  `<script>`
    `renderDestinatarios();`
    `renderChat();`
    `setInterval(renderChatNews, 2000);`
  `</script>`

You need to include de chat.js and run `renderDestinatarios() ` to fill up the select

**c. Indicate an HTML element to be the message body**

The HTML element that will be replaced by existing messages in the database must be named to `id="chatTxt"`

The HTML format of a message is configured in renderChat in chat.js
May have a different format if a message is sent to you or received.

**d. Number of new messages**

There must be an HTML element (id="chatTxtNewMsg") to display the number of new messages we have. If you don't want to have this information, you must hide in chat.js in renderChat the line 

`document.getElementById("chatTxtNewMsg").innerHTML = msgForRead`


**e. Present the last message**

If you want to show the last message received and not yet read, you need to create an HTML element with id="chatLastTxt".
Then format the HTML to renderLastMessageToRead in the chat.js script
And finally add renderLastMessageToRead() to index.html
