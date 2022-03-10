# File compression

Working with data means people often need to upload or download large files. To save disk space and increase loading speeds files are usually bundled and compressed.  This tutorial details how to handle or create these kind of compressed files.

## Gzip

Gzip is one of the most popular forms of compression that allow you to reduce the size of a file without losing any of the original information

The general syntax for the gzip command is as follows:

``gzip filename``

Gzip compresses only single files and creates a compressed file for each given file. By convention, the name of a file compressed with Gzip should end with either .gz or .z. If you want to keep the original file, use the -k option:

``gzip -k filename``

## Tar

In Linux “tar” stands for tape archive, which is what was used in the old days to deal with tape drives backup. Tar is the most widely used command to bundle a collection of files and directories into a highly compressed single file. 

The below examplewill create a tar archive file EXAMPLE.tar for a directory EXAMPLE in the current working directory.

``tar -cvf EXAMPLE.tar EXAMPLE/``

notice how you can specify the name of the tar file - it doesn't have to have the same name as the original directory.

The cvf options set for the tar command correspond to 

    c – creates a new .tar archive file.
    v – is the option for verbose. This means the command should print progress information to the screen.
    f – allows you to specify the filename of the archive.


## Tar and zip

The tar command included with Linux distributions has integrated compression. It can create a .tar archive and then also compress it with gzip in a single command. The resulting .tar.gz file is called a "tar ball". Tarballs are often use for distribution of software/media or backup purposes

To do this just requires adding the 'z' option to the earlier tar command. Unlike gzip which only works on files, creating a tar ball can be done with a file, a directory or multiple directories: 

``tar -zcvf file.tar.gz /path/to/file``

``tar -zcvf file.tar.gz /path/to/dir/``

``tar -zcvf file.tar.gz dir1 dir2 dir3``

# File decompression

So far we've covered how to compress files, but what if you want to uncompress them?

## Gunzip

to decompress or extract a gz file, use the following command:

``gunzip  filename``

Vim (the file editing software mentioned in [Tutorial 3](https://github.com/bmd-lab/tutorials/wiki/Tutorial-4) is capable of working with .gz files, without you needing to unzip them first.

## Untar

to decompress a tar or tarball file we use the same command as used for the compression but with an additional option flag:

``tar -xcvf file.tar.gz filename``

this time the -x option is used, which tells the tar command to extract.

##

Congratulations, now you can move on to [Tutorial 5](https://github.com/bmd-lab/tutorials/wiki/Tutorial-5)