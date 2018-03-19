## How it works
By default Status Page works in _Automatic_ mode. Every minute the app receives status information from the platform.

A button on top right of the main page that allows you to change mode. 

In _Manual_ mode, the page shows an additional button to add new status.
Clicking to add new status opens a form to be filled and saved. 

While _Manual_ mode is active (until ‘Change mode' button is clicked again) there is not any automatic update displayed on the main status page. 
Once the automatic mode is restored, the regular service status feed is resumed.

All status are stored in a status.log file in order to be available in the future.

## Stack
A Vagrant development environment is built using Ansible for provision.

After installing the needed packages, a cron job sending POST requests that include the status data to the app is scheduled for every minute.

Then, the app main page (Flask) shows a simple dashboard that lists status, message and time.

Logs (both automatic and manual) are stored in a status.log file.

## Why
_**Pull vs Push**_

The decision between choosing a Pull or a Push strategy was the main challenge to tackle.

Push system was chosen based on security and scalability.

In terms of security, since the service/platfom does not listen to network connexions, it is (or should be) secure against external attacks.

Regarding scalability, if the number of services increases, the app just acts as a collector for updates and stores measurements.

Besides, the configuration just needs to be configured for unidirectional communication.

Nevertheless, flexibility is compromised, as the app cannot ask for any metric at any time.



## Further work
* Implement cases:
    What happens when the service does not send data? 
    What happens when the app does not work properly?
* Refactor using proper config files in Flask app to make it scalable and clean.
* Retrieve logs from status.log and make them available for users.