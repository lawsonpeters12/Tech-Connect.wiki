## Table of Contents
1. [Creation](#creation)
2. [User Guide](#user-guide)

## Creation
The `ChatPage` consists of an ``appBar``, a ``StreamBuilder``, and a ``TextField``. The ``appBar`` consists of a menu icon that allows the user to choose what `Chat Topic` they want to chat in, as well as the title of the current chat. The ``StreamBuilder`` displays texts and images that that are stored in the Firestore ``messages`` collection in reverse chronological order. Firestore stores the content of every message, the user who sent it, the timestamp it was sent, `Chat Topic` it was sent in, and whether it is is an image or text. The ``TextField`` allows users to type and send messages. There is also a camera button, which allows to user to send messages. The popup allows the user to take a picture or choose from gallery.

![](https://github.com/lawsonpeters12/Tech-Connect/blob/fungusdev/tech_connect/images/chat.PNG)

![](https://github.com/lawsonpeters12/Tech-Connect/blob/fungusdev/tech_connect/images/sendimage.PNG)


![](https://github.com/lawsonpeters12/Tech-Connect/blob/fungusdev/tech_connect/images/topic.PNG)




## User Guide
To send messages, type in the bottom ``TextField``, then press Enter or press the icon next to the TextField.
