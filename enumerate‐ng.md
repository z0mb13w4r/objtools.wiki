## NAME
  enumerate-ng: display enumeration and privilege escalation information about the device or firmware image.

## SYNOPSIS

enumerate-ng  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-h**|**--help**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-v**|**--version**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-u** \<USERNAME\>|**--username** \<USERNAME\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-p** \<PASSWORD\>|**--password** \<PASSWORD\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-k** \<KEYWORD\>|**--keyword** \<KEYWORD\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-d** \<PATH\>|**--path** \<PATH\>]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**-m**|**--more**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--system**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--user**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--env**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--tasks**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--network**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--services**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--software**]  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[**--useful**]

## DESCRIPTION

Used for enumeration and privilege escalation to harden devices or understanding how an adversary obtained persistence, privilege escalation, or lateral movement within a network.

## OPTIONS

  **-H**  
  **--help**  
&nbsp;&nbsp;&nbsp; show this help message and exit.

  **-v**  
  **--version**  
&nbsp;&nbsp;&nbsp; verion number of enumerate-ng.py

  **-u \<USERNAME\>**  
  **--username \<USERNAME\>**  
&nbsp;&nbsp;&nbsp; username for checks.

  **-p \<PASSWORD\>**  
  **--password \<PASSWORD\>**  
&nbsp;&nbsp;&nbsp; user password for sudo checks (insecure).

  **-k \<KEYWORD\>**  
  **--keyword \<KEYWORD\>**  
&nbsp;&nbsp;&nbsp; keyword search.

  **-d \<PATH\>**  
  **--path \<PATH\>**  
&nbsp;&nbsp;&nbsp; path to the firmware image.

  **-m**  
  **--more**  
&nbsp;&nbsp;&nbsp; more thorough tests.

  **--system**  
&nbsp;&nbsp;&nbsp; system information.

  **--user**  
&nbsp;&nbsp;&nbsp; user & group information.

  **--env**  
&nbsp;&nbsp;&nbsp; environmental information.

  **--tasks**  
&nbsp;&nbsp;&nbsp; jobs & tasks information.

  **--network**  
&nbsp;&nbsp;&nbsp; networking information.

  **--services**  
&nbsp;&nbsp;&nbsp; services information.

  **--software**  
&nbsp;&nbsp;&nbsp; software information.

  **--useful**  
&nbsp;&nbsp;&nbsp; interesting files information.

## COPYRIGHT

  MIT License

  Copyright (c) 2025 Kyle Wickens

  Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

  The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

  THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
