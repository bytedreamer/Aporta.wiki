Once you have installed and started Aporta, what are the next steps to get a reader online and badge enrolled.

## OSDP configuration ##
1. Under the Configuration menu, select Hardware->Drivers.
2. Enable OSDP driver
3. Click on OSDP driver link to open the configuration screen
4. Add RS-485 port. **Currently, the Aporta service needs to be restarted if the RS-485 configuration changes**
5. Add devices to the RS-485 port

## Creating a door ##
In order to create a door, an access reader and output endpoint needs to be created. Here are a few options to create these endpoints.
### Access Reader ###
- Setup a OSDP reader device and establish connection to obtain capabilities
- For testing, virtual access readers can be created
### Output ###
- Setup OSDP device that has I/O capabilities and establish connection to obtain capabilities. A couple of boards that are available are the [Cypress OSM-2400](https://cypressintegration.com/products/osdp/osm-2400/) and [Azure Access BLU-IO21](https://azure-access.com/blu-io21/)
- Use an add-on board to a Raspberry Pi and enabling the appropriate driver
- For testing, virtual outputs can be created

### Configuration Steps ### 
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

## How to Use the Virtual Device Driver

### Virtual Device Configuration
<ol>
  <li>Under the Configuration menu, select Hardware->Drivers.</li>
  <li>Enable the Virtual Device Driver.</li>
</ol>

### Assign the Virtual Device to a door
<ol>
  <li>Under the Configuration menu, select Hardware->Doors.</li>
  <li>Add a new door.</li>
  <li>Assign the door to the Virtual Device reader and output.
</ol>

### Simulate a badge swipe
<ol>
  <li>Under the Configuration menu, select Hardware->Drivers.</li>
  <li>Click on the row for the Virtual Device Driver.</li>
  <li>The configuration page for the Virtual Device Driver will open.</li>
  <li>A list of virtual readers assigned to the Virtual Device Driver will be displayed.
	<ul>
		<li>Each record in this list provides a text field to key in a hypothetical badge number, and a button that 
		when clicked will simulate swiping a badge that holds that number.
		</li>
		<li>
		A record of the badge swipe will be written to a log. You can see a history of badge swipes on the Monitoring page.
		</li>
		<li>
		Records of badge swipes using badge numbers not yet assigned to a person in the system will show "Credential Not Enrolled".
		</li>
		<li>
		To enroll a person in the system with a badge, follow the Quck Start Guide instructions. 
		</li>
	</ul>
  </li>
</ol>
