This repo is not afficiliated with the developers of jsch in any way, it is simply a copy of the source code for the jsch project, organised as one commit per release. Please visit the official website at http://www.jcraft.com/jsch/ for documentation, new releases, etc.


# Ingest script

This script is designed to be called with a folder containing folders of extracted jsch releases. It will automatically add a new commit to a repo folder, using the modification timestamp on the files in the .zip to work out a sensible timestamp for the commit.

```bash
#!/bin/bash

# In this folder should be subfolders like "jsch-1.2.3"
ARCHIVE_FOLDER=/tmp/archives

# A git repo we're to add the releases to
REPO_FOLDER=~/Code/jsch

for dir in $(find . -mindepth 1 -maxdepth 1 -type d | sort -V)
do
	cd $ARCHIVE_FOLDER
	echo "Process $dir"
	VERSION=$(basename $dir | cut -d '-' -f2)

	# Figure out a commit time based on the newest file
	UNIXTIME=$(find $dir -type f -printf '%T@\n' | sort -n | tail -1)
	DATE=$(date --date="@$UNIXTIME")

	cd $dir
	rsync -avzr --partial --delete * $REPO_FOLDER
	
	cd $REPO_FOLDER
	git add -A
	git commit -am "v$VERSION" --author "Atsuhiko Yamanaka <atsuhiko.yamanaka@gmail.com>" --date "$DATE"
done
```