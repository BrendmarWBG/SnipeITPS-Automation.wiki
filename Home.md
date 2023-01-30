I have created two Powershell scripts to gather and upload data into SnipeIt using commands made available with SnipeitPS.

These scripts require a basic understanding of the SnipeITPS command set.

https://github.com/snazy2000/SnipeitPS

### Get System Info

Get System Info is run to gather information about the system it is being run on. For example, this could be run at login, with Group Policy or with deployment software like PDQ Deploy.

System info is written to a chosen file share as a CSV named after the workstation.

Information collected is as follows:

    Hostname
    Serial
    Model
    Manufacturer
    CPU Info
    OS Info
    Last User Logged In
    System Memory
    Total Disk Space

### Write Info

Write Info will merge all workstation CSVs into one file in a /merged/ Sub-Directory and loop through the file registering new Models, Manufacturers, and Assets until the file ends.

### Notes

This Script will require minor changes to work with your environment.

Any data entered into custom fields (EX CPU Info) requires the field to already exist and for it to be assigned to a field set.
The script will associate all created models with said field-set.

### Custom Fields
Custom field data is passed into SnipeIT using an array, the fields must be referred to their internal database name. To get this information, Connect to your Snipe-IT instance with SnipeITPS and run the command below:

``Get-SnipeItCustomField

This command will return all information for all custom fields, DB_Column_Name is the name to refer to in the script

### Identifying Field-set

On your Snipe-IT dashboard, expand the left-side hamburger menu and open the settings menu, then Custom Fields. Create a field set that includes the custom fields you want to be included with your assets. For ease of use, all of mine are Text Elements

You will likely need to change the field set ID in the script to match yours, to get your fieldset id run the command:

``Get-SnipeITFieldset

This will return all info on all available field sets, make note of the ID of the field set you are using.




