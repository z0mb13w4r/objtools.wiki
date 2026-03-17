## NAME
  objdump-ng: display information about ELF and PE files.

## SYNOPSIS
  objdump-ng  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-H**|**--help**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-V**|**--version**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-v**|**--verbose**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-D**|**--disassemble-all**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-C**|**--capstone-all**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-S**|**--source**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-T**|**--dynamic-symbols**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-R**|**--dynamic-reloc**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-d**|**--disassemble**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-c**|**--capstone**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-g**|**--debugging**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-e**|**--debugging-tags**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-s**|**--full-contents**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-t**|**--symbols**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-r**|**--reloc**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-f**|**--file-headers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-p**|**--private-headers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-h**|**--section-headers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-x**|**--all-headers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-l**|**--line-numbers**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--no-addresses**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--no-show-raw-insn**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--prefix-addresses**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--start-address=**\<address\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--stop-address=**\<address\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-X**|**--hash**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-W**|[**aAcFikKLmrRsptTuUgX**]|  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**--dwarf**|[=abbrev,=addr,=cu_index,=frames-interp,=info,=links,=follow-links,=decodedline,=macro,=aranges,=ranges,=str,=pubnames,=pubtypes,=trace_aranges,=trace_abbrev,=trace_info,=gdb_index,=enhanced]]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-M** \<options\>|**--disassembler-options=**\<options\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*objfile...*

## DESCRIPTION

objdump-ng displays information about one or more object files. The options control what particular information to display. This information is mostly useful to programmers who are working on the compilation tools, as opposed to programmers who just want their program to compile and work.

*objfile...* are the object files to be examined. When you specify archives, it shows information on each of the member object files.

## OPTIONS

  **-H**  
  **--help**  
&nbsp;&nbsp;&nbsp; Print a summary of the options to objdump-ng and exit.

  **-v**  
  **--version**  
&nbsp;&nbsp;&nbsp; Print the version number of objdump-ng and exit.

  **-v**  
  **--verbose**  
&nbsp;&nbsp;&nbsp; Print additional information.

  **-D**
  **--disassemble-all**  
&nbsp;&nbsp;&nbsp; Like **-d**, but disassemble the contents of all sections, not just those expected to contain instructions.  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--disassemble**.

  **-C**  
  **--capstone-all**  
&nbsp;&nbsp;&nbsp; Like **-c**, but disassemble the contents of all sections, not just those expected to contain instructions.  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--disassemble**.

  **-S**  
  **--source**  
&nbsp;&nbsp;&nbsp; Display source code intermixed with disassembly, if possible. Implies **-d**.  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--disassemble**.

  **-T**  
  **--dynamic-symbols**  
&nbsp;&nbsp;&nbsp; Print the dynamic symbol table entries of the file.

  **-R**  
  **--dynamic-reloc**  
&nbsp;&nbsp;&nbsp; Print the dynamic relocation entries of the file. This is only meaningful for dynamic objects, such as certain types of shared libraries.

  **-d**  
  **--disassemble**  
&nbsp;&nbsp;&nbsp; Display the assembler mnemonics for the machine instructions from the input file.

  **-c**  
  **--capstone**  
    Display the assembler mnemonics for the machine instructions from the input file, use the Capstone Disassembler Framework.  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--disassemble**.

  **-g**  
  **--debugging**  
&nbsp;&nbsp;&nbsp; Display debugging information.

  **-e**  
  **--debugging-tags**  
&nbsp;&nbsp;&nbsp; Like **-g**, but the information is generated in a format compatible with ctags tool.

  **-s**  
  **--full-contents**  
&nbsp;&nbsp;&nbsp; Display the full contents of any sections requested.

  **-t**  
  **--symbols**  
&nbsp;&nbsp;&nbsp; Print the symbol table entries of the file.

  **-r**  
  **--reloc**  
&nbsp;&nbsp;&nbsp; Print the relocation entries of the file.

  **-f**  
  **--file-headers**  
&nbsp;&nbsp;&nbsp; Display summary information from the overall header of each of the objfile files.

  **-p**  
  **--private-headers**  
&nbsp;&nbsp;&nbsp; Print information that is specific to the object file format.

  **-h**  
  **--section-headers**  
&nbsp;&nbsp;&nbsp; Display summary information from the section headers of the object file.

  **-x**  
  **--all-headers**  
&nbsp;&nbsp;&nbsp; Display all available header information, including the symbol table and relocation entries.  
&nbsp;&nbsp;&nbsp; Equivalent to specifying: **--symbols**, **--reloc**, **--file-headers**, **--private-headers** and **--section-headers**.

  **-l**  
  **--line-numbers**  
&nbsp;&nbsp;&nbsp; Label the display (using debugging information) with the filename and source line numbers corresponding to the object code or relocs shown. Only useful with **-d**, **-D**, or **-r**.

  **--no-addresses**  
&nbsp;&nbsp;&nbsp; When disassembling, don't print addresses on each line or for symbols and relocation offsets. In combination with **--no-show-raw-insn** this may be useful for comparing compiler output.

  **--no-show-raw-insn**
&nbsp;&nbsp;&nbsp; When disassembling instructions, do not print the instruction bytes. This is the default when **--prefix-addresses** is used.

  **--prefix-addresses**  
&nbsp;&nbsp;&nbsp; When disassembling, print the complete address on each line.

  **--start-address=\<address\>**  
&nbsp;&nbsp;&nbsp; Start displaying data at the specified address. This affects the output of the **-d**, **-r** and **-s** options.

  **--stop-address=\<address\>**  
&nbsp;&nbsp;&nbsp; Stop displaying data at the specified address. This affects the output of the **-d**, **-r** and **-s** options.

  **-X**  
  **--hash**  
&nbsp;&nbsp;&nbsp; Calculates and displays the SHA-256 hash.

  **-W|[aAcFikKLmrRsptTuUgX]**  
  **--dwarf|[=abbrev, =addr, =cu_index, =frames-interp, =info, =links, =follow-links, =decodedline, =macro, =aranges, =ranges, =str, =pubnames, =pubtypes, =trace_aranges, =trace_abbrev, =trace_info, =gdb_index, =enhanced]**

  "a"  
  "=abbrev"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_abbrev** section.

  "A"  
  "=addr"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_addr** section.

  "c"  
  "=cu_index"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_cu_index** and/or **.debug_tu_index** sections.

  "F"  
  "=frames-interp"  
&nbsp;&nbsp;&nbsp; Display the interpreted contents of a **.debug_frame** section.

  "i"  
  "=info"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_info section**.

  "k"  
  "=links"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.gnu_debuglink** and/or **.gnu_debugaltlink** sections.

  "K"  
  "=follow-links"  
&nbsp;&nbsp;&nbsp; Display the contents of any selected debug sections that are found in linked, separate debug info file(s).

  "L"  
  "=decodedline"  
&nbsp;&nbsp;&nbsp; Displays the interpreted contents of the **.debug_line** section.

  "m"  
  "=macro"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_macro** and/or **.debug_macinfo** sections.

  "r"  
  "=aranges"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_aranges** section.

  "R"  
  "=ranges"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_ranges** and/or **.debug_rnglists** sections.

  "s"  
  "=str"  
&nbsp;&nbsp;&nbsp; Displays the contents of the **.debug_str** and/or **.debug_line_str** and/or **.debug_str_offsets** sections.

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

## COPYRIGHT

  MIT License

  Copyright (c) 2025 Kyle Wickens

  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
