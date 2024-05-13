# Setup
- [ ] To begin, enable the store preference for mobile: Uses Vaccine Module (see the [store preferences](https://docs.msupply.org.nz/other_stuff:virtual_stores#preferences_tab) documentation for how to do this).
- [ ] In the Vaccines section turn on `view sensor details` and `edit sensor location` 
- [ ] The user should be default user to the store in which the temperature data will be saved
- [ ] The user must have the omSupply permission of `Cold chain API access`
- [ ] The default store assigned to the user should be the store which the temperature data will be associated with
- [ ] The store should be the part of the site that Open mSupply is synchronising with (The omSupply should include the correct store )
- [ ] After the setup the Open mSupply store should be ready to get all the information of Cold chain application if connection is made fromm the CCA app

# Monitoring

### Chart
- [ ] When clicking on the 'Chart' tab, you should see a graph with a summary of temperature logs from all the sensors you have connected. 
- [ ] The chart can be interacted with, e.g. if you click on any area of a graph, you should see a tooltip pop up with the information at that point of time. The tooltip will include date, time, sensor name and the temperature. 
- [ ] If there is an ongoing breach, you will see a red triangle mark with an exclamation sign, which you can tap on -> a tooltip will pop up with the information about the breach. You should be able to see the sensor name, type of breach, location, start and end (if ended), and a button 'View all breaches' which you can click on. When clicked on, it will take you to another window where all the breaches will be shown.
- [ ] In the top left corner, you should be able to filter the data display by Sensor name, Location, and Breach type. Sensor name and Location are search boxes, whereas Breach type is a dropdown -> all filter fields should work as expected. 
- [ ] Date & Time picker should work as expected, you should be able to select Months, Years and Days as well as time in the second tab.

### Breaches
- [ ] When clicking on the 'Breaches' tab, you should see a list of all breaches, acknowledged and unacknowledged. 
- [ ] Click on the arrow next to Breach start -> the breaches should be sorted from most recent to the oldest and vice versa. 
- [ ] Click on the arrow next to Breach end -> the breaches should be sorted from most recent to the oldest and vice versa. Note: if the breach is ongoing, the breach end will be blank :)
- [ ] Next to the status, you will see either a red circle with an exclamation mark (that means the breach is unacknowledged), or a speech bubble icon (which means the breach has been acknowledged). 
   - [ ] Clicking on a red circle when the breach is ongoing should show the following message: `this breach is ongoing and cannot be acknowledged until it has ended.` 
   - [ ] Clicking on a red circle when the breach has ended should allow you to input a comment and click 'Ok' to acknowledge the breach. 
   - [ ] Clicking on a speech bubble icon should show a small tooltip, displaying you have acknowledged the breach and the comment you left. 
- [ ] Show/hide columns should work as expected - removing/adding the columns depending on what you tick. 
- [ ] In the top left corner, you should be able to filter the data display by Sensor name, Location, Date/Rime Range and Breach type. Sensor name and Location are search boxes, whereas Breach type is a dropdown -> all filter fields should work as expected. Date & Time picker should work as expected, you should be able to select Months, Years and Days as well as time in the second tab.
- [ ] Next to the filters, you can see a toggle option between 'Acknowledged' and 'Unacknowledged' breaches - toggling it will show you different entries.
- [ ] Rows per page in the bottom right corner should be clickable - e.g. click between different options of how to display records per page. You should be able to change between pages as well.

### Log

- [ ] The log tab should records and view all the temperature logs
  - [ ] The list should display a fixed number of logs per page. On the bottom left corner, you can see how many logs are currently displayed on your screen. 
  - [ ] If there's more logs than the current limit, you can navigate to the other pages by tapping on the page number or using the right of left arrows (bottom right corner).
  - [ ] You can also select a different number of rows to show per page using the option at the bottom right of the page.
 
- [ ] Importing Fridge-tags
  - [ ] You should be able to import the data from Berlinger Fridge-tags into Open mSupply
  - [ ] Insert the USB of the Fridge-tag into computer and click `Import Fridge-tag` button 
  - [ ] Click on the file and wait for the import to complete
  - [ ] The temperature logs should be shown in the Open mSupply
  - [ ] It should show the correct alert for the file which is being imported if the file is empty or contains not valid entry.
https://docs.msupply.foundation/docs/coldchain/images/import_fridge_tag.gif

# Sensors
## Viewing Sensors
- [ ] Choose Cold chain > Sensors in the navigation panel.
  - [ ] You should be able to see a group of sensors which are imported to that particular store
<img width="1245" alt="Screenshot 2024-03-06 at 6 04 31 pm" src="https://github.com/msupply-foundation/open-msupply/assets/115983430/6fec3a3d-c7b0-46af-87c3-28f4f8eb20b7">

  - [ ] You should be able to edit the name(editing name is allowed only for the berlinger sensor) and location of the sensors
  - [ ] You should be able to remove the location as well
  <img width="595" alt="Screenshot 2024-03-06 at 6 08 44 pm" src="https://github.com/msupply-foundation/open-msupply/assets/115983430/96e52950-a8e7-42df-b2ad-850787607438">

  - [ ] The other details of the sensor, such as battery level and last recorded temperature are also shown on this screen.
  - [ ] The list of sensors is divided into 9 columns
     - [ ] Name: Name of the Sensor
     - [ ] CCE: Name of the cold chain equipment item which the sensor is associated with
     - [ ] Location: Current location of the sensor
     - [ ] Serial Number: A unique identifier for the sensor
     - [ ] Battery Level: Most recent battery reading, in percentage
     - [ ] Last reading: The most recent temperature reported by the sensor
     - [ ] Date time: Date and time of the most recent activity for this sensor
     - [ ] Sensor type: The manufacturer of the sensor, currently support options are Blue Maestro, Laird & Berlinger
     - [ ] Breach type: If the sensor has had a breach, this shows the type of the most recent breach
   - [ ] The list can display a fixed number of sensors per page. On the bottom left corner, you can see how many sensors are currently displayed on your screen.
   
![Screenshot 2024-03-07 at 10 28 22 am](https://github.com/msupply-foundation/open-msupply/assets/115983430/952e2483-49a7-4c7f-b1a0-12573eca2609)
   - [ ] If you have more sensors than the current limit, you can navigate to the other pages by tapping on the page number or using the right of left arrows (bottom right corner).
![Screenshot 2024-03-07 at 10 28 56 am](https://github.com/msupply-foundation/open-msupply/assets/115983430/270b241b-7d0a-4673-bb44-acc2bbf3ce51)
   - [ ] You can also select a different number of rows to show per page using the option at the bottom right of the page.
   <img width="308" alt="Screenshot 2024-03-07 at 10 29 39 am" src="https://github.com/msupply-foundation/open-msupply/assets/115983430/6064a672-b404-4550-9bf7-c3febfe4bdc4">

#Equipment

# Notifications
## Breaches
- [ ] If the following conditions have all been met, then a notification bar should appear on all pages
  - [ ] The vaccine module has been enabled for the current store
  - [ ] The currently logged in user has permission to view temperature logs
  - [ ] One or more sensors have recorded a temperature breach
  - [ ] Once the breach is acknowledged it won't be shown in the notification bar
<img width="647" alt="Screenshot 2024-02-19 at 9 28 16 pm" src="https://github.com/msupply-foundation/open-msupply/assets/115983430/0d9fb0a5-bc6e-4d6b-85fc-b64655ad6f0a">
  
# Upload of fridge tag data
- [ ] Importing Fridge-tags
  - [ ] You should be able to import the data from Berlinger Fridge-tags into Open mSupply
  - [ ] Insert the USB of the Fridge-tag into computer and click `Import Fridge-tag` button 
  - [ ] Click on the file and wait for the import to complete
  - [ ] The temperature logs should be shown in the Open mSupply
  - [ ] It should show the correct alert for the file which is being imported if the file is empty or contains not valid entry.

