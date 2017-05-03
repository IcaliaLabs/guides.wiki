Here you can find a comprehensive list of the containers and components of the app. 
There is only one bundle (or view) on the application: the bot bundle which is the chat view you see on 
[quotient.icalialabs.com](quotient.icalialabs.com)

## The Bot Bundle
You can find the bot bundle on `client/app/bundles/Bot`, if you go to this folder you will see a list folder. Each folder has a unique purpose for the redux and react application but let's focus on the `containers` and `components` folders.

## Containers
Containers are the components that have a direct communication with the redux store. They are the 'smart' components and they render a 'dump' components which only receive props to display stuff.

* [Bot Container](https://github.com/IcaliaLabs/guides/wiki/react-app#bot-container)
* [Bot Header Container](https://github.com/IcaliaLabs/guides/wiki/react-app#bot-header-container)
* [User Input Container](https://github.com/IcaliaLabs/guides/wiki/react-app#user-input-container)


### Bot Container
The Bot Container is the main container, it's the child of `BotApp` and the parent of everything else.

**Responsible of:**
* Subscribe to the store
* Check if it's time to display the recommendation and dispatch the action to estimate the recommendation based on  the bag points.
* Check if it's time to send an email with the recommendation to the user.
* Check if it's time to send an email to icalia with the summary of the chat.
* Renders `BotComponent`.

### Bot Header Container
The Bot Header renders the header of the chat view.

** Responsible of:**
* Dispatch the action to deactivate bot.
* Dispatch the action to expand, or activate, bot
* Get the bot name from the store and display it in the header

### User Input Container
Renders the User Input Component.

** Responsible of: **
* Dispatch the action to send the user message to the store.
* Set the current type of user input (select, free text, tags, etc.)

## Components
