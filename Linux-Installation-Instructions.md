# Install Java 1.8 if it is not already installed

1.  Determine the installed Java versions
```markdown
sudo update-alternatives --config java
```

# Installing Neo4j

1. Download [neo4j-community-3.5.12-unix.tar.gz](https://github.com/DeepPhe/DeepPhe-Dist/releases/download/main/neo4j-community-3.5.12-unix.tar.gz)

```markdown
wget https://github.com/DeepPhe/DeepPhe-Dist/releases/download/main/neo4j-community-3.5.12-unix.tar.gz
```

2. Extract to a directory (e.g., /opt)
```markdown

tar xvf neo4j-community-3.5.12-unix.tar.gz -C /opt
```

The above command will extract the neo4j software to the /opt/neo4j-community-3.5.12.  Whichever directory you choose, you will need to remember in order to set your NEO4J_HOME later. 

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

Run DeepPhe for the first time

1. In the DeepPhe scrips folder, create a file named installer.conf that specifies your NEO4J_HOME location
```markdown
cd /opt/DeepPhe-Release-xn0.4.1/scripts
printf 'NEO4J_HOME=/opt/neo4j-community-3.5.12\n\n' > installer.conf
```

