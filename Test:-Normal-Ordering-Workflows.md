# Normal Ordering Workflows

The easiest way to understand the ordering process in omSupply is: 

There is a customer store (**store A**) and a supplying store (**store B**). 

* **Store A**: Places an `Internal Order` for items they need to restock. 
* **Store B**: Receives a `Customer Requisition`. They fulfil it and send it to Store A as an `Outbound Shipment`.
* **Store A**: Receives an `Inbound Shipment`.

## Store A: Creating an Internal Order
- [ ] Navigate to `Replenishment` -> `Internal Orders`.
- [ ] Click `New Order` to create one -> you will see a pop-up window allowing you to select the supplying store.
- [ ] You will then be taken to a more detailed window where you can add items.
- [ ] As this is a testing suite for workflow only, we will not be covering the in-depth testing of filters, adding items and buttons on the screen - this will be done as a part of [Replenishment](https://github.com/msupply-foundation/open-msupply/wiki/Test:-Replenishment) testing further on.
- [ ] For now, you will need to add a few items to continue testing. Once added, you can click `Confirm Sent` in the bottom right corner.
- [ ] There is confirmation alert -> when clicking OK, the order status is now changed to `Sent`.
- [ ] The order details are not editable anymore, but you can still change the status to `Finalised`.

## Store B: Receiving a Customer Requisition

> [!NOTE]
> To test the customer requisitions as a part of a workflow, you will need to test both auto-generated customer requisitions (meaning it came from an internal order from another store), and manual requisitions.

### Auto-generated Customer Requisition

- [ ] You will need to create an internal order from another store, addressed to your testing store. Once generated for a few items, sync both stores and navigate to Distribution -> Requisitions to view your new customer requisition.
- [ ] Click on it -> you will see the items added to it and some fields you can edit when issuing quantity. You will see `Stock on Hand` and `AMC` fields - they are the requesting store's numbers, make sure they match with the store that created the internal order. 
- [ ] Changing the Issued cells do not have any effect on ledger or item quantity - creating and shipping the actual outbound shipment from the customer requisition will. But this is tested in another testing suite :)
- [ ] Finalising the requisition will prevent you from creating an outbound shipment, so to continue testing create an outbound shipment and move onto the next testing suite. 

### Manual Customer Requisition

- [ ] The main difference is that you are now able to add items to the requisition. `Stock on Hand`, `AMC`, `Requested Quantity`, `Quantity to Supply` and `Comment` are now all editable. 
- [ ] Changing the `Stock on Hand` or `AMC` fields will not have effect on the requesting store's details as those are manually entered. 
- [ ] Similarly, changing the Issued cells do not have any effect on ledger or item quantity - creating and shipping the actual outbound shipment from the customer requisition will. But this is tested in another testing suite :)
- [ ] Finalising the requisition will prevent you from creating an outbound shipment, so to continue testing create an outbound shipment and move onto the next testing suite. 

## Supplying through Outbounds
- [ ] In the newly opened Outbound, only the items for for which valid(positive) quan was supplied in previous Requisition appear here
- [ ] The supplied quantity from previous requisition is the **same value** as `Pack Qty` in this Outbound
- [ ] By default, all the lines appeared are placeholder lines
- [ ] You can select the lines and click `Allocate placeholder lines` from Actions
- [ ] This will allocate the lines with existing stock
- [ ] For successful allocation, there will be proper toast message like `n no. of lines allocated`, where n is the no. of lines allocated
- [ ] In case the line could not be allocated (this could be because of stocks not available, or expired stocks, etc), there will be error toast message like  `n no. of lines not allocated`, where n is the no. of lines not-allocated
    - [ ] The unallocated lines still remain as placeholder lines
- [ ] Click on `Confirm Allocated`
    - [ ] Until the placeholder lines are not deleted from the Outbound, you can't proceed.
- [ ] After deleting placeholder lines, you can `Confirm Allocated`.
- [ ] The next status is `Picked`
- [ ] The final status is `Shipped`
- [ ] You can also directly proceed to `Shipped` by selecting the last, but note: you cannot move back
- [ ] After the status is `Picked`, the same quantity of the items is reduced from the stocklines
  - [ ] Under `Inventory>View Stock`, see that the quantity of the item (from the outbound) is reduced as per the outbound quantity

## Receiving through Inbounds
- [ ] Now after the order has been fulfilled, in customer-side we receive the inbound
- [ ] Navigate to `Replenishment>Inbound Shipment`
- [ ] Open the received inbound.
    - [ ] In case there are other Inbounds as well, one way to identify your Inbound is to check/open the IO you created
    - [ ] Under `More`, there link to shipment-number under the `Related documents`
- [ ] Since this is a result of stock-transfer (i.e., through outbound from another oms-store to current oms-store), you'll see some info message regarding it. It could be sth like `this shipment was created automatically....`
- [ ] There are item lines which were in the previous outbound shipment
- [ ] The `Unit Qty` is the same as the values entered in the previous outbound shipment
- [ ] The `Add item` buttons are disabled until the status is `Delivered`
- [ ] Confirm shipment as `Delivered`
- [ ] Now the item lines have been stocked-in
    - [ ] Check under `Inventory>View stock`
    - [ ] The item lines which were confirmed delivered appear 
- [ ] After `Delivered`, the `Add item` buttons are now enabled
- [ ] You can add new items to the inbound
- [ ] You can edit the existing item lines (quan, batch, expiry-date, prices)
- [ ] On editing the item lines, the changes reflect in inventory as well
    - [ ] Check under `Inventory>View stock`
- [ ] Confirm the status to `Verified`
- [ ] Now the inbound is not editable anymore
- [ ] Also, the stocks are still the same in inventory