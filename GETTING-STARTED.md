## Installing
The application can be installed by downloading the application from github [https://github.com/Eggsanity/ESA](https://github.com/Eggsanity/ESA) then downloading as a zip file and extracting it to the file of your choice. Alternatively you can use the command: git clone https://github.com/Eggsanity/ESA.git

## Configuring
Make sure you have an email address dedicated to ESA. ESA automatically deletes emails once it's done reading them and therefore should not be used with an email in use by any human. Go to the directory ESA was extracted to. Run the setup.py script with python2.x. If you do not have python2 on your system it can be installed at [www.python.org/downloads/](https://www.python.org/downloads/). Once the script is running it will prompt you for information needed to configure the system. You will need to specify an IMAP server and SMTP server address UNLESS you are connecting ESA to a gmail account. If the script exits successfully and you entered your information correctly, ESA should be all ready to go.

## Launching
ESA can be launched by running the eslave.py file with python2.x. It will not run properly with other versions of python. ESA will only work while the application is running. If ESA is down, but the email server is still running and able to receive mail ESA will be able to process those emails the next time ESA starts. If ESA's inbox is empty ESA will become idle for a few seconds. While ESA is idle the application is in a low power state to reduce power consumption. If ESA is receiving large quantities of email, ESA will prevent itself from going idle until it is all caught up with processing the emails it received.

