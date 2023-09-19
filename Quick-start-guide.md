Once you have installed and started Aporta, what are the next steps to get a reader online and badge enrolled.

## OSDP configuration ##
1. Under the Configuration menu, select Hardware->Drivers.
2. Enable OSDP driver
3. Click on OSDP driver link to open the configuration screen
4. Add RS-485 port. **Currently, the Aporta service needs to be restarted if the RS-485 configuration changes**
5. Add devices to the RS-485 port

## Creating a door ##
In order to create a door, an output endpoint needs to be created. This can be done with an add-on board to a Raspberry Pi and enabling the appropriate driver. The other option is to use an OSDP device that has I/O capabilities, such as the [Cypress OSM-2400](https://cypressintegration.com/products/osdp/osm-2400/) or [Azure Access BLU-IO21](https://azure-access.com/blu-io21/). 
1. Under the Configuration menu, select Hardware->Doors.
2. Doors can be added if there is at least one access reader and output available.

## Enroll card ##
Once a door has been added, it can be used to enroll cards.
1. Swipe a badge on a reader that has been assigned to a door
2. Under the Configuration menu, select Access->People.
3. Add a person
4. Choose enroll action for that person
5. Select the event that corresponds to the earlier badge swipe
6. Future swipes of the badge will cause a 3 second activation of the output assigned to the door strike

