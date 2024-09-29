# The University Supercomputer

# Connecting to another computer
To connect to a computer you need to know its address and also have an account that you can log into. We have a server hosted by TAU that we can access for calculations that are especially large or long.

## Connecting to the TAU cluster
To connect to computers on the Tel Aviv University network we first need to connect to the TAU Virtual Private Network or 'VPN'. The VPN for TAU is introduced here: https://computing.tau.ac.il/helpdesk/remote-access/communication/vpn

Once you have installed and connected to the VPN successfully you can return to your Linux terminal.

The command "ssh" is used to connect to another computer, it is shorthand for "secure shell". You can connect to the cluster using the following 

### "ssh (tau-username)@powerslurm-login.tau.ac.il"

you will be prompted to input your password. It will be the same as your TAU email and other university services.

## Establishing passwordless connection  

Whenever we connect to a TAU computer we must connect to the VPN first. But, after that it is possible to link our accounts so that we don't need to input a password every time we want to connect.

To set up this link do as follows. On your own computer type "ssh-keygen -t rsa". It will ask you for a filename for the key, but you can just press enter to keep the default. You will then be prompted to add a passphrase. In most cases this is not necessary so just hit enter again.

Next you should push your key to the server with the command "ssh-copy-id user@somedomain"

##

Congratulations, you have learned how to connect to the TAU server! Now you can see how to send and receive files in [Tutorial 5](https://github.com/bmd-lab/tutorials/wiki/Tutorial-5)

This tutorial covers a few things related to sending and receiving files with Linux. The main process of transferring files is covered in the SCP section, but it is also common to modify the files first. To save disk space and increase loading speeds files are often bundled together and compressed.  The second part of the tutorial details how to perform this compression yourself and how to uncompress a file that you may receive.

# SCP

 SCP is short for (Secure copy) and practically every Unix and Linux system includes the scp command. It allows secure transferring of files between a local host and a remote host or between two remote hosts. In order for these examples to work you will need a valid username and password on another computer.

## upload from your computer

``$ scp file.txt username@to_host:/remote/directory/``

## download to your computer

``$ scp username@from_host:file.txt /local/directory/``

# File compression

Working with data means people often need to upload or download large files. In order to make this easier and faster, file compression is used. This section covers what I think to be the most common kinds of compression.

## Gzip

Gzip is one of the most popular forms of compression that allow you to reduce the size of a file without losing any of the original information

The general syntax for the gzip command is as follows:

``$ gzip filename``

Gzip compresses only single files and creates a compressed file for each given file. By convention, the name of a file compressed with Gzip should end with either .gz or .z. If you want to keep the original file, use the -k option:

``$ gzip -k filename``

## Tar

In Linux “tar” stands for tape archive, which is what was used in the old days for backup. Tar is the most widely used command to bundle a collection of files and directories into a smaller single file. 

The below example will create a tar archive file EXAMPLE.tar for a directory EXAMPLE in the current working directory.

``$ tar -cvf EXAMPLE.tar EXAMPLE/``

notice how you can specify the name of the tar file - it doesn't have to have the same name as the original directory.

The cvf options set for the tar command correspond to 

    c – creates a new .tar archive file.
    v – is for verbose. This means the command should print progress information to the screen.
    f – allows you to specify the filename of the archive.


## Tar and zip

Tar can create a .tar archive and then also compress it with gzip in a single command. The resulting .tar.gz file is called a "tar ball". Tarballs are often use for distribution of software/media or backup purposes

To do this just requires adding the 'z' option to the earlier tar command. Unlike gzip which only works on files, creating a tar ball can be done with a file, a directory or multiple directories: 

``$ tar -zcvf file.tar.gz /path/to/file``

``$ tar -zcvf file.tar.gz /path/to/dir/``

``$ tar -zcvf file.tar.gz dir1 dir2 dir3``

# File decompression

So far we've covered how to compress files, but what if you want to uncompress them?

## Gunzip

to decompress or extract a gz file, use the following command:

``$ gunzip  filename``

Vim (the file editing software mentioned in [Tutorial 3](https://github.com/bmd-lab/tutorials/wiki/Tutorial-3)) is capable of working with .gz files, without you needing to unzip them first.

## Untar

to decompress a tar or tarball file we use the same command as used for the compression but with an additional option flag:

``$ tar -xcvf file.tar.gz filename``

this time the -x option is used, which tells the tar command to extract.

##

Congratulations, you have learned how to send/receive and compress/decompress files. Now you can move on to [Tutorial 6](https://github.com/bmd-lab/tutorials/wiki/Tutorial-6)


## Running long scripts on the POWER cluster

Usually it is the case that you need to maintain the connection to the cluster to keep a script running. As you begin to run more advanced codes, you may find that the time they take an inconvenient amount of time to complete. This can become especially frustrating if a random drop in the VPN or wifi causes the code to halt and then has to be started again. 

Luckily it is possible to set codes running on the cluster in the background, so that you may disconnect and leave them running. There are several ways to accomplish this but for the POWER server it is recommended to use the "tmux" command.

To start a new screen session type "tmux" and press enter. This will start a new screen session with a blank shell. To close your session type Ctrl+b then x, you will be prompted to kill the window (y/n) so type y to close. To name a new session type 

``
tmux new -s myname
``

To create a new window in the current session, press Ctrl+B and then c. To hop between windows press Ctrl_B and then one of the following keys: n for the next window, p for the previous window, [0-9] to window numbered 0 to 9. 

If you press Ctrl+B and then d, you will detach from the session and it any commands will continue to run in the background.

To return to your detached session you can type the following:

`` 
tmux a -t myname
``

You can have multiple screens running in a session. To list them type:

 ``$ tmux ls``


You can see more methods of using tmux at the [link](https://tmuxcheatsheet.com/) 

## Running VASP on POWER

the following is a job script for running VASP on the POWER cluster:

```
#!/bin/bash
#
# filename: slurm_script
#SBATCH -p power-leeburton
#SBATCH --account=power-leeburton-users

# Set name of submitted job
#SBATCH -J vasprun 
##SBATCH --time=72:00:00

#SBATCH --nodes=1
#SBATCH --ntasks=48
#SBATCH --mem=240GB

#job
module load intel/rocky8-oneAPI-2023
module load vasp/rocky8-intel-6.4.1

mpirun -n $SLURM_NTASKS vasp_std > output
```

save this text as a file called `<something>.script` and submit it with `sbatch <something>.script`

##

Congratulations, you have learned how to use work with the POWER cluster. Now you can move on to [Tutorial 10](https://github.com/bmd-lab/tutorials/wiki/Tutorial-10)!