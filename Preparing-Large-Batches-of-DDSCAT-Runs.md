DDSCAT runs are often performed on large sets of cases, on the order of tens of thousands.  This requires several steps to prepare multiple PBS jobs with hundreds of runs in each job. Template helper scripts are found under **/discover/nobackup/bvanaart/snowfake-dev/ddScripts**

**1\. Get Input Data**

**Method A:** If given a tarball of input data (directories holding ddscat.par, shape.dat, ior_266K.dat), put the data sets into a new directory to make them easier to work with. Combining them with past runs will make them harder to separate later.

```
mkdir ddHabit29
cd ddHabit29
tar xzvf /discover/nobackup/projects/snow/Scattering/Snowfake/data/gsf_to_target/output/Habit29_input.tgz

```

**Method B:**  Alternatively, you may be given a set of experiment ID numbers, such as 01_002[0-4]_??? (corresponds to Habit 29), which specifies which data directories to extract from the "snow archive". In this case you could first create a list of directories with "find" and use that to create the tarball:

```
cd /discover/nobackup/projects/snow/Scattering/Snowfake/data/gsf_to_target/output     (aka, "snow archive")
find ./aggregate/[dg]???/cmb/d050/01_002[0-4]_??? -name 019GHz > $NOBACKUP/ddHabit29/019GHz_Dirs.txt

```

-Create the rest of the *_Dirs.txt files from 019GHz_Dirs.txt, by using these awk commands:

```
awk '{sub(/019GHz/,"024GHz");print}' < 019GHz_Dirs.txt > 024GHz_Dirs.txt
awk '{sub(/019GHz/,"036GHz");print}' < 019GHz_Dirs.txt > 036GHz_Dirs.txt
awk '{sub(/019GHz/,"089GHz");print}' < 019GHz_Dirs.txt > 089GHz_Dirs.txt
awk '{sub(/019GHz/,"094GHz");print}' < 019GHz_Dirs.txt > 094GHz_Dirs.txt
awk '{sub(/019GHz/,"150GHz");print}' < 019GHz_Dirs.txt > 150GHz_Dirs.txt
awk '{sub(/019GHz/,"166GHz");print}' < 019GHz_Dirs.txt > 166GHz_Dirs.txt
awk '{sub(/019GHz/,"176GHz");print}' < 019GHz_Dirs.txt > 176GHz_Dirs.txt
awk '{sub(/019GHz/,"180GHz");print}' < 019GHz_Dirs.txt > 180GHz_Dirs.txt
awk '{sub(/019GHz/,"186GHz");print}' < 019GHz_Dirs.txt > 186GHz_Dirs.txt
awk '{sub(/019GHz/,"190GHz");print}' < 019GHz_Dirs.txt > 190GHz_Dirs.txt
awk '{sub(/019GHz/,"shape.dat");print}' < 019GHz_Dirs.txt > shapeDirs.txt

```

Then create the tarballs of input data with these commands (issued from "snow" dir above):

```
tar czvf $NOBACKUP/ddHabit29/Habit29inputFiles.tgz -T $NOBACKUP/ddHabit29/Habit29_Dirs.txt --exclude='*table*' --exclude='w000r000*'
```

```
tar czhvf $NOBACKUP/ddHabit29/Habit29shapeFiles.tgz -T $NOBACKUP/ddHabit29/H29shape_Dirs.txt
```

--make sure you add the tar "h" option to follow links and copy the actual shape.dat files into the tarball

Next, go to the run directory and untar the input files:

```
cd $NOBACKUP/ddHabit29
tar xzvf Habit29inputFiles.tgz
tar xzvf Habit29shapeFiles.tgz

```

**2\. Create Directory Lists**

**If you used Method A above:\
**

