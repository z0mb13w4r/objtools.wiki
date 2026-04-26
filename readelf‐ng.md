## NAME

  readelf-ng: display information about ELF files.

## SYNOPSIS

  readelf-ng  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-a**|**--all**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-H**|**--help**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-v**|**--version**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-A**|**--arch-specific**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-I**|**--histogram**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-S**|**--section-headers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-V**|**--version-info**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-d**|**--dynamic**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-e**|**--headers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-g**|**--section-groups**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-t**|**--section-details**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-h**|**--file-header**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-l**|**--program-headers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-n**|**--notes**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-r**|**--relocs**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-s**|**--symbols**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-u**|**--unwind**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-D**|**--use-dynamic**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-C**|**--demangle**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-x** \<section\>|**--hex-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-Z** \<section\>|**--code-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-p** \<section\>|**--string-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-U** \<section\>|**--unicode-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-R** \<section\>|**--relocated-dump=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-m** \<section\>|**--disassemble=**\<section\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-z**|**--decompress**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-I**|**--info**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-X**|**--hash**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-E**|**--entropy**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-w**|[**aAcFikKLmrRsptTuUgX**]|  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**--debug-dump**|[=abbrev,=addr,=cu_index,=frames-interp,=info,=links,=follow-links,=decodedline,=macro,=aranges,=ranges,=str,=pubnames,=pubtypes,=trace_aranges,=trace_abbrev,=trace_info,=gdb_index,=enhanced]]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-M** \<options\>|**--disassembler-options=**\<options\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-T** \<options\>|**--script=**\<options\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*elffile...*

## DESCRIPTION

readelf-ng displays information about one or more ELF-format object files. The options control what particular information to display.

*elffile...* are the object files to be examined. 32-bit and 64-bit ELF files are supported, as are archives containing ELF files.

## OPTIONS

  **-H**  
  **--help**  
&nbsp;&nbsp;&nbsp; Print a summary of the options to readelf-ng and exit.

  **-v**  
  **--version**  
&nbsp;&nbsp;&nbsp; Print the version number of readelf-ng and exit. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#version)

  **-a**  
  **--all**  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--arch-specific**, **--histogram**, **--section-headers**, **--version-info**, **--dynamic**, **--section-groups**, **--file-header**, **--program-headers**, **--notes**, **--relocs**, **--symbols** and **--unwind**.

  **-A**  
  **--arch-specific**  
&nbsp;&nbsp;&nbsp; Displays architecture-specific information in the file. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#arch-specific)

  **-I**  
  **--histogram**  
&nbsp;&nbsp;&nbsp; Display a histogram of bucket list lengths when displaying the contents of the symbol tables. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#histogram)

  **-S**  
  **--section-headers**  
&nbsp;&nbsp;&nbsp; Displays the information contained in the file's section headers. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#section-headers)

  **-V**  
  **--version-info**  
&nbsp;&nbsp;&nbsp; Displays the contents of the version sections in the file. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#version-info)

  **-d**  
  **--dynamic**  
&nbsp;&nbsp;&nbsp; Displays the contents of the file's dynamic section. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#dynamic)

  **-e**  
  **--headers**  
&nbsp;&nbsp;&nbsp; Display all the headers in the file.  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--section-headers**, **--file-header** and **--program-headers**.

  **-g**  
  **--section-groups**  
&nbsp;&nbsp;&nbsp; Displays the information contained in the file's section groups. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#section-groups)

  **-t**  
  **--section-details**  
&nbsp;&nbsp;&nbsp; Displays the detailed section information. Implies **-S**. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#section-details)

  **-h**  
  **--file-header**  
&nbsp;&nbsp;&nbsp; Displays the information contained in the ELF header at the start of the file. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#file-header)

  **-l**  
  **--program-headers**  
&nbsp;&nbsp;&nbsp; Displays the information contained in the file's segment headers. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#program-headers)

  **-n**  
  **--notes**  
&nbsp;&nbsp;&nbsp; Displays the contents of the NOTE segments. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#notes)

  **-r**  
  **--relocs**  
&nbsp;&nbsp;&nbsp; Displays the contents of the file's relocation section. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#relocs)

  **-s**  
  **--symbols**  
