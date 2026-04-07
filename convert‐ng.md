## NAME
  convert-ng: Swiss Army Knife for data manipulation.

## SYNOPSIS
  convert-ng  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-H**|**--help**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-V**|**--version**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-v**|**--verbose**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-O** \<filespec\>|**--output=**\<filespec\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*objfile...*

## DESCRIPTION

  convert-ng is a Swiss Army Knife for manipulating data in complex ways using operations xor, addition, subtraction, logical shifts and rotations, base32 and base64.

## OPTIONS

  **-H**  
  **--help**  
&nbsp;&nbsp;&nbsp; Print a summary of the options to convert-ng and exit.

  **-V**  
  **--version**  
&nbsp;&nbsp;&nbsp; Print the version number of convert-ng and exit. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/convert%E2%80%90ng%E2%80%90examples#version)

  **-v**  
  **--verbose**
&nbsp;&nbsp;&nbsp; Print additional information.

  **-O \<filespec\>**  
  **--output=\<filespec\>**  
&nbsp;&nbsp;&nbsp; Requests that normal output be directed to the given filename.

  add8  
  add16  
  add32  
&nbsp;&nbsp;&nbsp; ADD (addition) the input with the given key.

  not8  
  not16  
  not32  
&nbsp;&nbsp;&nbsp; NOT (negation) the input.

  rol8  
  rol16  
  rol32  
&nbsp;&nbsp;&nbsp; ROL (rotate-left) the input with the given key.

  ror8  
  ror16  
  ror32  
&nbsp;&nbsp;&nbsp; ROR (rotate-right) the input with the given key.

  rot5  
  rot13  
  rot18  
  rot47  
&nbsp;&nbsp;&nbsp; Caesar substitution cipher which rotates alphabet characters by the specified amount. [MORE INFO..](https://github.com/z0mb13w4r/objtools/wiki/convert%E2%80%90ng%E2%80%90examples#rot)

  shl8  
  shl16  
  shl32  
&nbsp;&nbsp;&nbsp; SHL (left-shift) the input with the given key.

  shr8  
  shr16  
  shr32  
&nbsp;&nbsp;&nbsp; SHR (right-shift) the input with the given key.

  sub8  
  sub16  
  sub32  
&nbsp;&nbsp;&nbsp; SUB (subtract) the input with the given key.

  xor8  
  xor16  
  xor32  
&nbsp;&nbsp;&nbsp; XOR (eXclusive OR) the input with the given key.

  dec  
  inc  
&nbsp;&nbsp;&nbsp; Amount to increment or decrement the given key.

  bin8d  
  bin16d  
  bin32d  
&nbsp;&nbsp;&nbsp; Converts a binary byte string back into its raw value. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/convert%E2%80%90ng%E2%80%90examples#bin)

  bin8e  
  bin16e  
  bin32e  
&nbsp;&nbsp;&nbsp; Converts the input string to binary bytes separated by a delimiter. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/convert%E2%80%90ng%E2%80%90examples#bin)

  dec8d  
  dec16d  
  dec32d  
&nbsp;&nbsp;&nbsp; Converts the data from an ordinal integer array back into its raw form.

  dec8e  
  dec16e  
  dec32e  
&nbsp;&nbsp;&nbsp; Converts the input data to an ordinal integer array.

  hex8d  
  hex16d  
  hex32d  
&nbsp;&nbsp;&nbsp; Converts a hexadecimal byte string back into its raw value.

  hex8e  
  hex16e  
  hex32e  
&nbsp;&nbsp;&nbsp; Converts the input string to hexadecimal bytes separated by a delimiter.

  base32d  
  base32e  
  base58d  
  base58e  
  base64d  
  base64e  
  base85d  
  base85e  
&nbsp;&nbsp;&nbsp; Encoding and decoding data using a restricted set of symbols. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/convert%E2%80%90ng%E2%80%90examples#base)

  vigenered  
  vigeneree  
&nbsp;&nbsp;&nbsp; Encoding and decoding data using Vigenere Cipher. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/convert%E2%80%90ng%E2%80%90examples#vigenere)

  rol8brute  
  ror8brute  
  shl8brute  
  shr8brute  
  xor8brute  

  rol16brute  
  ror16brute  
  shl16brute  
  shr16brute  
  xor16brute  
&nbsp;&nbsp;&nbsp; Enumerate all possible solutions. The current maximum key length is 2 due to performance.

## COPYRIGHT

  MIT License

  Copyright (c) 2025 Kyle Wickens

  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
