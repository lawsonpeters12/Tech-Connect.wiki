## Table of Contents
1. [Creation](#creation)
2. [User Guide](#user-guide)

## Creation
To create this page, a class for `ChatPage` was created as a `Stateless Widget` and its scaffold was returned with a 'Campus Chat' ``appBar``, a ``TextField`` where users can submit messages, and widgets for every message that has been sent. When a user submits a message to the chat, it gets sent to the Firestore ``messages`` collection. The backend stores each message's text, information about the sender, and the timestamp of when it was sent. A ``StreamBuilder`` is used for displaying the chat messages in reverse chronological order. The email of the user and timestamp are displayed next to chat messages.


## User Guide
To send messages, type in the bottom ``TextField``, then press Enter or press the icon next to the TextField.
