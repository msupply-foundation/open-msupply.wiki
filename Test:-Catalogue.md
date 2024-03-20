# Items

## DESKTOP TESTING

### General

A few things to note:

1. Currently, omSupply does not have the functionality to add items, and they have to be added through mSupply and sync over. This is not included in testing. 
2. omSupply docs for Items: [here](https://docs.msupply.foundation/docs/catalogue/items/)

- [ ] Choose Catalogue -> Items in the Navigation Panel. 
- [ ] You will be presented with a list of Items (if you don't see any, you are probably just starting!).
### Filtering
- [ ] Click on the arrow next to Code -> the codes should be sorted from smallest number to largest, and vice versa. If you have any codes starting with letters, they will come after the largest number. 
- [ ] Click on arrow next to Name -> the items should be sorted alphabetically. 
- [ ] Clicking on ⓘ next to SOH, AMC or MOS should display a little text box, providing explanation what abbreviations stand for. 
- [ ] In the top left corner, you will see a search box. Typing in a few letters from a word should bring up results, for example if you type in 'acc', the results will include words such as 'accessory', 'vaccine' and 'accucheck'
- [ ] The same concept applies to item codes - if you search by typing in 53, the following code can appear: 03_0553 as well as 53_0876. 
- [ ] '_' is a wild card, which gets treated as a random number. if you type in 55_1, it can be treated as 5501, 5511, 5521, 5591 etc. 
### Item Details
- [ ] You should be able to click on any item and the new window, showing detailed view, will appear. 
- [ ] None of the details should be editable (at this current stage), as the products get synced from mSupply Desktop. 
- [ ] When navigating from 'List' view into a specific product view, make sure the numbers shown under SOH/AMC/MOS in 'List' view match the numbers you see in a specific view. For example, if MOS is 0.5 months in List view, it should be the same in detailed view. The formatting/rounding of numbers should be consistent too. 
- [ ] Master Lists tab should be clickable -> you should see the master list details. 
### Other
- [ ] Rows per page in the bottom right corner should be clickable - e.g. click between different options of how to display records per page. You should be able to change between pages as well. 

## TABLET TESTING

### General

A few things to note:

- [ ] Choose Catalogue -> Items in the Navigation Panel. 
- [ ] You will be presented with a list of Items (if you don't see any, you are probably just starting!).
### Filtering
- [ ] Click on the arrow next to Code -> the codes should be sorted from smallest number to largest, and vice versa. If you have any codes starting with letters, they will come after the largest number. 
- [ ] Click on arrow next to Name -> the items should be sorted alphabetically. 
- [ ] Clicking and holding ⓘ next to SOH, AMC or MOS should display a little text box, providing explanation what abbreviations stand for. 
- [ ] In the top left corner, you will see a search box. Typing in a few letters from a word should bring up results, for example if you type in 'acc', the results will include words such as 'accessory', 'vaccine' and 'accucheck'
- [ ] The same concept applies to item codes - if you search by typing in 53, the following code can appear: 03_0553 as well as 53_0876. 
- [ ] '_' is a wild card, which gets treated as a random number. if you type in 55_1, it can be treated as 5501, 5511, 5521, 5591 etc. 
### Item Details
- [ ] You should be able to click on any item and the new window, showing detailed view, will appear. 
- [ ] None of the details should be editable (at this current stage), as the products get synced from mSupply Desktop. 
- [ ] When navigating from 'List' view into a specific product view, make sure the numbers shown under SOH/AMC/MOS in 'List' view match the numbers you see in a specific view. For example, if MOS is 0.5 months in List view, it should be the same in detailed view. The formatting/rounding of numbers should be consistent too. 
- [ ] Master Lists tab should be clickable -> you should see the master list details. 
### Other
- [ ] Rows per page in the bottom right corner should be clickable - e.g. click between different options of how to display records per page. You should be able to change between pages as well. 

# Master Lists

## DESKTOP TESTING

### General
- [ ] Choose Catalogue -> Master Lists in the Navigation Panel.
- [ ] You will be presented with a list of Master Lists (if you don't see any, you are probably just starting!).
### Filtering
- [ ] Click on arrow next to Name -> the lists should be sorted alphabetically.
- [ ] Click on arrow next to Description -> the lists should be sorted alphabetically. 
- [ ] In the top left corner, you will see a search box. Typing in a few letters from a word should bring up results, for example if you type in 'SAM', the results will include words such as 'SAMES', 'SAMES - DNFM' etc. 
- [ ] You cannot search by words in Description. 
### Master List Details
- [ ] You should be able to click on any Master List and the new window, showing detailed view, will appear.
- [ ] At the top of the page, you will see a description, if this Master List has one. You will see the list of items included in that specific Master List. 
- [ ] None of the details should be editable (at this current stage), as the Master Lists get synced from mSupply Desktop.
- [ ] Click on the arrow next to Code -> the codes should be sorted from smallest number to largest, and vice versa. If you have any codes starting with letters, they will come after the largest number.
- [ ] Click on arrow next to Name -> the lists should be sorted alphabetically.
- [ ] Click on arrow next to Unit -> the lists should be sorted alphabetically. If the unit is left blank, it will come before the first letter 'A', so all blank units will appear at the top of the page, followed by normal alphabetic order. 
### Other
- [ ] Rows per page in the bottom right corner should be clickable - e.g. click between different options of how to display records per page. You should be able to change between pages as well.
- [ ] In the top right corner, you should click the 'Export' button. The expected behaviour is that the exported Excel sheet will show the Master Lists the store has visibility into. E.g. if you are seeing 2 Master Lists in omSupply, the report will also only show 2 Master Lists. Check the report to make sure other Master Lists are not visible. 

## TABLET TESTING

### General
- [ ] Choose Catalogue -> Master Lists in the Navigation Panel.
- [ ] You will be presented with a list of Master Lists (if you don't see any, you are probably just starting!).
### Filtering
- [ ] Tap on arrow next to Name -> the lists should be sorted alphabetically.
- [ ] Tap on arrow next to Description -> the lists should be sorted alphabetically. 
- [ ] In the top left corner, you will see a search box. Typing in a few letters from a word should bring up results, for example if you type in 'SAM', the results will include words such as 'SAMES', 'SAMES - DNFM' etc. 
- [ ] You cannot search by words in Description. 
### Master List Details
- [ ] You should be able to click on any Master List and the new window, showing detailed view, will appear.
- [ ] At the top of the page, you will see a description, if this Master List has one. You will see the list of items included in that specific Master List. 
- [ ] None of the details should be editable (at this current stage), as the Master Lists get synced from mSupply Desktop.
- [ ] Tap on the arrow next to Code -> the codes should be sorted from smallest number to largest, and vice versa. If you have any codes starting with letters, they will come after the largest number.
- [ ] Tap on arrow next to Name -> the lists should be sorted alphabetically.
- [ ] Tap on arrow next to Unit -> the lists should be sorted alphabetically. If the unit is left blank, it will come before the first letter 'A', so all blank units will appear at the top of the page, followed by normal alphabetic order. 
### Other
- [ ] Rows per page in the bottom right corner should be clickable - e.g. click between different options of how to display records per page. You should be able to change between pages as well.
- [ ] In the top right corner, you should click the 'Export' button. The expected behaviour is that the exported Excel sheet will show the Master Lists the store has visibility into. E.g. if you are seeing 2 Master Lists in omSupply, the report will also only show 2 Master Lists. Check the report to make sure other Master Lists are not visible. 