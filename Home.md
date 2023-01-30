I have created two Powershell scripts to gather and upload data into SnipeIt using commands made available with SnipeitPS.

https://github.com/snazy2000/SnipeitPS

### Get System Info

Get System Info is run to gather information about the system it is being run on. For example, this could be run at login, with Group Policy or with deployment software like PDQ Deploy.

System info is written to a chosen file share as a CSV named after the workstation.

Information Collected is as follows:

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

Any data entered into custom fields (EX CPU Info) requires the field to already exist and for it to be assigned to a field-set.

