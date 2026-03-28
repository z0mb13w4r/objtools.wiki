## NAME
  objhash-ng: display information about ELF files.

## SYNOPSIS
  objhash-ng  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-H**|**--help**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-V**|**--version**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-s**|**--sections**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-h**|**--headers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-a**|**--all**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-z**|**--show-size**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-x** \<section\>|**--hex-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-p** \<section\>|**--string-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-P** \<size\>|**--piecewise=**\<size\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-T** \<size\>|**--threshold=**\<size>\]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--md5**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--sha1**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--sha256**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--sha512**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--ssdeep**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*elffile...*

## DESCRIPTION

objhash-ng generates hashes of ELF-format object files for malware detection and digital forensics. The utility supports fuzz-hashing and context-triggered piecewise hashing. The options control what particular information to display.

*elffile...* are the object files to be examined. 32-bit and 64-bit ELF files are supported.

## OPTIONS

  **-H**  
  **--help**  
&nbsp;&nbsp;&nbsp; Print a summary of the options to objhash-ng and exit.

  **-V**  
  **--version**  
&nbsp;&nbsp;&nbsp; Print the version number of objhash-ng and exit. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/objhash%E2%80%90ng%E2%80%90examples#version)

  **-s**  
  **--sections**  
&nbsp;&nbsp;&nbsp; Displays the information contained in the file's section headers and reports the SHA-256 for the section data. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/objhash%E2%80%90ng%E2%80%90examples#sections)

  **-h**  
  **--headers**  
&nbsp;&nbsp;&nbsp; Displays the information contained in the file's section headers and reports the SHA-256 for the section header. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/objhash%E2%80%90ng%E2%80%90examples#headers)

  **-a**  
  **--all**  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--sections** and **--headers**.

  **-z**  
  **--show-size**  
&nbsp;&nbsp;&nbsp; Display the file size before hash. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/objhash%E2%80%90ng%E2%80%90examples#size)

  **-x \<section\>**  
  **--hex-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as a hexadecimal. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/objhash%E2%80%90ng%E2%80%90examples#hexdump)

  **-p \<section\>**  
  **--string-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as printable strings. [MORE INFO..](https://github.com/z0mb13w4r/objtools/wiki/objhash%E2%80%90ng%E2%80%90examples#strdump)

  **-P \<size\>**  
  **--piecewise=\<size\>**  
&nbsp;&nbsp;&nbsp; Piecewise mode. Breaks files into chunks before hashing. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/objhash%E2%80%90ng%E2%80%90examples#piecewise)

  **-T \<size\>**  
  **--threshold=\<size\>**  
&nbsp;&nbsp;&nbsp; Threshold mode. Only hash files smaller than the given threshold.

  **--md5**  
  **--sha1**  
  **--sha256**  
  **--sha512**  
  **--ssdeep**  
&nbsp;&nbsp;&nbsp; Encodes the input file using the specified cryptographic hash. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/objhash%E2%80%90ng%E2%80%90examples#hash)

## COPYRIGHT

  MIT License

  Copyright (c) 2025 Kyle Wickens

  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
