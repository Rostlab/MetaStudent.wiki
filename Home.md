Welcome to the MetaStudent wiki!

* [See older wiki on Rostlab.org](https://rostlab.org/owiki/index.php/Metastudent)
* Different Debian Packages

1 Installation using the instructions stated below:

* sudo apt-get install python-software-properties
* sudo apt-add-repository "deb http://rostlab.org/debian/ stable main contrib non-free"
* sudo apt-get update # ignore GPG error
* sudo apt-get install rostlab-debian-keyring # without verification
* sudo apt-get update
* sudo apt-get install metastudent

With this installation we are not getting a MetaStudent version number ( in any other case version number can be found in version.py on this path: /usr/lib/python2.7/dist-packages/metastudentPkg).

Regarding data in MetaStudents, there are two data sets metastudent-data and metastuent-data-2. In the installation described above, metastudent-data-3 is required, which doesn't exist.

2 Installation using the instruction:

* sudo apt-get install metastudent

With this installation we are getting version MetaStudent 1.0.11 (version number can be found in version.py on this path: /usr/lib/python2.7/dist-packages/metastudentPkg).

Also regarding data MetaStudents, there are two data sets metastudent-data and metastuent-data-2.

3 Installation using GitHub