&nbsp;&nbsp;&nbsp; Displays the entries in the symbol table section of the file. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#symbols)

  **-u**  
  **--unwind**  
&nbsp;&nbsp;&nbsp; Displays the contents of the file's unwind section. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#unwind)

  **-D**  
  **--use-dynamic**  
&nbsp;&nbsp;&nbsp; Use the dynamic section info when displaying symbols.

  **-C**  
  **--demangle**  
&nbsp;&nbsp;&nbsp; Decode (demangle) low-level symbol names into user-level names. This makes C++ function names readable. Different compilers have different mangling styles.

  **-x \<section\>**  
  **--hex-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as hexadecimal bytes.

  **-Z \<section\>**  
  **--code-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as C Language Shell Code.

  **-p \<section\>**  
  **--string-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as printable strings.

  **-U \<section\>**  
  **--unicode-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as printable strings.

  **-R \<section\>**  
  **--relocated-dump=\<section\>**  
&nbsp;&nbsp;&nbsp; Displays the contents of the indicated section as hexadecimal bytes.

  **-m \<section\>**  
  **--disassemble=\<section\>**  
&nbsp;&nbsp;&nbsp; Display the assembler mnemonics for the machine instructions from the input file. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#disassemble)

  **-z**  
  **--decompress**  
&nbsp;&nbsp;&nbsp; Requests that the section(s) being dumped by **x**, **R** or **p** options are decompressed before being displayed.

  **-I**  
  **--info**  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--hash** and **--entropy**. 

  **-X**  
  **--hash**  
&nbsp;&nbsp;&nbsp; Calculates and displays the SHA-256 hash. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#hash)

  **-E**  
  **--entropy**  
&nbsp;&nbsp;&nbsp; Displays the entropy of the object. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90examples#entropy)

  **-w|[aAcFikKLmrRsptTuUgX]**  
  **--debug-dump|[=abbrev, =addr, =cu_index, =frames-interp, =info, =links, =follow-links, =decodedline, =macro, =aranges, =ranges, =str, =pubnames, =pubtypes, =trace_aranges, =trace_abbrev, =trace_info, =gdb_index, =enhanced]**

  "a"  
  "=abbrev"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_abbrev** section. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90dwarf#debug_abbrev)

  "A"  
  "=addr"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_addr** section.

  "c"  
  "=cu_index"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_cu_index** and/or **.debug_tu_index** sections.

  "F"  
  "=frames-interp"  
&nbsp;&nbsp;&nbsp; Display the interpreted contents of a **.debug_frame** section. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90dwarf#debug_frame)

  "i"  
  "=info"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_info section**. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90dwarf#debug_info)

  "k"  
  "=links"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.gnu_debuglink** and/or **.gnu_debugaltlink** sections.

  "K"  
  "=follow-links"  
&nbsp;&nbsp;&nbsp; Display the contents of any selected debug sections that are found in linked, separate debug info file(s).

  "L"  
  "=decodedline"  
&nbsp;&nbsp;&nbsp; Displays the interpreted contents of the **.debug_line** section. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90dwarf#debug_line)

  "m"  
  "=macro"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_macro** and/or **.debug_macinfo** sections. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90dwarf#debug_macro)

  "r"  
  "=aranges"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_aranges** section. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90dwarf#debug_aranges)

  "R"  
  "=ranges"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_ranges** and/or **.debug_rnglists** sections.

  "s"  
  "=str"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_str** and/or **.debug_line_str** and/or **.debug_str_offsets** sections. [MORE INFO...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng%E2%80%90dwarf#debug_str)

  "p"  
  "=pubnames"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_pubnames** and/or **.debug_gnu_pubnames** sections.

  "t"  
  "=pubtypes"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_pubtypes** and/or **.debug_gnu_pubtypes** sections.

  "T"  
  "=trace_aranges"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.trace_aranges** section.

  "u"  
  "=trace_abbrev"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.trace_abbrev** section.

  "U"  
  "=trace_info"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.trace_info** section.

  "g"  
  "=gdb_index"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.gdb_index** and/or **.debug_names** sections.

  "X"  
  "=enhanced"  
&nbsp;&nbsp;&nbsp; Displays the contents in the enhanced mode format.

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
