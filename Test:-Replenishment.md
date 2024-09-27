# Inbound Shipments

### Viewing Inbound Shipments
- [ ] Go to the Replenishment menu in the navigation panel
- [ ] Click on Inbound Shipment
- [ ] First thing you see is a list of existing Inbound Shipments.
- [ ] The Inbound Shipments list is divided into these 7 columns
![Screenshot 2023-11-16 at 3 09 11 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/fdc50d6d-76f0-4dd5-a757-72056fa41b4b)
- [ ] The list can display a fixed number of shipments per page. On the bottom left corner, you can see how many shipments are currently displayed on your screen.
![Screenshot 2023-11-16 at 3 21 46 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/36b3e9db-1cb4-438f-887e-4d07d76b93a2)
- [ ] If you have more shipments than the current limit, you can navigate to the other pages by clicking on the page number or using the right of left arrows (bottom right corner).
![Screenshot 2023-11-16 at 3 27 29 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/7ce200a8-caee-4c9c-af4c-abbfcdaf7c34)
- [ ] You can also select a different number of rows to show per page using the option at the bottom right of the page.
![Screenshot 2023-11-16 at 3 28 21 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/3e0b9d9b-7947-42ae-b94d-62cb3892a321)

### Search by Supplier Name

- [ ] You can filter the list of shipments by supplier name. This can be useful if you're looking for one particular shipment!
- [ ] You should be able to type the name of a supplier in the Search by name field (on the left, just above the list headers). 
- [ ] All the shipments for this supplier should appear in the list.

### Exporting Inbound Shipments

- [ ] The list of Inbound Shipments can be exported to a .csv file. Simply click the export button (on the right, at the top of the page)
- [ ] The export function will download all Inbound Shipments, not just the current page, if you have more than 20 of them.

### Delete an Inbound Shipment

- [ ] Select the shipment that you want to delete by checking the box on the left end of the list. 
- [ ] You can select more than one shipments to be deleted. 
- [ ] You can even select them all using the master checkbox in the list headers.
- [ ] Open the Select dropdown (top right corner, above the list) and select `Delete selected lines`
- [ ] A notification confirms how many shipments were deleted (bottom left corner)
- [ ] You can only delete Inbound Shipments with a status `NEW`

### Creating a new manual Inbound Shipment

- [ ] Go to Replenishment -> Inbound Shipment
- [ ] Press the New Shipment button, in the top right corner
- [ ] A new window Suppliers opens, inviting you to select a supplier
- [ ] Select a supplier
- [ ] You can select your supplier from the list or you can type as much of a supplier name.
- [ ] Once you have selected the supplier, your Inbound shipment is created.
- [ ] You can edit the supplier if you've selected the wrong one by clicking on the dropdown in the `Supplier Name` field
- [ ] After creating Inbound shipment you can capture a supplier reference in the `Supplier Ref` field, if they have one.

### View or edit the Inbound Shipment Information Panel

- [ ] You can open information panel by tapping on `More` button, located in the top right corner of the Inbound Shipment view.
- [ ] You can close it by tapping on `X`
- [ ] The information panel allows you to see or edit information about the inbound Shipment.
- [ ] It is divided into multiple sections such as : Additional info, Related Documents, Invoice Details, Transport Details.
- [ ] In **Additional Info** section you can:
- [ ] See who created the Inbound Shipment (name of the user)
- [ ] View and edit the Inbound Shipment color. To edit the color, tap on the coloured circle and select a color from the pop-up
- [ ] Write or edit a comment
- [ ] In the Related Documents section, you can see other related transaction document for the Inbound Shipment.
- [ ] If your Inbound Shipment was created to fulfil a Internal Order, the reference number of your order would appear in this section.
- [ ] There may be included other documents in the future
- [ ] Invoice Details
- [ ] In this section, you will see by default the total cost price of the items listed in the Inbound Shipment.
- [ ] You can also add a Service charges if you wish to add other charges such as Freight Costs.
- [ ] Tap on the Edit Service Charges button. A new window opens.
- [ ] Tap on the `Add charge` button on the new window. A new line appears in the list of charges. You tap on `Cancel` if you do not wish to add anything.
- [ ] You can also edit the tax rate for the cost price in this section.
- [ ] Transport Details
- [ ] In this section, you can see or edit a transport reference number (eg. booking or a tracking reference number)
- [ ] Inbound Shipment Status Sequence
- [ ] The status sequence is located at the bottom left corner of the Inbound Shipment screen.
- [ ] New: This is the first status when you create a new manual Inbound Shipment.
- [ ] Picked: Supplier has confirmed that shipment is picked and ready to ship (applies only to automatically created shipment)
- [ ] Shipped: Shipment has been shipped and goods are now in transit (applies only to automatically created shipments)
- [ ] Delivered: When you confirm that the shipment has been delivered
- [ ] Verified: When you have verified the inbound shipment.
- [ ] Two of the status values will be only applied to automatically created shipments. These are created by system when another store in the system creates an outbound shipment to deliver stock to your store.
- [ ] If this happens then you will see alert on the top of the page.
- [ ] The `Hold checkbox` is located on the bottom of the corner, on the left of the status sequence
- [ ] Check the `Hold` checkbox prevents the Inbound Shipment from being updated to the next status.
- [ ] The `Close` Button can be used to quit the Inbound Shipment view and return to the Inbound Shipment list.
- [ ] The `confirm` Button is the button to update the status of a shipment.
- [ ] You don't need to update a shipment to next status in the sequence . You can skip some of them directly and `Confirm Verified` for example.

