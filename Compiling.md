## How to compile
Since the original repo didn't say how to compile i decided to try and figure it out, after what like forever, i figured it out! 

### Requirements:
 - Maven
 - Java 11

### Step 1: Clone the repo:
```bash
https://github.com/kokofixcomputers/MusicBot
```
### Step 2: Make your desired changes:
Make changes in the folder `src/main/java/com/jagrosh/jmusicbot`
### Step 3: Compile it:
```
mvn --batch-mode --update-snapshots verify
```
### Step 4: find the compiled .jar file in `target/JMusicBot-Snapshot-All.jar`
if you try to run the JMusicBot-Snapshot.jar file, it will fail.

if you want to change the version to prevent it from dming you every time, go into pom.xml and change this line: <version>Snapshot</version> to the version you want to change to then recompile :)