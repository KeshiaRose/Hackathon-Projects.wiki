API: Webhooks\
Difficulty: ⚫⚪⚪⚪\
Requirements: IFTTT Account (Free), Mobile phone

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
----Coming soon----

### Challenge exercises:
1. Change the output method.
2. Add values to the text message.
