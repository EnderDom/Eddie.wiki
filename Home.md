Welcome to the Eddie wiki!

# Introduction
Eddie is my (@author Dominic Wood) personal toolkit for manipulating biological data

# Overview
If you are reading this then I have made this package public, probably as part of my thesis.

Eddie is basically just a script and database manager for transcriptome data, which can run a number of different tasks. It should be relatively simple to add new scripts by extending the 'Task'/'TaskXT' classes.

Useful classes that you could cherry-pick might be the ACEFileParser, which once you strip out some of the dependencies from the rest of the package could be a useful tool to parse ACE files. It uses an Iterator method as SAMTools does so you can bypass memory issues by just dealing with the contigs one at a time. As of this message there was no tools for parse ACE files in biojava, have for almost all other things you will probably find that toolkit far more useful. In general this toolkit is primarily designed with only my on use in mind but feel free to take bits if you wish, same licence as biojava, LGPL v2.

Examples:
- [Basic Examples](https://github.com/EnderDom/Eddie/wiki/Basic-Examples)
- [Database Examples](https://github.com/EnderDom/Eddie/wiki/Database-examples)