## Flags

|                                                    | UNIX-style | GNU-style    |
| -------------------------------------------------- |:----------:|:------------:|
| put SIZE bytes per output file                     | -b         | --bytes=SIZE |
| use numeric suffixes starting at 0, not alphabetic | -d         |              |
| use hex suffixes starting at 0, not alphabetic     | -x         |              |

## Use of Split

| Packaging | Extraction | Compression | Decompression | Level   | Algorithm | Instruction                                                          | Result                            |
|:---------:|:----------:|:-----------:|:-------------:|:-------:|:---------:| -------------------------------------------------------------------- |:--------------------------------- |
| -         | -          | -           | -             | -       | -         | split -b 50M -d fileX fileX.                                         | file.00,file.01,..                |
| -         | -          | -           | -             | -       | -         | cat fileX \| split -b 64M -d - file.                                 | file.00,file.01,..                |
| -         | -          | -           | -             | -       | -         | cat file.* > file                                                    | file                              |
| -         | -          | +           | -             | default | gzip      | cat fileX \| gzip \| split -b 64M -x - file.gz.                      | file.gz.00,file.gz.01,...         |
| -         | -          | +           | -             | 9       | gzip      | cat fileX \| gzip -9 \| split -b 64M -x - file.gz.                   | file.gz.00,file.gz.01,...         |
| -         | -          | -           | +             | -       | gzip      | cat fileX.gz.* \| gzip -d > file                                     | file                              |
| +         | -          | -           | -             | -       | -         | tar cvf - fileX folderX \| split -b 64M -d - file.tar.               | file.tar.00,file.tar.01,...       |
| -         | -          | -           | -             | -       | -         | cat file.tar.* \| tar tf -                                           | list files                        |
| -         | +          | -           | -             | -       | -         | cat file.tar.* \| tar xvf -                                          | files                             |
| +         | -          | +           | -             | default | gzip      | tar zcvf - fileX folderX \| split -b 64M -x - file.tar.gz.           | file.tar.gz.00,file.tar.gz.00,... |
| +         | -          | +           | -             | 9       | gzip      | tar cvf - fileX folderX \| gzip -9 \| split -b 64M -x - file.tar.gz. | file.tar.gz.00,file.tar.gz.00,... |
| -         | -          | -           | -             | -       | gzip      | cat file.tar.gz.* \| tar ztf -                                       | list files                        |
| -         | +          | -           | +             | -       | gzip      | cat file.tar.gz.* \| tar zxvf -                                      | files                             |
| -         | +          | -           | +             | -       | gzip      | cat file.tar.gz.* \| gzip -d \| tar xvf -                            | files                             |