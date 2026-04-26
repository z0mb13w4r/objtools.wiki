## NAME
  yara-rules-ng: display signature matches from successful YARA rules comparisons.

## SYNOPSIS
  yara-rules-ng  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-h**|**--help**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-v**|**--version**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-V**|**--verbose**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-u**|**--update**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-z**|**--yara-z0mb13w4r**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-r**|**--yara-rules**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-f**|**--yara-forge**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-c** \<yara rules\>|**--check** \<yara rules\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*objfile...*

## DESCRIPTION
This is a bash script that was inspired by the REMnux yara-rules script. This script can be used to scan against a collection of open-source YARA rules, including Yara Rules Project, Yara-Forge and z0mb13w4r YARA rules.

## OPTIONS
  **-h**  
  **--help**  
&nbsp;&nbsp;&nbsp; Print a summary of the options to yara-rules-ng and exit.

  **-v**  
  **--version**  
&nbsp;&nbsp;&nbsp; Print the version number of yara-rules-ng and exit.

  **-V**  
  **--verbose**  
&nbsp;&nbsp;&nbsp; Print additional information.

  **-u**  
  **--update**  
&nbsp;&nbsp;&nbsp; Update or install the YARA rules from YARA Forge, the Yara Rules Project and z0mb13w4r Project.

  **-z**  
  **--yara-z0mb13w4r**  
&nbsp;&nbsp;&nbsp; Apply the YARA rules from z0mb13w4r.

  **-f**  
  **--yara-forge**  
&nbsp;&nbsp;&nbsp; Apply the YARA rules from the YARA Forge.

  **-r**  
  **--yara-rules**  
&nbsp;&nbsp;&nbsp; Apply the YARA rules from the YARA Rules Project.

  **-c \<yara rules\>**  
  **--check \<yara rule\>**  
&nbsp;&nbsp;&nbsp; Use the specified YARA rule.

## COPYRIGHT

  MIT License

  Copyright (c) 2025 Kyle Wickens

  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
