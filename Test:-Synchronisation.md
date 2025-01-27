# Synchronisation Tests

## Installations

### Installation

- [ ] Just install and run! There should be no crash.

### Installation Android (apk)

- [ ] Install the app - it should run after installation. You should see welcome screen with choices of 'Client' or 'Server'.
- [ ] Choose 'Server' as this is our setup for testing :)

## Initialisation

- [ ] Enter something random as the URL, for example 'abcd', random site name and random password and press Enter. Get 'Invalid URL' error.
- [ ] Enter valid URL and press Enter -> get 'Site name not found' error.
- [ ] Enter a valid site name -> get 'Incorrect password' error.
- [ ] Enter valid password. Starts initialising!
- [ ] You now see the login screen. Enter your user details and log into the store.

## Synchronisation UI

- [ ] After login there are usually 1 or 2 pending logs to sync. These should show on the sync icon badge at the bottom left of navigation drawer.
- [ ] Badge shows correctly whether or not the drawer is expanded to full width.
- [ ] When the Sync icon is pressed, a modal appears.
- [ ] When pressing the 'Sync now' button, the 'Number of records to push' should go down to 0, 'Last Sync' and 'User last updated' should be updated to the current time, and Push should move to Pull Central, then Pull Remote, then Integrate. If you are on Remote Site, then it should be `Push V6 -> Push -> Pull Central -> Pull Remote -> Pull V6 -> Integrate`. 
- [ ] The modal can be closed with the `x` in the corner
- [ ] Create an outbound shipment with 1 line. The badge on "Sync" should update promptly. 
- [ ] On Primary Server make a new master list and add 3 items -> sync Open mSupply -> you should get "Pull Central" 4/4. (Should be at least 4, don't be concerned if something extra snuck, but not 50 extra).
- [ ] On Primary make a Customer Invoice with 3 lines to the OMS store. Should get "Pull remote" 4/4, and "Number of records to push" up to 4-5. This for the transfer/inbound shipment made on OMS needing to be sent back to the central server on the next sync cycle.
 
## Reinitialising

- [ ] Get an idea in your head of what data you had, perhaps from all your testing above
- [ ] Clear app data and restart app
- [ ] Reinitialise the app -> you will have to go through the steps above to successfully initialise the site and login again.
- [ ] All your data from previous testing should still be there.

## Version Updates

- [ ] Set up a remote site in previous Open mSupply version. Login and sync -> everything should be working.
- [ ] Now get the latest release version for Open mSupply (usually Vx.x.x-RC5 or something similar).
- [ ] Upgrade your setup and log into your store.
- [ ] Logins should be smooth. No errors after the version upgrade.
- [ ] All the previous data from your testing should still be there. Sync a few times to make sure you don't get sync errors.

# Help Page

- [ ] Clicking on 'User Guide' should bring up a new window, where omSupply documentation is available for reading.
- [ ] There is a 'Contact Us' form

## Contact Form

### Setup:

- [ ] OMS Central MUST be running on desktop - email sending is not supported on Android
- [ ] Install MailHog: https://kinsta.com/blog/mailhog/
- [ ] Then, start MailHog by running mailhog in the command line.
- [ ] Plus these settings in your local.yaml configuration file

`mail:
  host: "localhost"
  port: "1025"
  starttls: false
  username: ""
  password: ""
  from: "no-reply@msupply.foundation"
  interval: 10`

### Testing the Form:

- [ ] The 'Send' button is disabled if:
> - [ ] The email address is empty
> - [ ] The email address is not valid (see a helper message appear)
> - [ ] The body is empty
> - [ ] The Request option has not be chosen
- [ ] If all fields have valid data, the send button is enabled
- [ ] Click 'Send', see that the fields are cleared and a success snack pops up

### Check the email: 

- [ ] Sync to OMS Central
- [ ] Run a manual sync on OMS central
- [ ] Wait up to 10 seconds (or whatever interval you put in local.yaml)
- [ ] Check MailHog (http://localhost:8025/) - you should have received an email with the contents of your contact form
- [ ] Test for both feedback and support request - ensure email mentions the correct contact type

# Footer Options

## User

- [ ] Clicking on your username should open a popup 
- [ ] The heading is the user's name, the username and email are displayed beneath
- [ ] A 'Logout' button is displayed at the bottom of the popup
- [ ] Clicking the 'X' on the top right of the popup will close the popup
- [ ] Clicking 'Logout' will show a confirmation modal confirming if you wish to logout. Clicking 'OK' here will take you to the login screen, where you can enter login details. 

## Language

- [ ] Click on the language to select a new language -> click between each Language to ensure the translations are displaying properly and the layout of the page stays the same (with the exception of Arabic). 
