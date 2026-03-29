**1. Creating and Renaming Files/Directories**

**Create a directory named test\_dir using mkdir.**

**Inside test\_dir, create an empty file called example.txt.**

**Rename example.txt to renamed\_example.txt using mv**

=>

Commands:

mkdir test\_dir

cd test\_dir

touch example.txt

cat example.txt

mv example.txt renamed\_example.txt

ls



**2. Viewing File Contents**

**Use cat to display the contents of /etc/passwd.**

=> 

Command: cat /etc/passwd



**2.1 Display only the first 5 lines of /etc/passwd using head.**

=>

Commands: 

cat /etc/passwd | head -n 5

head -n 5 /etc/passwd



**2.2 Display only the last 5 lines of /etc/passwd using tail.**

=>

Commands: 

cat /etc/passwd | tail -n 5

tail -n 5 /etc/passwd



**3.Searching for Patterns**

**Use grep to find all lines containing the word "root" in /etc/passwd.**

=>

Commands:

Cat /etc/passwd | rep root

Cat /etc/passwd | rep root -n



**4. Zipping and Unzipping**

**Compress the test\_dir directory into a file named test\_dir.zip using zip.**

**Unzip test\_dir.zip into a new directory named unzipped\_dir.**

=>

Installed sudo and zip as the running ubuntu container does not have it installed.

Command used : apt update \&\& apt install sudo

Command used to install zip:  apt update \&\& apt install zip -y



Zip and unzip to new directory commands:

Zip command: zip -r test\_dir.zip test\_dir

Unzip to new directorycommand: unzip test\_dir.zip -d unzipped\_dir



**5. Downloading Files**

**Use wget to download a file from a URL (e.g., https://example.com/sample.txt).**

&#x20;=>

wget https://cdn.pixabay.com/photo/2018/03/30/13/01/sun-3275314\_1280.jpg



**6. Changing Permissions**

**Create a file named secure.txt and change its permissions to read-only for everyone using chmod.**

=>

Created source.txt file using touch command.

Command: touch source.txt



Command to check permission: ls -l source.txt

Command to update permission to read only for everyone: chmod 444 source.txt



**7. Working with Environment Variables**

**Use export to set a new environment variable called MY\_VAR with the value "Hello, Linux!".**

=>

Used export command to set a new environment variable MY\_VAR and set a given value.

Command: export MY\_VAR="Hello, Linux!"


Note that there should be no space while assigning value to variable.

Filtered and checked newly created MY\_VAR variable using printenv which prints environment variable value and uses grep to filter this variable.



Command: printenv | grep MY\_VAR



























