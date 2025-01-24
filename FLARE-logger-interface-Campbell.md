# Documentation for Campbell CR300 Datalogger setup

## Overview of functionality
- Programming of Campbell CR300 Series Dataloggers via RS-232 or wired ethernet connection.
- Communication with Fitlet3 via FTP over wired ethernet connection. 
- All of this allows a user to download a program onto the datalogger and test if it will put data to the correct directory on the Fitlet3. 
- NOTE: use either the ethernet connection OR the RS-232 connection after the IP address of the datalogger has been set up.
- Tested using Fitlet3 and Windows 10 Home.

## Software Setup (Windows Machines Only)
### Downloading PC400 Datalogger Support Software 
1. [Create account/sign in with Campbell Scientific](https://www.campbellsci.com/login)  
2. [Download PC400 software](https://www.campbellsci.com/pc400)
3. Must get a CD key from an email from Campbell Scientific before the next step.
4. Run the PC400_4.8.exe file.
5. Agree to terms and conditions, input key and company name, click next and finish for rest of options. 
6. Open the PC400 application.

### Setting up the IP address of the datalogger, via RS-232
1. Connect the datalogger to the computer with an RS-232 cable.
2. In the top toolbar, select Tools -> Device Configuration Utility.
3. In the pop-up window, in the Device Type scrolling menu, select Datalogger -> CR300 Series
4. Under Connection Type, select Direct
5. Under Communication Port, select the COM port that the datalogger is connected to. 
6. Click Connect, then Ok.
7. Navigate to Deployment -> Ethernet, then input the following settings:
- IP Address: 10.10.1.1
- Subnet Mask: 255.255.255.0
- IP Gateway: 10.10.1.2
8. Click Apply, then Yes.

### Connecting to the datalogger via ethernet
1. Open the Settings application on your windows machine.
2. Navigate to Network & Internet -> Ethernet -> click the Identifying... option with No Internet.
3. Under IP settings/IP assignment, click Edit.
4. Select Manual, toggle IPv4 to On, and input the following settings:
- IP address: 10.10.1.3
- Subnet prefix length: 24
- Gateway: 10.10.1.1
5. Click Save.
6. In the PC400 application:
7. In the top toolbar, select Network -> Add Datalogger, which brings up the EZSetup Wizard.
8. Introduction:
- Next
9. Communication Setup:
- Select the CR300Series Option from the scrolling menu, Next
- IP Port, Next
- Click the magnifying glass icon next to the search bar -> in the pop-up window, click Add Selected, Next
10. Datalogger Settings and Setup Summary:
- Next (keep defaults)
11. Communication Test
- Select Yes
- Next
- Make sure connection has been established
- Finish (keep connection open)

### Connecting to the datalogger via RS-232:
1. In the PC400 application:
2. In the top toolbar, select Network -> Add Datalogger, which brings up the EZSetup Wizard.
3. Introduction:
- Next
4. Communication Setup:
- Select the CR300Series Option from the scrolling menu, Next
- Select Direct Connect, Next
- Under COM Port, select the COM Port that the datalogger is connected to, and install USB driver (if necessary)
- Under COM Port Communication Delay, select 3 seconds, then click Next
5. Datalogger Settings and Setup Summary:
- Next (keep defaults)
6. Communication Test
- Select Yes
- Next
- Make sure connection has been established
- Finish (keep connection open)

### Downloading the test program to the datalogger
1. In the PC400 application (make sure you are connected to the datalogger at this point):
2. Click the Blue Pencil in the top tool bar, then select CR300/CR310 Series Program from the All menu.
3. Delete all text in the text editor, then copy and paste the following into the editor:
```
'Declare Private Variables
Public LoggerTemp, BattV
Public FTPResult

'Define Data Tables.
DataTable (FTPTest,1,-1) 'Set table size to -1 to autoallocate.
  DataInterval (0,15,Sec,10)
  Minimum (1,BattV,FP2,False,False)
  Sample (1,LoggerTemp,FP2)
EndTable

'Main Program
BeginProg
  Scan (1,Sec,0,0)
    PanelTemp (LoggerTemp,400)'used to be 250
    Battery (BattV)
    CallTable FTPTest
NextScan
    
SlowSequence
Do
  Delay(1,10,Sec)
  'Create file named FTP_Tutorial_1.csv and append data to the file every
  '5 minutes; for 1 minute intervals change from 9, 0, 5 to 9, 0, 1
  FTPResult=FTPClient ("10.10.1.2", "ftpuser", "[password]", "FTPTest", "/data/datalogger-data/FTP_Tutorial_1.csv", 9, 0, 5, Min, -1008)
  Loop
EndProg
```
4. Under the top tool bar, select the 4th icon (save icon with green arrow), which is the Compile, Save, and Send icon. Click Send in the pop-up window.  
5. After compilation and transmission is complete, disconnect the datalogger from the computer, and connect it to the Fitlet using an ethernet cable.
6. ssh into the Fitlet, and run the command 
```
sudo tail -n 50 /var/log/vsftpd.log
```
-> Should see FTP logs stating that ftpuser logged into the FTP server and uploaded a file.   
7. Check the uploaded file by running the command  
```
sudo cat /data/datalogger-data/FTP_Tutorial_1.csv
```
-> Should see a bunch of data entries with dates, times, etc.  






## Documentation for FLARE-logger-interface-Campbell container (OLD)

### Overview of container functionality
This container is responsible for retrieving data from a Campbell Scientific data logger. The container is designed to work with data loggers using the FTP protocol with the following interfaces: Ethernet (wired or Wi-Fi) and USB (Ethernet over USB). Support for RS-232 serial port is not provided. [Information on FTP streaming](https://s.campbellsci.com/documents/us/technical-papers/ftp-streaming.pdf). [Information on Ethernet over USB](https://help.campbellsci.com/CR300/Content/shared/Connect/Config_Ethernet_USB.htm?tocpath=_____7)

### Data logger setup
* Configuring the Campbell data logger for Ethernet connectivity
* Installing software on Campbell data logger
* Configuring data tables 

### Key software dependences

### Trigger
This container is triggered by a timer

### Inputs and outputs
The inputs to this container, provided through the configuration file, are:
* Name to be used for the CSV output file
* Git server endpoint, repository, branch, and credentials to push updates

The container generates a CSV output with a time series of sensor data readings as an output. New readings are appended to this time series, and updates are pushed to a git repository.

### Error logs

### Configuration file
```yaml
flare-logger-interface-campbell:
  datalogger:
    model                 : CR300            # device's model
    interface             : WiredEthernet    # WiredEthernet, WiFi, or USB
    name                  : metsensor        # unique name for the logger; its output will be stored in a branch with the same name in the target git repo
  git:  
    local:                                   # local git repo is mounted from this volume from host
      mounted_volume      : /home/user/flare-logger-interface-campbell                                    
    remote:                                  # server, repo, branch, user where the data is committed to
      server              : github.com
      repository          : mylake/data.git
      user                : gituser
      private-ssh-key     : /home/user/.ssh/id_rsa
```
