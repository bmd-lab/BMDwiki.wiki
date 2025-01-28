This tutorial covers a few things related to sending and receiving files with Linux. The main process of transferring files is covered in the SCP section, but it is also common to modify the files first. To save disk space and increase loading speeds files are often bundled together and compressed.  The second part of the tutorial details how to perform this compression yourself and how to uncompress a file that you may receive.

# SCP

 SCP is short for (Secure copy) and practically every Unix and Linux system includes the scp command. It allows secure transferring of files between a local host and a remote host or between two remote hosts. In order for these examples to work you will need a valid username and password on another computer.

## upload from your computer

```bash
$ scp file.txt username@to_host:/remote/directory/
```

## download to your computer

```bash
$ scp username@from_host:file.txt /local/directory/
```

# File compression

Working with data means people often need to upload or download large files. In order to make this easier and faster, file compression is used. This section covers what I think to be the most common kinds of compression.

## Gzip

Gzip is one of the most popular forms of compression that allow you to reduce the size of a file without losing any of the original information

The general syntax for the gzip command is as follows:

```bash
$ gzip filename
```

Gzip compresses only single files and creates a compressed file for each given file. By convention, the name of a file compressed with Gzip should end with either .gz or .z. If you want to keep the original file, use the -k option:

```bash
$ gzip -k filename
```

## Tar

In Linux “tar” stands for tape archive, which is what was used in the old days for backup. Tar is the most widely used command to bundle a collection of files and directories into a smaller single file. 

The below example will create a tar archive file EXAMPLE.tar for a directory EXAMPLE in the current working directory.

```bash
$ tar -cvf EXAMPLE.tar EXAMPLE/
```

notice how you can specify the name of the tar file - it doesn't have to have the same name as the original directory.

The cvf options set for the tar command correspond to 

    c – creates a new .tar archive file.
    v – is for verbose. This means the command should print progress information to the screen.
    f – allows you to specify the filename of the archive.


## Tar and zip

Tar can create a .tar archive and then also compress it with gzip in a single command. The resulting .tar.gz file is called a "tar ball". Tarballs are often use for distribution of software/media or backup purposes

To do this just requires adding the 'z' option to the earlier tar command. Unlike gzip which only works on files, creating a tar ball can be done with a file, a directory or multiple directories: 

```bash
$ tar -zcvf file.tar.gz /path/to/file
```

```bash
$ tar -zcvf file.tar.gz /path/to/dir/
```

```bash
$ tar -zcvf file.tar.gz dir1 dir2 dir3
```

# File decompression

So far we've covered how to compress files, but what if you want to uncompress them?

## Gunzip

to decompress or extract a gz file, use the following command:

```bash
$ gunzip  filename
```

Vim (the file editing software mentioned in [Tutorial 3](https://github.com/bmd-lab/tutorials/wiki/Tutorial-3)) is capable of working with .gz files, without you needing to unzip them first.

## Untar

to decompress a tar or tarball file we use the same command as used for the compression but with an additional option flag:

```bash
$ tar -xcvf file.tar.gz filename
```

this time the -x option is used, which tells the tar command to extract.

##

Congratulations, you have learned how to send/receive and compress/decompress files. Now you can move on to [Tutorial 6](https://github.com/bmd-lab/tutorials/wiki/Tutorial-6)