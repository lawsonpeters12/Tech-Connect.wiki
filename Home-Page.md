## Table of Contents
1. [Introduction] (#introduction)
2. [Creation](#creation)
3. [User Guide](#user-guide)
4. [Academic Calendar](#academic-calendar)
5. [Chat Button](#chat-button)

## Introduction
Home Page contains the app logo, space for the academic calendar, chat space. 

## Creation
To create this page, a class for `HomePage` was created as a `Stateless Widget` and its scaffold was returned with simple text `Home Page` and color to differentiate the different pages. A `Statefulwidget` was used to have the `HomePage` update on its own. The dependencies `http` and `html` were used to take CSS data from the Louisiana Tech Calendar website. A widget for the Louisiana Academic calendar was created that is populated with the previous CSS data. A button was placed for demo and testing purposes. The page was stylized using Flutter's `Container`, `Row`, and `Column` objects. 

## User Guide
To navigate to the `HomePage`, use the center home icon at the bottom. 

## Academic Calendar
Press the `Get Events' button to fetch information from Louisiana Tech Calendar. They are displayed as Event as the title, and Event Info as the subtitle.

## Chat Button
Press the `Chat Bubble Icon` to navigate to the chat menu.