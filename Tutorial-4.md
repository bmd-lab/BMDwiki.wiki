# Connecting to other computers
To connect to a computer you need to know its address and also have an account that you can log into. We have a server hosted by TAU that we can access for calculations that are especially large or long.

## Connecting to the TAU cluster
To connect to computers on the Tel Aviv University network we first need to connect to the TAU Virtual Private Network or 'VPN'. The VPN for TAU is introduced here: https://computing.tau.ac.il/helpdesk/remote-access/communication/vpn

Once you have installed and connected to the VPN successfully you can return to your Linux terminal.

The command "ssh" is used to connect to another computer, it is shorthand for "secure shell". You can connect to the cluster using the following 

```bash
ssh (tau-username)@powerslurm-login.tau.ac.il
```

you will be prompted to input your password. It will be the same as your TAU email and other university services.

## Establishing passwordless connection  

Whenever we connect to a TAU computer we must connect to the VPN first. But, after that it is possible to link our accounts so that we don't need to input a password every time we want to connect.

To set up this link do as follows. On your own computer type 

```bash
ssh-keygen -t rsa
```

 It will ask you for a filename for the key, but you can just press enter to keep the default. You will then be prompted to add a passphrase. In most cases this is not necessary so just hit enter again.

Next you should push your key to the server with the command "ssh-copy-id user@somedomain"

##

Congratulations, you have learned how to connect to the TAU server! Now you can see how to send and receive files in [Tutorial 5](https://github.com/bmd-lab/tutorials/wiki/Tutorial-5)

