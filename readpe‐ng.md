## NAME
  readpe-ng: display information about PE files.

## SYNOPSIS
  readpe-ng  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-h**|**--help**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-v**|**--version**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-V**|**--verbose**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-S**|**--section-headers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-F**|**--version-info**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-a**|**--all**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-l**|**--lite**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-H**|**--headers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-G**|**--section-groups**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-D**|**--dos-header**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-O**|**--dos-stub**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-N**|**--nt-header**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-R**|**--relocs**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-E**|**--eat**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-I**|**--iat**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-m**|**--runtime**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-g**|**--debug**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-f**|**--config**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-o**|**--resource**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-d**|**--detect**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-x** \<section\>|**--hex-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-c** \<section\>|**--code-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-s** \<section\>|**--string-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-u** \<section\>|**--unicode-dump=**\<section>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-r** \<section\>|**--relocated-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-C** \<section\>|**--disassemble=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-i**|**--info**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-X**|**--hash**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-e**|**--entropy**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-M** \<options\>|**--disassembler-options=**\<options\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pefile...*

## DESCRIPTION
  readpe-ng displays information about one or more PE format object files. The options control what particular information to display.

  pefile... are the object files to be examined. 32-bit and 64-bit PE files are supported.

## OPTIONS
  **-h**  
  **--help**  
&nbsp;&nbsp;&nbsp; Print a summary of the options to readpe-ng and exit.

  **-v**  
  **--version**  
&nbsp;&nbsp;&nbsp; Print the version number of readpe-ng and exit.

  **-V**  
  **--verbose**  
&nbsp;&nbsp;&nbsp; Print additional information.

  **-S**  
  **--section-headers** 
&nbsp;&nbsp;&nbsp; Displays the information contained in the file's section headers.

  **-F**  
  **--version-info**  
&nbsp;&nbsp;&nbsp; Displays the information contained in the file's version section.

  **-a**  
  **--all**  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--section-headers**, **--version-info**, **--section-groups**, **--dos-header**, **--dos-stub**, **--nt-header**, **--relocs**, **--eat**, **--iat**, **--runtime**, **--debug**, **--resource** and **--detect**.

  **-l**  
  **--lite**  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--section-headers**, **--section-groups**, **--dos-header**, **--nt-header**, **--eat** and **--iat**.

  **-H**  
  **--headers**  
&nbsp;&nbsp;&nbsp; Displays the information contained in the file's headers.
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--section-headers**, **--dos-header** and **--nt-header**.

  **-G**  
  **--section-groups**  
&nbsp;&nbsp;&nbsp; Displays the information contained in the file's version section.

  **-D**  
  **--dos-header**  
&nbsp;&nbsp;&nbsp; Displays the contents of the DOS header.

  **-O**  
  **--dos-stub**  
&nbsp;&nbsp;&nbsp; Displays the contents of the DOS stub.

  **-N**  
  **--nt-header**  
&nbsp;&nbsp;&nbsp; Displays the contents of the NT header.

  **-R**  
  **--relocs**  
&nbsp;&nbsp;&nbsp; Displays the contents of the file's relocation section.

  **-E**  
  **--eat**  
&nbsp;&nbsp;&nbsp; Displays the contents of the Export Address Table section.

  **-I**  
  **--iat**  
&nbsp;&nbsp;&nbsp; Displays the contents of the Import Address Table section.

  **-m**  
  **--runtime**  
&nbsp;&nbsp;&nbsp; Displays the contents of the runtine section.

  **-g**  
  **--debug**  
&nbsp;&nbsp;&nbsp; Displays the contents of the debug information section.

  **-f**  
  **--config**  
&nbsp;&nbsp;&nbsp; Displays the contents of the configuration section.

  **-o**  
  **--resource**  
&nbsp;&nbsp;&nbsp; Displays the contents of the resource information section.

  **-d**  
  **--detect**  
&nbsp;&nbsp;&nbsp; Displays the contents of the signature analysis.

  **-x \<section\>**  
  **--hex-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as a hexadecimal bytes.

  **-c \<section\>**  
  **--code-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as C Language Shell Code.

  **-s \<section\>**  
  **--string-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as printable strings.

  **-u \<section\>**  
  **--unicode-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as printable strings.

  **-r \<section\>**  
  **--relocated-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as a hexadecimal bytes.

  **-C \<section\>**  
  **--disassemble=\<section\>**  
&nbsp;&nbsp;&nbsp; Display the assembler mnemonics for the machine instructions from the input file.

  **-i**  
  **--info**  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: --hash --entropy

  **-X**  
  **--hash**  
&nbsp;&nbsp;&nbsp; Calculates and displays the SHA-256 hash.

  **-e**  
  **--entropy**  
&nbsp;&nbsp;&nbsp; Displays the entropy of the object.

  **-M options**  
  **--disassembler-options=\<options\>**  

  "att"  
  "att-mnemonic"  
&nbsp;&nbsp;&nbsp; Select the AT&T syntax mode.

  "intel"  
  "intel-mnemonic"  
&nbsp;&nbsp;&nbsp; Select the Intel syntax mode.

  "arm32"  
  "arm64"  
  "i386"  
  "i8086"  
  "x86-64"  
  "riscv32"  
  "riscv64"  
  "mips1"  
  "mips2"  
  "mips3"  
  "mips4"  
  "mips5"  
  "mips32"  
  "mips32r2"  
  "mips32r6"  
  "mips64"  
  "mips64r2"  
  "mips64r6"  
&nbsp;&nbsp;&nbsp; Select disassembly for the given architecture.

  "amd64"  
  "intel64"  
&nbsp;&nbsp;&nbsp; Select between AMD64 ISA and Intel64 ISA.

  "addr16"  
  "addr32"  
  "addr64"  
  "data16"  
  "data32"  
&nbsp;&nbsp;&nbsp; Specify the default address size and operand size.

  **-T \<options\>**  
  **--script=\<options\>**

  "add8"  
  "add16"  
  "add32"  
&nbsp;&nbsp;&nbsp; ADD (addition) the input with the given key.

  "not8"  
  "not16"  
  "not32"  
&nbsp;&nbsp;&nbsp; NOT (negation) the input.

  "rol8"  
  "rol16"  
  "rol32"  
&nbsp;&nbsp;&nbsp; ROL (rotate-left) the input with the given key.

  "ror8"  
  "ror16"  
  "ror32"  
&nbsp;&nbsp;&nbsp; ROR (rotate-right) the input with the given key.

  "rot5"  
  "rot13"  
  "rot18"  
  "rot47"  
&nbsp;&nbsp;&nbsp; Caesar substitution cypher, which rotates alphabet characters by the specified amount.

  "shl8"  
  "shl16"  
  "shl32"  
&nbsp;&nbsp;&nbsp; SHL (left-shift) the input with the given key.

  "shr8"  
  "shr16"  
  "shr32"  
&nbsp;&nbsp;&nbsp; SHR (right-shift) the input with the given key.

  "sub8"  
  "sub16"  
  "sub32"  
&nbsp;&nbsp;&nbsp; SUB (subtract) the input with the given key.

  "xor8"  
  "xor16"  
  "xor32"  
&nbsp;&nbsp;&nbsp; XOR (eXclusive OR) the input with the given key.

  "dec"  
  "inc"  
&nbsp;&nbsp;&nbsp; Amount to increment or decrement the given key.

## COPYRIGHT

  MIT License

  Copyright (c) 2025 Kyle Wickens

  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.