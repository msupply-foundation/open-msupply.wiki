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
   - [ ] The Breaches tab shows the list of all recorded breaches
   - [ ] You should be able to filter the data display by the sensor name, location, Date/Time Range, Type and Unacknowledged  
   - [ ] The `Remove all filters` option should remove all the filters
   - [ ] The list display a fixed number of breaches per page. On the left corner of the page limit number should be shown.
   - [ ] If there's more log then the limit then the page number should be shown and you can navigate to the other page by tapping on the respective pages.
   - [ ] You can also select a different number of rows per page using the option at the button right.
     ![Screenshot 2024-03-06 at 3 34 12 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/fe75b7c8-2ccd-4d99-ae6e-2cc4076598d9)
  ### Acknowledging breaches
   - [ ] From the list you should be able to choose to acknowledge a breach which then will stop the breach showing as a notification at the top of the page.
   - [ ] If a breach has been unacknowledged you must see a red alert icon on the left of the row, like this:
![Screenshot 2024-02-19 at 1 22 51 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/ebc4086e-c3fd-4e66-8bae-c30bfc7d865e)
   - [ ] Clicking the button will show a window, in this you can enter a comment to acknowledge the breach
   - [ ] If the breach is ongoing i.e. it has not ended yet, then you are unable to acknowledge it yet, and the window is disabled

![Screenshot 2024-03-06 at 5 42 35 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/16efd9aa-df14-46a8-b10e-6bf01c7c2c49)
   - [ ] Once a breach is acknowledged, the red alert icon is no longer shown for that breach row. Instead, a speech bubble icon should be shown and hovering over this (on the desktop / web version) or pressing it for a second (on tablets) will show the comment.
   ![Screenshot 2024-03-06 at 5 44 03 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/ff030ca0-b3ea-488f-b83a-67f9c28fac4c)
   - [ ] The acknowledgement details should be shown while hovering over the message icon
   - [ ] The detail should include Username who acknowledged, date and time and the comment of acknowledgement.
![Screenshot 2024-03-06 at 5 45 51 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/22391e47-ed5f-4b39-8f81-fc7339721c05)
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

