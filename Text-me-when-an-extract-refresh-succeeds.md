API: Webhooks\
Difficulty: ⚫⚪⚪⚪\
Requirements: [IFTTT Account (Free)](https://ifttt.com), [Postman](https://www.getpostman.com/), Mobile phone

This mini project will show you how to set up a webhook that triggers when an extract refresh fails and sends you a text. Webhooks are a way for services to be notified of events that happen in Tableau Server/Online. This example will show you the basics of getting a simple integration set up.

### Set up the receiving service
1. If you do not already have an IFTTT account you can sign up for one [here](https://ifttt.com).
2. Once logged in, go to "My Applets" and create a new applet.
3. Select "this", then search for "webhooks" and select it.
4. Choose the trigger of "Receive a web request".
5. Give your event a name (remember this for later) and click "Create trigger".
6. Select "that", then click on "SMS". If this is your first time using the SMS service you will need to connect it by adding and verifying your phone number.
7. Choose the action of "Send me an SMS". 
8. Edit the message that is being sent and click "Create action"
9. Click Finish

### Test the IFTTT setup
1. Go to your "MY Applets" page and click on the Services tab
2. Click on Webhooks.
3. Click on Settings.
4. Find the URL on the page and go there. It should look something like `https://maker.ifttt.com/use/<key>`.
5. Under "Make a POST or GET web request to:" edit the {event} to what you named your event above.
6. Click "Test It" and you should get a text!

### Set up the webhook in Tableau Server/Online
1. Download the [Postman collection fo Webhooks](https://github.com/tableau/webhooks-docs/blob/master/Postman-Collection-Tableau-Webhooks.json).
2. Open [Postman](https://www.getpostman.com/)
3. Click File > Import and choose the Postman collection you downloaded. The collection appears on the left.
4. To configure the variables in the collection, click the ellipsis beside the collection name in the left sidebar.
5. Click Edit.
6. Click the Variables tab, change the Tableau_Server variable to the correct server. Click Update.
7. Drill down on the collection (this tutorial will be using JSON) and click Sign-in, this will create a new tab for your request.
8. Click on **Body** and you should see the following:
```
{
  "credentials": {
     "site": {
        "contentUrl": ""
     },
     "name": "<Replace_Me>",
     "password": "<Replace_Me>"
  }
}
```
9. Add your specific site, username and password to the body, for example:
```
{
  "credentials": {
     "site": {
        "contentUrl": "myawesomesite"
     },
     "name": "janedoe",
     "password": "securepassword123"
  }
}
```
_Note: the contentUrl is what you see in the address bar when you go to that site on Server/Online. For example: "My Awesome Site" might be "myawesomesite"._\
10. Click **Send**
11. If everything was successful, below the body you should see a response similar to this:
```
{
    "credentials": {
        "site": {
            "id": "7ah7244b-g106-4f70-b5cb-960053c9982qu",
            "contentUrl": "myawesomesite"
        },
        "user": {
            "id": "db9lo9b2-1hg3-46h4-824f-6a09abid109cx"
        },
        "token": "QHUpb3fsRH6AQuQhfharpRQ|UZgGfdcaAOokMtFaNOfHKd7CcbB0My8QWLf"
    }
}
```

### Challenge exercises:
1. Change the output method.
2. Add values to the text message.
