* bzip2 
  
  |                   | Instruction                     | Result   |
  |:----------------- | ------------------------------- |:-------- |
  | Compression       | bzip2 file                      | file.bz2 |
  | Compression       | bzip2 -z file                   | file.bz2 |
  | Compression 1 a 9 | bzip2 -4 file                   | file.bz2 |
  | Compression       | cat file \| bzip2 > file.bz2    | file.bz2 |
  | Compression       | cat file \| bzip2 -z > file.bz2 | file.bz2 |
  | Compression 1 a 9 | cat file \| bzip2 -9 > file.bz2 | file.bz2 |
  | Decompression     | bzip2 -d file.bz2               | file     |
  | Decompression     | cat file.bz2 \| bzip2 -d > file | file     |

* gzip
  
  |               | Instruction                   | Result  |
  | ------------- | ----------------------------- | ------- |
  | Compression   | gzip file                     | file.gz |
  | Compression   | cat file \| gzip > file.gz    | file.gz |
  | Decompression | gzip -d file.gz               | file    |
  | Decompression | cat file.gz \| gzip -d > file | file    |

* lzip
  
  |                   | Instruction                   | Result  |
  |:----------------- | ----------------------------- |:------- |
  | Compression       | lzip file                     | file.lz |
  | Compression 1 a 9 | lzip -6 file                  | file.lz |
  | Compression       | cat file \| lzip > file.lz    | file.lz |
  | Compression 1 a 9 | cat file \| lzip -9 > file.lz | file.lz |
  | Decompression     | lzip -d file.lz               | file    |
  | Decompression     | cat file.lz \| lzip -d > file | file    |

* lzma
  
  |                   | Instruction                     | Result    |
  |:----------------- | ------------------------------- |:--------- |
  | Compression       | lzma file                       | file.lzma |
  | Compression       | lzma -z file                    | file.lzma |
  | Compression 1 a 9 | lzma -5 file                    | file.lzma |
  | Compression       | cat file \| lzma > file.lzma    | file.lzma |
  | Compression       | cat file \| lzma -z > file.lzma | file.lzma |
  | Compression 1 a 9 | cat file \| lzma -9 > file.lzma | file.lzma |
  | Decompression     | lzma -d file.lzma               | file      |
  | Decompression     | cat file.lzma \| lzma -d > file | file      |

* lzop
  
  |                   | Instruction                    | Result   |
  |:----------------- | ------------------------------ |:-------- |
  | Compression       | lzop file                      | file.lzo |
  | Compression 1 a 9 | lzop -2 file                   | file.lzo |
  | Compression       | cat file \| lzop > file.lzo    | file.lzo |
  | Compression 1 a 9 | cat file \| lzop -9 > file.lzo | file.lzo |
  | Decompression     | lzop -d file.lzo               | file     |
  | Decompression     | cat file.lzo\| lzop -d > file  | file     |

* xz

* zstd
