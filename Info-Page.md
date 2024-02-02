## Table of Contents
1. [Introduction](#introduction)
2. [Creation](#creation)
3. [User Guide](#user-guide)
4. [Academic Calendar](#academic-calendar)
5. [Chat Button](#chat-button)

## Introduction
Info Page contains the app logo, a scroll-able academic calendar, and an alerts page. 

## Creation
To create this page, a class for `HomePage` was created as a `Stateless Widget` and its scaffold was returned with simple text `Info Page` and color to differentiate the different pages. A `Statefulwidget` was used to have the `HomePage` update on its own. The dependencies `http` and `html` were used to take CSS data from the Louisiana Tech Calendar website. A widget for the Louisiana Academic calendar was created that is populated with the previous CSS data. The Calendar was made scroll-able and shows up to 9 events as of now. The page was stylized using Flutter's `Container`, `Row`, and `Column` objects. The tabs were made with the help of a TabBar, where the Academic Calendar and the Alerts are the children of the TabBar.

## User Guide
To navigate to the `Info Page`, use the center info icon at the bottom. 

![image](https://github.com/lawsonpeters12/Tech-Connect/assets/77171786/7a5e2ddc-e660-4a18-ac2b-86a9b54c72d7)


You can then navigate to the Alerts tab by clicking the exclamation point icon at the top right of the page


![image](https://github.com/lawsonpeters12/Tech-Connect/assets/77171786/5c16734a-5b89-4169-a91c-c59455ae35e0)


## Academic Calendar
Events are displayed as Event as the title, and Event Info as the subtitle. Scrolling down will show all of the Events listed

## Alerts
As of now it is not populated with any data