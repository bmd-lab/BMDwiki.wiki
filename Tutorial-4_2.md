# Connecting to other computers

To connect to computers on the Tel Aviv University network we first need to connect to the TAU Virtual Private Network or 'VPN'. The VPN for TAU is introduced here: https://computing.tau.ac.il/helpdesk/remote-access/communication/vpn

Once you have installed and connected to the VPN successfully you can return to your Linux terminal.

The command "ssh" is used to connect to another computer, it is shorthand for "secure shell". You can connect to the cluster using the following 

### "ssh <tau-username>@powerslurm-login.tau.ac.il"

you will be prompted to input your password. It will be the same as your TAU email and other university services.

NOTE ctrl+C kills any running command.

On your own computer type "ssh-keygen -t rsa". It will ask you for a filename for the key, but you can just press enter to keep the default. You will then be prompted to add a passphrase. In most cases this is not necessary so just hit enter again.

Next you should push your key to the server with the command "ssh-copy-id user@somedomain"


