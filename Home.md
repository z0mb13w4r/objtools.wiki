Welcome to the objtools wiki!

These tools were originally designed as part of a research project on industrial control systems (ICSs) and the Internet of Things (IoT). A drop-in replacement for readelf, objcopy, and objdump that utilises the Capstone disassembly framework. The project then grew into a collection of tools for malware and binary analysis supporting x86, ARM, ARM Thumb, AARCH64, MIPS and RISC-V architectures.

This suite of tools was inspired by a problem I encountered while comparing two subtly different executables that were compiled from the same source code. Also, having binaries built with different cross-compilers raises the question of which flavour of readelf or objdump to use? After I reached 12 and started thinking about a simple solution that could be automated and didn't require a $ 7,000-a-year software license.

**convert-ng** is a Swiss Army Knife for manipulating data in complex ways using operations, xor, addition, subtraction, logical shifts and rotations, base32, base58, base64, base85 and Vigenere cypher. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/convert%E2%80%90ng)

**detect-ng** is a tool for file and compiler identification supporting signature-based and heuristic analysis. [README...](https://github.com/z0mb13w4r/objtools/wiki/detect%E2%80%90ng)

**enumerate-ng.py** is a script inspired by rebootuser’s LinEnum for enumeration and privilege escalation, and enhanced to be used with both devices and firmware images. This information is useful for hardening devices or for understanding how an adversary obtained persistence, privilege escalation, or lateral movement. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/enumerate%E2%80%90ng)

**objcopy-ng** copies the contents of an object file to another using the GNU BFD Library to read and write the object files. It can write the destination object file in a format different from the source object files.

**objdump-ng** displays information about one or more object files. This information is useful to malware researchers and binary analysis, as this utility is lightweight compared to many commercial applications (x86, ARM, AARCH64, MIPS and RISC-V). [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/objdump%E2%80%90ng)

**objdwarf-ng** displays the dwarf information about one or more ELF format object files in standard and enhanced formats. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/objdwarf%E2%80%90ng)

**objhash-ng** generates hashes of ELF-format object files for malware detection and digital forensics. The utility supports fuzz-hashing and context-triggered piecewise hashing. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/objhash%E2%80%90ng)

**readelf-ng** displays information about one or more ELF format object files. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/readelf%E2%80%90ng)

**readpe-ng** displays information about one or more PE format object files. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/readpe%E2%80%90ng)

**yara-rules-ng** is a bash script that was inspired by the REMnux yara-rules script. This script can be used to scan against a collection of open-source YARA rules, including Yara-Rules, Yara-Forge and my collection of YARA rules. [READ MORE...](https://github.com/z0mb13w4r/objtools/wiki/yara%E2%80%90rules%E2%80%90ng)
