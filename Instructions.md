# TLDR: Instructions on running this tool
### Preface
This SAWI project (the "tool") can be used to extract static analysis warning features from a Java project (the "target"). It is recommended to run this tool in the following order:
1. Prepare target project files: Prepare the target project and required files for subsequent steps
2. Parse Commit Data: Parse and load into database the git logs of target project
3. Feature Extraction: Obtain SA warning feature values for target project
4. Feature Selection: Perform feature selection using greedy backward elimination algorithm

### 1. Prepare target project files
* Perform `git clone` of target project 
* Generate the logs of the project's commit info (log.txt) and commit content (logCode.txt)
```
TZ=UTC git log --date=local --name-status --no-renames --no-merges --pretty="format:GitCommitStart: %H |#& %an |#& %ae |#& %ad |#& %at |#& %s |#& %b %n---------------filePathSplit---------------" > log.txt
TZ=UTC git log -p --date=local --abbrev=7 --no-renames --no-merges --pretty="format:GitDiffStart: %H | %ad" > logCode.txt
```
* Obtain values for earliest commit time and maximum revision number
```
TZ=UTC git log --date=iso-local --reverse --no-renames --no-merges
TZ=UTC git rev-list HEAD --count --no-renames --no-merges
```
* Identify the commit (revision) you wish to run the tool on, then perform `git checkout`
```
TZ=UTC git log --date=iso-local --no-renames --no-merges -n 1 --before "2021-04-01"
```
* Identify the number of remaining revisions, and thus the revision number of the commit
```
TZ=UTC git rev-list HEAD --count --no-renames --no-merges
```
* Set appropriate values for variables in `src\com\comon\Constants.java` for your system
* Build the project (or otherwise compile `*.java` source files that you wish to analyze into `*.class` class files)
* Run SpotBugs on the compiled class files, and generate XML bug report for detected bugs, saved as `spotbugs.xml`

### 2. Parse Commit Data
* Place the commit logs (`log.txt` and `logCode.txt`) in the `working/` directory
* Set up SQL database using the `working/create.sql` file
* Compile and run the LogParser program to parse the commit data of the target project and load into SQL database
```
javac -d classes -cp "src;lib/*" src/com/git/LogParser.java
java -cp "classes;lib/*" com.git.LogParser
```

### 3. Feature Extraction
* Place the SpotBugs XML bug report (`spotbugs.xml`) in the `working/` directory

* Compile and run the OverallFeatureExtraction program to extract SA warning features
```
javac -d classes -cp "src;lib/*" src/com/featureExtractionRefined/OverallFeatureExtraction.java
java -cp "classes;lib/*" com.featureExtractionRefined.OverallFeatureExtraction
```

### 4. Feature Selection