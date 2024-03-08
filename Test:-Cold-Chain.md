# Monitoring: Chart
- [ ] This section should have 3 views:
   - [ ] In chart view there should be summary of data from all sensors which are connected.
![Screenshot 2024-02-19 at 12 18 31 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/9d97ec5c-5100-4c27-9a83-20802d0e8e1f)
   - [ ] You should be able to filter the data disply by sensor name, Location, Date/Time Range and Breach type.
    **_There's [existing issue](https://github.com/msupply-foundation/open-msupply/issues/2758) in the date filter_** 
   - [ ] The filter dropdown should work properly
   - [ ] An icon should be shown in the chart if there's breach and detail info like this should be shown while clicking the icon.
![Screenshot 2024-02-19 at 12 40 04 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/8fca2be6-f59c-4c9c-a6e3-ee66eede6b3d)
   - [ ] The Breaches tab shows the list of all recorded breaches
      _**[Issue](https://github.com/msupply-foundation/open-msupply/issues/3207) found on the breaches tab.Also the location is not shown in the breaches tab**_ 
_**There's another issue related to [BREACH](https://github.com/msupply-foundation/open-msupply/issues/3033)  needed to fix**_
![Screenshot 2024-03-06 at 3 29 33 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/faba9960-5b7d-4945-9bd9-d04026805561)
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
# Monitoring: Breaches
# Monitoring: Log
# Sensors
# Upload of fridge tag data
# Cold chain application integration
# Notifications