## flags

| flag       | Abbreviated | Complete     |
|:----------:|:-----------:|:------------:|
| compress   | -z          | --compress   |
| decompress | -d          | --decompress |
| keep       | -k          | --keep       |
| fast       | -1          | --fast       |
| best       | -9          | --best       |
| verbose    | -v          | --verbose    |

## bzip2

| Compression | Decompression | Level (1-9) | Instruction                     | Result   |
|:-----------:|:-------------:|:-----------:| ------------------------------- |:-------- |
| +           | -             | default     | bzip2 file                      | file.bz2 |
| +           | -             | default     | bzip2 -z file                   | file.bz2 |
| +           | -             | 4           | bzip2 -4 file                   | file.bz2 |
| +           | -             | default     | cat file \| bzip2 > file.bz2    | file.bz2 |
| +           | -             | default     | cat file \| bzip2 -z > file.bz2 | file.bz2 |
| +           | -             | 9           | cat file \| bzip2 -9 > file.bz2 | file.bz2 |
| -           | +             | -           | bzip2 -d file.bz2               | file     |
| -           | +             | -           | cat file.bz2 \| bzip2 -d > file | file     |

## gzip

| Compression | Decompression | Level (1-9) | Instruction                   | Result  |
|:-----------:|:-------------:|:-----------:| ----------------------------- | ------- |
| +           | -             | default     | gzip file                     | file.gz |
| +           | -             | 6           | gzip -6 file                  | file.gz |
| +           | -             | default     | cat file \| gzip > file.gz    | file.gz |
| +           | -             | 9           | cat file \| gzip -9 > file.gz | file.gz |
| -           | +             | -           | gzip -d file.gz               | file    |
| -           | +             | -           | cat file.gz \| gzip -d > file | file    |

## lzip

| Compression | Decompression | Level (1-9) | Instruction                   | Result  |
|:-----------:|:-------------:|:-----------:| ----------------------------- |:------- |
| +           | -             | default     | lzip file                     | file.lz |
| +           | -             | 6           | lzip -6 file                  | file.lz |
| +           | -             | default     | cat file \| lzip > file.lz    | file.lz |
| +           | -             | 9           | cat file \| lzip -9 > file.lz | file.lz |
| -           | +             | -           | lzip -d file.lz               | file    |
| -           | +             | -           | cat file.lz \| lzip -d > file | file    |

## lzma

| Compression | Decompression | Level (1-9) | Instruction                     | Result    |
|:-----------:|:-------------:|:-----------:| ------------------------------- |:--------- |
| +           | -             | default     | lzma file                       | file.lzma |
| +           | -             | default     | lzma -z file                    | file.lzma |
| +           | -             | 5           | lzma -5 file                    | file.lzma |
| +           | -             | default     | cat file \| lzma > file.lzma    | file.lzma |
| +           | -             | default     | cat file \| lzma -z > file.lzma | file.lzma |
| +           | -             | 9           | cat file \| lzma -9 > file.lzma | file.lzma |
| -           | +             | -           | lzma -d file.lzma               | file      |
| -           | +             | -           | cat file.lzma \| lzma -d > file | file      |

## lzop

| Compression | Decompression | Level (1-9) | Instruction                    | Result   |
|:-----------:|:-------------:|:-----------:| ------------------------------ |:-------- |
| +           | -             | default     | lzop file                      | file.lzo |
| +           | -             | 2           | lzop -2 file                   | file.lzo |
| +           | -             | default     | cat file \| lzop > file.lzo    | file.lzo |
| +           | -             | 9           | cat file \| lzop -9 > file.lzo | file.lzo |
| -           | +             | -           | lzop -d file.lzo               | file     |
| -           | +             | -           | cat file.lzo \| lzop -d > file | file     |

## xz

| Compression | Decompression | Level (1-9, e) | Instruction                 | Result  |
|:-----------:|:-------------:|:--------------:| --------------------------- |:------- |
| +           | -             | default        | xz file                     | file.xz |
| +           | -             | default        | xz -z file                  | file.xz |
| +           | -             | 6              | xz -6 file                  | file.xz |
| +           | -             | e              | xz -e file                  | file.xz |
| +           | -             | 9e             | xz -9e file                 | file.xz |
| +           | -             | default        | cat file \| xz > file.xz    | file.xz |
| +           | -             | default        | cat file \| xz -z > file.xz | file.xz |
| +           | -             | 9              | cat file \| xz -9 > file.xz | file.xz |
| -           | +             | -              | xz -d file.xz               | file    |
| -           | +             | -              | cat file.xz \| xv -d > file | file    |

## zstd

| Compression | Decompression | Level (1-19) | Instruction                     | Result   |
|:-----------:|:-------------:|:------------:| ------------------------------- |:-------- |
| +           | -             | default      | zstd file                       | file.zst |
| +           | -             | default      | zstd -z file                    | file.zst |
| +           | -             | 5            | zstd -5 file                    | file.zst |
| +           | -             | default      | cat file \| zstd > file.zst     | file.zst |
| +           | -             | default      | cat file \| zstd -z > file.zst  | file.zst |
| +           | -             | 19           | cat file \| zstd -19 > file.zst | file.zst |
| -           | +             | -            | zstd -d file.zst                | file     |
| -           | +             | -            | cat file.zst\| zstd -d > file   | file     |