# Internal Orders

### Viewing Internal Orders

- [ ] Navigate to the Replenishment menu -> Internal Orders
- [ ] You will see a list of all existing Internal Orders
- [ ] You can use the `Search by comment`  field to filter the list by the comments of the Internal Orders
- [ ] You can sort the list using the column headers.
- [ ] Tap the column header of the column that you want to sort. The column is sorted in ascending order.
- [ ] Tap the column header again and column will be sorted in the opposite order.

### Creating a new Internal Order

- [ ] Click on the `New Order` button (top right corner).
- [ ] A new window opens, inviting you to select a supplier
- [ ] Select a Supplier by pressing on their name. 
![Screenshot 2023-11-16 at 11 28 26 am](https://github.com/msupply-foundation/open-msupply/assets/115983430/1dddf5b5-f4e9-480c-a0c7-5665cb0216c2)
- [ ] Select a Supplier by pressing on their name and you will see a window like this:
![Screenshot 2023-11-16 at 11 39 09 am](https://github.com/msupply-foundation/open-msupply/assets/115983430/eb43be72-550e-4b27-8c4f-e7301185f517)

### Defining Maximum Month of Stock (Maximum MOS)

- [ ] Defining the Maximum MOS (Month of Stock) is critical to the calculation of the Suggested Quantity and you can change it
- [ ] This can be done before or after adding items to your order

### Adding a single item

- [ ] Tap on `Add Item` to add a single item to your order. A new window opens
<img width="1014" alt="Screenshot 2023-11-16 at 12 21 23 pm" src="https://github.com/msupply-foundation/open-msupply/assets/115983430/5b0acf2a-3e6f-4826-aa65-f6a038e9bb68">

- [ ] First select the item you want to add to your order. You can also type some or all of the item name (or code) to look for the specific item.
- [ ] Once item is selected you should see the following info:
- Item Code and Item Name
- Unit: the default unit used for this item (eg. Tablet, Vial)
- AMC: Average Monthly Consumption. How much stock your store uses each month on average (based on a configurable number of months, default is set to 3 months)
- Suggested Quantity: how much stock mSupply suggests that your order to reach your stock target quantity
Order quantity: the quantity of units that you request from your supplier
- [ ] You should also see the following charts:
- [ ] Stock distribution : In this chart you will see the following info
- The Target Quantity for the item. This is calculated as: Maximum MOS x AMC.
- Your current Stock on Hand (in grey)
- The suggested quantity calculated by mSupply
![Screenshot 2023-11-16 at 12 49 38 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/17b152bd-4ac8-4f65-9efb-3a8b8ec04cd3)
- [ ] Consumption History (monthly): this chart shows the monthly consumption up to 12 months in the past (in grey) and the current AMC (in orange)
![Screenshot 2023-11-16 at 12 50 31 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/63e21bd8-ab24-4c46-9e9a-24f17429be45)
- [ ] Stock Evolution: this chart shows you your stock level for the last 30 days and your projected inventory for the next 30 days. The projected stock will be updated based on your inputs in the Order quantity field
![Screenshot 2023-11-16 at 12 51 32 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/16d81c82-0bd6-4ce6-8a47-bab192e70b9b)

### Requesting a quantity in packs

- [ ] If the item which you have selected has a default pack size configured then you can see the documentation on [editing units ](https://docs.msupply.org.nz/items:adding_a_new_item#general_tab) for details then you see a few additional elements on the` Add item` window
- [ ] The new elements are:
- The default packsize 
- A switch to toggle between Units and Packs
- An input field for Requested packs
- [ ] When entering the requested quantity in the number of packs, you'll see the fields as above. The Requested packs input is enabled, and the Requested quantity is disabled, and automatically calculated for you.
- [ ] The reverse happens when you are entering by units
![Screenshot 2023-11-16 at 2 15 30 pm](https://github.com/msupply-foundation/open-msupply/assets/115983430/6f292312-0e61-4404-8818-3d765742a83f)

### Adding using a master list

- [ ] Tap on the Add from master list button
- [ ] Select a master list
- [ ] A dialog window opens asking you whether you want to add all of the items from this master list. Tap OK if you wish to proceed.
- [ ] All the items of the master list are now listed and if you had previously added a single item, it must add items that are not already there.
- [ ] You should be able to create orders from multiple master lists by repeating above actions with another master list

### Using Suggested quantities

- [ ] If you tap on the Use Suggested Quantities on the requisition header, mSupply should automatically copy the values in the Suggested Quantity column into the Requested Quantity column.
- [ ] You can always manually edit the order quantity for each by tapping on the order line.

### Printing an internal order

- [ ] Simply click the `Print` button which is on the top right of the page.
- [ ] PDF file is generated for you which will open in a new browser tab.
- [ ] This can be printed by clicking print or `Control + P` or `cmd + P` keys on keyboard.
- [ ] This will either show menu of possible reports for you to select from before creating a PDF. This will happen if there are more than one report defined for the `Requisition` report type.
- [ ] Create a PDF immediately, if there is only one report to select from.

### Sending an internal order

- [ ] To send the order to your supplier, tap on the Confirm Sent button (bottom right corner).
- [ ] A dialog window opens asking you whether you are sure to want to send the order. Tap on `OK` to proceed
- [ ] Status of your order should be now SENT and the order is no longer editable

### Approving Internal Orders

- [ ] Remote approval process
- [ ] it is possible to configure stores, so that requisitions require approval from specified users before they can be fulfilled. For a full description of this process refer to the mSupply[ Remote Authorisation](https://docs.msupply.org.nz/other_stuff:remote_authorisation) documentation.
- [ ] In the requesting store, enable the store pref `Include requisitions from this store in supplier's remote authorisation process`
- [ ] In the supplying store, enable the store preference `Use remote authorisation for response requisitions`
- [ ] When configured this way, the requesting store will see an additional column in the Internal Order list, showing the approval status.
- [ ] And when viewing a specific Internal Order, there are columns showing the approved quantity, approved number of packs and a comment entered by the approver, if there is one.
- [ ] Similarly, the supplying store will have an additional column in the requisition list view showing the approval status 
- [ ] And finally, a specific requisition will also have new columns, for the approved quantity and an approval comment, if one has been entered by the approver
- [ ] Local approval process
- [ ] In this option you can allow only certain users to change the status of an Internal order to `Sent`. To allow this ti user, they require permission `Can confirm Internal Order as Sent` to be enabled.
- [ ] To set the permission, edit the user within mSupply and change the tab to the `Open mSupply permission` tab shown below.
- [ ] Without this option checked, the user shouldn't be able to update the internal Order status to `sent` and the order is unable to be processed.
- [ ] On changing the status to `Sent` the user's details are added to the comment field; this can be seen when viewing the internal order in the details panel.
- [ ] Also shown to the remote approver in the remote authorisation web application if that is being used
- [ ] Inbound Shipments
- [ ]  This can be used to receive stock from suppliers(Supplier Invoice)
- [ ] All received goods should be recorded in mSupply either by manually creating an Inbound Shipment or working with an Inbound Shipment that has been created automatically as a result of a stock transfer from another store in your mSupply

# Supplier Returns
**New Supplier Return from a Shipment**
- [ ] Go to 'Inbound shipment' and choose a shipment
- [ ] Select a stock line from this shipment to be tested. Take notes of the batch.
- [ ] Click on the checkbox on the right side and after selection, click on the drop down menu and select 'Return selected lines'
- [ ] A new window will come up for you to add the 'quantity to return' 
- [ ] Click in the button 'Next step' and a new screen will come up for you to add a Reason (if you have this set up) and a Comment.
- [ ] Reason is a drop down field, while Comment is free text 
- [ ] Click in the button 'OK'
- [ ] A new Supplier Return window will come up
- [ ] The item and quantity should match what you selected in the Outbound shipment 
- [ ] You can add an item by clicking in the button 'Add Item'
- [ ] The button 'More' will show you the user who created the shipment and in the related comment the reference of the Inbound shipment this return came from
- [ ] You can change the colour of this return and add a new comment
- [ ] The 'Delete button' is available and if you click it will ask if you want to delete this return
- [ ] You can select the box 'Hold' to prevent the status of this return from being updated
- [ ] You can delete item lines by selecting the checkbox on the right side and choosing the option 'Delete selected lines' in the drop down menu
- [ ] Click 'Confirm Picked' and status should change to 'Picked'
- [ ] Click 'Confirm Shipped' and the items will be moved to your stock
- [ ] Go back to 'stock' 
- [ ] The stock Quantity should be decreased via Supplier Return and new stockline should be created on by stating that and Type should have 'Supplier Return' in the ledger tab
- [ ] Quantity should be correct as stated by the 

**Create new Supplier Return manually.**
- [ ] Go to 'Replenishment' > 'Supplier Returns'
- [ ] Click on button `New Return` and select Supplier
- [ ] New supplier Return will be created
- [ ] You can add item and it will show all the available batches of that item
- [ ] Select one of the batch and Enter the quantity to return and press `Next Step`
- [ ] Enter Reason (If available) and comment and press `OK`
- [ ] Update the status Confirm Picked and Shipped
- [ ] Go back to 'stock' 
- [ ] The increase via Inbound Return should have created a new stock line. If you check the ledger tab it should say 'inbound return'

# R&R Forms
SETUP: 
1. You'll need to enable the `Open mSupply: Uses program module` store pref in mSupply
2. You'll need at least one master list configured to be visible in your store, which is a program master list
3. You'll need at least one period schedule with some periods configured - and the period schedule to the master list under the `Program settings` tab
4. In Open mSupply UI, go to Replenishment > R&R Forms
5.  Ensure there has been some activity for the items in your master list during the period you are creating the R&R form for
  a. Have transactions on the days bordering the start/end of the period to confirm values are captured correctly!
6. Add the [R&R Form report](https://github.com/msupply-foundation/open-msupply-reports/tree/main/clients/East-Timor/r-and-r-form) into mSupply (or upsert into omSupply using the new script)

TEST:
- [ ] Go to `Replenishment` > `R&R Forms` to view the list of R&R forms.
- [ ] There is a list of R&R forms available (this will be empty the first time)
- [ ] It is possible to sort the R&R list view (Sort done, filter TODO)
- [ ] It is possible to export the list as a excel sheet file ( csv file TODO)
- [ ] You can create a form. Clicking the create modal opens a modal:
  - [ ] If you only have one program, it should be auto-selected. If you have more than one, nothing is preselected.
  - [ ] Once program is selected
    - [ ] If you only have one schedule for that program, it is auto-selected. If you have more than one, nothing is preselected.
    - [ ] You can select any period in that schedule (but only for periods that are in the past)
  - [ ] Supplier is not pre-selected
- [ ] Click create
- [ ] You are redirected to a detail view, which is an editable table
- [ ] The form is pre-populated with values from Open mSupply: this is for values of Initial Balance, Received, Consumed, Adjustments, days out of stock, expiry (the expiry date of the oldest expiring batch of that item)
- [ ] Adjusted consumption is correctly calculated based on number of days out of stock `Consumed x Days in period / Days in stock` (e.g. for period of 1 month (30 days) consumption was 20 units, but stock out was 10 days, so adjusted consumption would be 30 units)
- [ ] Losses/adjustments made for this item during the period. Can be positive or negative. Populated by data from Stocktakes or Inventory Adjustments
- [ ] Stock out duration: Number of days in the period where stock on hand for the item was 0
- [ ] Final balance: Stock on hand for the item at the end of the period. Calculation is Initial balance + Received - Consumed + Adjustments
- [ ] AMC correctly calculated as average of the adjusted monthly consumption for the last 3 periods
- [ ] Maximum = 2*AMC
- [ ] Expiry: Expiry date of the earliest expiring available batch of this item
- [ ] Requested: Quantity to be requested in the requisition [ Calculated as Maximum - Final balance], but you can edit this value.
- [ ] Low Stock: This sign is showing when stock is low. ![Screenshot 2024-08-16 at 11 57 47 am](https://github.com/user-attachments/assets/0369b832-94da-427f-a370-1355e27c1c5a)
- [ ] Comment: You can add any comments to the line as needed
- [ ] Confirmed: Use this column can be use to keep track of which lines are complete. Acts as the save button for changes to a line.
- [ ] Approved Quantity: The quantity approved to be order from the remote authorization
  - [ ] setup remote authorization
  - [ ] Approve the quantities and check it is syncing back to oms site.
![Screenshot 2024-08-21 at 12 26 46 pm](https://github.com/user-attachments/assets/cf6f128f-2a6b-4f2b-9fc2-09d7aa79cec6)
- [ ] You can edit the white cells
  - [ ] You can refresh the page to reset your changes
  - [ ] You can click the `confirm` check box to save you changes to a line
  - [ ] You can't finalise the form until all lines are confirmed
- [ ] Once all lines are confirmed, you can finalise the form
  - [ ] You can no longer edit the form
  - [ ] An Internal Order has been created for the lines that you requested quantities for
  - [ ] The Response Requisition was created in the supplying store
- [ ] It is possible to print the R&R form
- [ ] It is possible to export the R&R form as an excel file
- [ ] Creating further R&R forms... click the create button on the list view
  - [ ] The program/schedule/supplier from the previous form are selected automatically, along with the next period in the schedule
  - [ ] If you didn't finalise the previous form, here is a warning that you need to finalise the previous form
  - [ ] After finalising the previous form, you can create the next one
  - [ ] You can only select the next period in the sequence
  - [ ] You can't select a previous period
  - [ ] After finalising the form for the last period available, you get a message that no more periods are available
- [ ] Also please ensure that you can: 
  - [ ] Create R&R forms for the same period schedule/period across different programs
  - [ ] Create R&R forms for the same period schedule/period and program in another store

# Suppliers

## DESKTOP TESTING

### General

- [ ] Choose Replenishment -> Suppliers in the Navigation Panel.
- [ ] You will be presented with a list of Suppliers (if you don't see any, you are probably just starting!).

### Filtering

- [ ] Click on the arrow next to Code -> the codes should be sorted alphabetically, either from A-Z or from Z-A. 
- [ ] Click on the arrow next to Name -> the names should be sorted alphabetically, either from A-Z or from Z-A. 

### Supplier Details

- [ ] You should be able to click on any supplier and the new window, showing detailed view, will appear.
- [ ] None of the details should be editable (at this current stage), as the suppliers get synced from mSupply Desktop.
- [ ] The 'OK' button should be clickable.

### Other

- [ ] Rows per page in the bottom right corner should be clickable - e.g. click between different options of how to display records per page. You should be able to change between pages as well.

## TABLET TESTING

### General

- [ ] Choose Replenishment -> Suppliers in the Navigation Panel.
- [ ] You will be presented with a list of Suppliers (if you don't see any, you are probably just starting!).

### Filtering

- [ ] Click on the arrow next to Code -> the codes should be sorted alphabetically, either from A-Z or from Z-A. 
- [ ] Click on the arrow next to Name -> the names should be sorted alphabetically, either from A-Z or from Z-A. 

### Supplier Details

- [ ] You should be able to click on any supplier and the new window, showing detailed view, will appear.
- [ ] None of the details should be editable (at this current stage), as the suppliers get synced from mSupply Desktop.
- [ ] The 'OK' button should be clickable.

### Other

- [ ] Rows per page in the bottom right corner should be clickable - e.g. click between different options of how to display records per page. You should be able to change between pages as well.