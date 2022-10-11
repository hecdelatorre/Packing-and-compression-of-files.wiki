## Flags

| UNIX-style | GNU-style        |
|:----------:|:----------------:|
| -c         | --create         |
| -v         | --verbose        |
| -f         | --file           |
| -x         | --extract, --get |
| -r         | --append         |
| -t         | --list           |
| -C         | --directory      |
| -z         | --gzip           |
| -j         | --bzip2          |
| -J         | --xz             |
|            | --lzip           |
|            | --lzma           |
|            | --lzop           |
|            | --zstd           |

## Use of tar

| Packaging | Extraction | Compression | Decompression | Level   | Algorithm | Instruction                                    | Result      |
|:---------:|:----------:|:-----------:|:-------------:|:-------:|:---------:| ---------------------------------------------- |:----------- |
| +         | -          | -           | -             | -       | -         | tar -cvf file.tar fileX folderX                | file.tar    |
| +         | -          | -           | -             | -       | -         | tar cvf - fileX folderX > file.tar             | file.tar    |
| -         | +          | -           | -             | -       | -         | tar -xvf file.tar                              | files       |
| -         | +          | -           | -             | -       | -         | cat file.tar \| tar xvf -                      | files       |
| +         | -          | +           | -             | default | xz        | tar -Jcvf file.tar.xz fileX folderX            | file.tar.xz |
| +         | -          | +           | -             | default | xz        | tar Jcvf - fileX folderX > file.tar.xz         | file.tar.xz |
| +         | -          | +           | -             | default | xz        | tar cvf - fileX folderX \| xz > file.tar.xz    | file.tar.xz |
| +         | -          | +           | -             | 9       | xz        | tar cvf - fileX folderX \| xz -9 > file.tar.xz | file.tar.xz |
| -         | +          | -           | +             | -       | xz        | tar -Jxvf file.tar.xz                          | files       |
| -         | +          | -           | +             | -       | xz        | cat file.tar.xz \| tar Jxvf -                  | files       |
| -         | +          | -           | +             | -       | xz        | cat file.tar.xz \| xz -d \| tar xvf -          | files       |
| -         | -          | -           | -             | -       | xz        | tar -Jtf file.tar.xz                           | list files  |
| -         | -          | -           | -             | -       | xz        | cat file.tar.xz \| tar Jtf -                   | list files  |

## Use with curl

| Packaging | Extraction | Compression | Decompression | Instruction                                                                                                           | Result     |
|:---------:|:----------:|:-----------:|:-------------:| --------------------------------------------------------------------------------------------------------------------- | ---------- |
| -         | -          | -           | -             | curl -fsSL https://gitlab.com/hecdelatorre/dotfiles/-/archive/v2.1.0/dotfiles-v2.1.0.tar.bz2 \| tar jtf -             | list files |
| -         | +          | -           | +             | curl -fsSL https://gitlab.com/hecdelatorre/dotfiles/-/archive/v2.1.0/dotfiles-v2.1.0.tar.bz2 \| tar jxvf -            | files      |
| -         | +          | -           | +             | curl -fsSL https://gitlab.com/hecdelatorre/dotfiles/-/archive/v2.1.0/dotfiles-v2.1.0.tar.bz2 \| bzip2 -d \| tar xvf - | files      |