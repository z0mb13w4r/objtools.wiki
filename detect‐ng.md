## NAME
  detect-ng: display signature information about PE files.

## SYNOPSIS
  detect-ng  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-h**|**--help**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-v**|**--version**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-V**|**--verbose**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-c**|**--create**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-e**|**--ep-only**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-m**|**--match-once**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-X**|**--hash**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-E**|**--entropy**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*pefile...*  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*sigfile*

## DESCRIPTION

  detect-ng  displays information about one or more PE format object files. The options control what particular information to display.

  pefile... are the object files to be examined. 32-bit and 64-bit PE files are supported.

  sigfile   are the signature file to be applied.

## OPTIONS
  **-h**  
  **--help**  
&nbsp;&nbsp;&nbsp; Print a summary of the options to detect-ng and exit.

  **-v**  
  **--version**  
&nbsp;&nbsp;&nbsp; Print the version number of detect-ng and exit.

  **-V**  
  **--verbose**  
&nbsp;&nbsp;&nbsp; Print additional information.

  **-c**  
  **--create**  
&nbsp;&nbsp;&nbsp; Create a signature database.

  **-e**  
  **--ep-only**  
&nbsp;&nbsp;&nbsp; Only consider signatures from entry point.

  **-m**  
  **--match-once**  
&nbsp;&nbsp;&nbsp; Match only one signature, then stop.

  **-X**  
  **--hash**  
&nbsp;&nbsp;&nbsp; Calculates and displays the SHA-256 hash.

  **-E**  
  **--entropy**  
&nbsp;&nbsp;&nbsp; Displays the entropy of the object.

## COPYRIGHT

  MIT License

  Copyright (c) 2025 Kyle Wickens

  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.