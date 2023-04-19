# Format

Many files in the standard distribution of Big Red Racing are archive files (WAP,SCN,VHC, etc). These files are like a ZIP file, but with custom compression methods. The format is a simple list of blocks, as follows:

| Type | Description |
| --- | --- |
| byte[1+] | ASCIIZ string containing filename |
| uint32 | size of compressed file |
| uint32 | size of uncompressed file |
| byte | compression level / type |
| byte[..] | compressed data |

This block is repeated until an empty filename is found.

`TODO`: document the compression methods.

# Unpacked

When the game looks for an archive, it also looks for a directory with the same name as the filename of the archive without extension, for example when looking for `BEETLE.VHC` it will check for a directory called `BEETLE`. This way you can mod the game without needing to recompress the file.

`TODO`: when the tool is committed include instructions for unpacking the archives and modding the game.