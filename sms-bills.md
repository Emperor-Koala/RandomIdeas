# SMS Bills

This one comes down to one simple idea: I want to be able to get rid of my smartphone, but right now it is also used as a bill-pay system and a bill payment reminder system. I could handle paying the bills just on my computer instead, but I still need the reminder system. That "system" now is seeing the different apps I use to pay the bills and thinking "Oh yeah let me check that". What I want to instead setup is an actual reminder system. 

What I want this to be is:
* a self-hostable server application
* configurable phone number(s) to send reminders to
* ability to add a bill with a URL, reminder message, and a due date
* each day on/after the due date, send an SMS message using a service like Twilio
  * message should include the reminder message, the URL.
  * Reply with "Done" or similar to the text to mark it paid for that month.
* Setup option to message a few days before the due date (e.g. for auto-pay bills)

