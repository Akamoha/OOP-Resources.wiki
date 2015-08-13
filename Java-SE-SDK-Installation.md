1. Download Java SE SDK Web Profile from http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html; You have to accept the Oracle license agreement.
2. The file "jdk-8u51-linux-x64.tar.gz" is downloaded to your downloads location, typically ~/Downloads/ directory. (If you are using a 32-bit OS, choose the 32-bit version of JDK)
3. Right click on the zip file and select extract here option. A new sub-directory named 'jdk1.8.0_51' shall be created in ~/Downloads/ directory.
4. Open command terminal and login as root using the command `sudo su`. You need to provide the administrator's password to login as superuser.
5. Move the 'jdk1.8.0_51' directory to a system location.   
    `mkdir /usr/local/java`  
    `mv jdk1.8.0_51 /usr/local/java/`
6. Create system-wide links to common Java commands   
    `update-alternatives --install "/usr/bin/java" "java" "/usr/local/java/jdk1.8.0_51/bin/java" 1`   
    `update-alternatives --set java /usr/local/java/jdk1.8.0_51/bin/java`   
    `update-alternatives --install "/usr/bin/javac" "javac" "/usr/local/java/jdk1.8.0_51/bin/javac" 1`      
    `update-alternatives --set javac /usr/local/java/jdk1.8.0_51/bin/javac`   
    `update-alternatives --install "/usr/bin/javaws" "javaws" "/usr/local/java/jdk1.8.0_51/bin/javaws" 1`   
    `update-alternatives --set javaws /usr/local/java/jdk1.8.0_51/bin/javaws`   
7. Give up administrator's privileges.   
     `exit`
8. Open your profile settings file.   
     `cd ~`   
      `gedit .profile`
9. At the end of the '.profile' file create a few blank lines and copy-paste the following lines   
     `JAVA_HOME=/usr/local/java/jdk1.8.0_51`   
      `JRE_HOME=$JAVA_HOME/jre`   
      `PATH=$PATH:$JAVA_HOME/bin:$JRE_HOME/bin`   
      `export JAVA_HOME`   
      `export JRE_HOME`   
      `export PATH`   
10. Save and close the '.profile' file.
11. In the terminal, type `. .profile` to reload your bash shell profile.
12. Check the java version with `java -version` command. You should see version printed on terminal.   
     `Java(TM) SE Runtime Environment (build 1.8.0_51-b16)`   
     `Java HotSpot(TM) 64-Bit Server VM (build 25.51-b03, mixed mode)`
13. Now you are ready to develop Java programs using Java SE 7 development kit.
14. There are a whole bunch of useful development tools in the '/usr/local/java/jdk1.8.0_51/bin' folder. You can make these tools available to yourself by logging in as administrator and completing the instructions given in step#6 for each of the required tools. 