## Creation
To create this page, a class for `UserPage` was created as a `Stateless Widget` and its scaffold was returned with simple text `User Page` and color to differentiate the different pages from one another. The User page consists of an `AppBar` at the top with that holds a back button when needed, as well as a profile picture that doubles as a button. This button takes you to an editing page where the user info can be changed. Upon being changed, the changes are stored locally to a `.json` file. 

## User Guide
The `User Page` can be found by clicking the user icon at the bottom left of the navigation bar

![image](https://github.com/lawsonpeters12/Tech-Connect/assets/77171786/75e53eb3-6e93-4f71-b218-bb9ad552d363)


From here, the user can see their Picture, Name, Major, Email, Bio, and Friends. By clicking the profile picture, the user can navigate to the `Edit Profile` page.
 
![Screenshot 2024-02-02 1255282](https://github.com/lawsonpeters12/Tech-Connect/assets/77171786/ff8b8a96-2533-4c81-9367-f7e4a6115a5f)


In the `Edit Profile` page, the user can change their information as needed and click the save button upon completion.

![Screenshot 2024-02-02 1259572](https://github.com/lawsonpeters12/Tech-Connect/assets/77171786/6a5545eb-22d0-44af-8752-c7136e0d5f93)

The User info will be saved and reloaded on the user page when saved.

To access the Student ID, the user will tap the credit card button on the top right of the `User Page`. This will bring up their Student ID. 

## Features
Features include: displaying student information, ability to edit student information, and ability to save student information.

### Logout
The user can logout by tapping the logout icon in the top right of the page. This will bring the user back to the `Login` page.

### Toggle
To toggle between "Tech" and "Dawg" mode, the user can tap on the `slide toggle` button next to the logout button on the top right of the page. This will switch between the two color modes.

### Student ID
To access the Student ID, the user will tap the credit card button on the top right of the `User Page`. This will bring up their Student ID.

### ADD Friend Button
To request adding someone to the user's friends list, there is an `Add Friend` button that is present underneath the user's profile information. 