Use a Python helper script **listDDscatDirs.py** from the **ddScripts** directory to locate and list all the directories that have a ddscat.par input file. Each of these directories has its own input data and DDSCAT will be require a separate run for each directory found. The script must be copied to the newly created directory and then modified to change the "parentDir" and "pathTuple" appropriate to the current data set. For example:

```
parentDir = '/discover/nobackup/bvanaart/snowfake-dev/ddHabit29/aggregate/'
...
pathTuple = ddscatFile.partition("/aggregate/")

```

It's a good idea to break the complete list into smaller chunks (allowing you to do several runs simultaneously) by creating different lists for different size groups or frequency groups (dxxx, g001, 190GHz, etc), so you may want to use the "subCollectionCode" and "subCollectionNum2" parameters to grab an appropriate-size subset (maybe 500 or so).

```
if subCollectionCode == 'g001':
...
if (subCollectionNum2 == '190GHz'):
```

Output files should use the naming convention: <runID>_Dirs.txt, so use a command like:

```
./listDDscatDirs.py > 190GHz_Dirs.txt

```

**If you used Method B above:**

Then you already have the Directory lists, but they use a relative path, beginning with ./aggregate/...   You must edit each of these directory lists to make them use absolute paths, such as /discover/nobackup/ddHabit29/aggregate/...

**3\. Create Count-Index Files**

Our scripting system requires a separate index file for each of the above directory lists. This file will simply hold the current line # of the corresponding list. This makes it easy to restart a batch job at the same point in the run if the job times-out, or aborts unexpectedly. To create these files use the <runID> of each directory list to create a **currentLine<runID>** file, for example:

```
echo 1 > currentLine190GHz

```

**4\. Setup Run Scripts\
**

For each of the directory lists just created (i.e., 190GHz_Dirs.txt), you must create a script using that runID (i.e., 190GHz). Start from the example **ddscatRunID.csh** or **ddAutoSetDims4Numrich-SP3.csh** and create a customized file called something like **ddRun190GHz.csh**. This script will read from both the <runID>_Dirs.txt file and the index file, currentLine<runID>.  Normally, you only need to modify the #SBATCH lines at the top and this section a bit below:

```
# Must set a unique runID for each batch job. Use the currentLine* file to keep
# track of which ddscat path is currently being run from the list in *_Dirs.txt
set runID=190GHz
set currentLineFile=currentLine$runID
set dirList=${runID}_Dirs.txt
# scriptDir must point to directory where this script resides
set scriptDir=/discover/nobackup/bvanaart/snowfake-dev/dd6156Habit29
set ddScripts=/discover/nobackup/bvanaart/snowfake-dev/ddScripts

```

* Ensure the helper scripts **setNewDims.py** and **setNewDims2.py** are in the directory defined by the line: set ddScripts=<path>

**5\. Fix Softlinks in Each Directory**

Most of the time, the softlink ior_266K.dat will be invalid. Correct this by putting a valid ior_266K.dat file in the current run script directory, and use this command to overwrite existing links:

```
find . -name ior_266K.dat -exec ln -s -f ../../../../../../../ior_266K.dat {} \;

```

* Issue this command from the ./aggregate directory to ensure you do not overwrite the actual ior_266K.dat file.

**6\. Update ddscat.par files from 7.1 to 7.2 format (if required)**

Most of the snow archive is populated with ddscat.par files that were created in DDSCAT 7.1 format. Unless you're running that older version, use the script **updateDDscatPar4ddscat721.py** in the ddScript/ directory to check the files and update them if necessary. You may run this python script right where it is, and it will prompt you to enter the path of the Parent directory to search:

```
./updateDDscatPar4ddscat721.py
--------------------------------------------------------------
  This routine will find and modify ddscat.par files to make
  them compatible with DDSCAT 7.2.1+
--------------------------------------------------------------
Please enter the path of the Parent directory to search: /discover/nobackup/bvanaart/ddHabit29

```

**7\. Submit the run to SLURM:**

```
sbatch ddRun190GHz.csh

```