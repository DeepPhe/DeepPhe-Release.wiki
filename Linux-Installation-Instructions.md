# Install Java 1.8 if it is not already installed

1.  Determine the installed Java versions
```markdown
sudo update-alternatives --config java
```

2.  Press Enter (to keep the current system selection and not break anything for other users)

3.  If you see java-1.8.0-openjdk.x86_64 or any other java-1.8 variant listed, continue to the Installing Neo4j section.

4.  Since Java 1.8 isn't installed, install it:
```markdown
sudo apt-get update
sudo apt-get install openjdk-8-jdk
```  
Here we provide install instructions for Debian/Ubuntu systems, but if your system is different, install it they way you normally would.  DeepPhe does not require Debian/Ubuntu.

5.  We will come back to this later.  It's only important now that you see Java 1.8 listed when you execute the command:
```markdown
sudo update-alternatives --config java
```
Again, press enter to keep the current settings.

# Installing Neo4j

1. Download [neo4j-community-3.5.12-unix.tar.gz](https://github.com/DeepPhe/DeepPhe-Dist/releases/download/main/neo4j-community-3.5.12-unix.tar.gz)

```markdown
wget https://github.com/DeepPhe/DeepPhe-Dist/releases/download/main/neo4j-community-3.5.12-unix.tar.gz
```

2. Extract to a directory (e.g., /opt)
```markdown

tar xvf neo4j-community-3.5.12-unix.tar.gz -C /opt
```

The above command will extract the neo4j software to the /opt/neo4j-community-3.5.12.  **Important**: Whichever directory you choose, you will need to remember in order to set your NEO4J_HOME later.

3. Change to the bin directory of Neo4j
```markdown
cd /opt/neo4j-community-3.5.12/bin
```

4. Set the initial Neo4j password to "neo4jpass"

```markdown
./neo4j-admin set-initial-password neo4jpass
```

# Download the DeepPhe-Release

1. Download the latest release source code: 
```markdown
wget https://github.com/DeepPhe/DeepPhe-Release/archive/refs/tags/xn0.4.1.tar.gz
```

2.  Extract to a directory (e.g., /opt)
```markdown
tar xvf xn0.4.1.tar.gz -C /opt
```

3. 


# Prepare DeepPhe Example Files

1. Download Example Files
```markdown
cd ~
wget https://github.com/DeepPhe/dphe-examples/archive/refs/tags/v20210827.tar.gz
```

2. Extract Example Files to a directory where you can keep documents, e.g., your home directory
```markdown
cd ~
mkdir docs
tar xvf v20210827.tar.gz -C docs
```

3. Rename the example file folder something nice
```markdown
mv ~/docs/dphe-examples-20210827 ~/docs/dphe-examples
```

# Run DeepPhe for the first time

1. Determine the installation directory of Java 1.8
```markdown
sudo update-alternatives --config java
```
Press enter to not make any changes.

2. Copy the path to the Java 1.8 installation, ignoring the /jre/bin/java suffix.  This is your JAVA_HOME.

For Example:
* Wrong: ~~/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.322.b06-1.el7_9.x86_64/jre/bin/java~~

* Right: /usr/lib/jvm/java-1.8.0-openjdk-1.8.0.322.b06-1.el7_9.x86_64 


1. In the DeepPhe scripts folder, create a file named installer.conf that specifies your NEO4J_HOME and JAVA_HOME location by running the following command, replacing path_to_neo4j_home and path_to_java_home with their respective locations.  
printf 'NEO4J_HOME=path_to_neo4j_home\nJAVA_HOME=path_to_java_home\n' > installer.conf

On my machine, I issue the following commands:
```markdown
cd /opt/DeepPhe-Release-xn0.4.1/scripts
printf 'NEO4J_HOME=/opt/neo4j-community-3.5.12\nJAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.322.b06-1.el7_9.x86_64\n' > installer.conf
```

Make sure to change the string /opt/neo4j-community-3.5.12 to point to your installation directory.  You will only ever need to run the above command once.
 
2. verify the file looks correct.  On my machine, the file looks as follows:
```
NEO4J_HOME=/opt/neo4j-community-3.5.12
JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.322.b06-1.el7_9.x86_64
```

2. Run DeepPhe!
```markdown
./run.sh ~docs/dphe-examples
```
