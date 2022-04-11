# Welcome to the chatText wiki!

## Installation

1. Classes

The three class ChatText, LayerDB and Database should be copy to your web site. the namespace and use path should also be redefine acording to your foldes.

`namespace classes\chat;`
`use classes\db\LayerDB;`

2. Database

The ChatText.sql is the table structure to save the massages beetwen useres. And should be add to your data base.

`CREATE TABLE `chatText` (`
  ``id` int(11) NOT NULL,`
  ``idSender` int(11) NOT NULL,`
  ``idDestination` int(11) NOT NULL,`
  ``msg` varchar(250) NOT NULL,`
  ``dateTime` timestamp NOT NULL DEFAULT current_timestamp(),`
  ``noRead` int(11) NOT NULL DEFAULT 1`
`) ENGINE=InnoDB DEFAULT CHARSET=latin1;`