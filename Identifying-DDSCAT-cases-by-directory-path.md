Each individual experiment is executed by running the ddscat.x executable from a directory that includes 3 input files: ddscat.par, ior_266K.dat, and shape.dat.  Since these filenames are common to each run, each unique experiment is identified by the directory path it is stored under. The directory structure is of the form:

aggregate/[adg]???/[scl|blr|rpl|cmb]/[adg]???/01_00??_???/ddscat07/???GHz/

The first branch after "aggregate", i.e. [adg]???, "a" means nano-, "d" for micro-, and "g" for milli-meter; they are follow by 3-digit numbers.  This directory branch provides bins for sphere volume equivalent diameter of the particle.

The next branch is either "scl" for scaling, "blr" for blurring, "rpl" for replicating, and "cmb" for combination.  This tells how the particle is formed from the original Snowfake simulation result.  The nominal Snowfake lattice spacing is 1 micron.  So, in order to do DDSCAT calculation for different spectral ranges, something has to be done.  Scaling simply scales the lattice spacing; the number of ice elements is not affected.  Blurring "blurs" the resolution similar to blurring an image by taking average of neighboring pixels.  Blurring changes the number of ice elements and modifies the particle's morphology.  Replicating replicate each ice elements into multiple smaller ice elements.  This will change the number of ice elements but does not modify particle morphology.  Then there is combination.  For example, for producing something suitable for the TRMM + CloudSat frequencies, I have to first "blur" from 1 micron to 3, then scale to 50-micron, in order to have particles in the right size range for DDSCAT calculation for all the frequencies involved.

The next branch is the inter-dipole distance; "a", "d" and "g" have same meaning as the above.

The next branch gives the identity of the aggregate: 01 means that the aggregate uses only 1 habit (i.e. pristine particles from one single Snowfake experiment).  The four-digit number following that is a unique "aggregation experiment" number.  Then the trailing 3-digit number tells us how many component particles there are in the aggregate.

Under the "aggregate identity" directory you should find a "geom_param.dat" file, which contains the geometric parameters of the particle.  There is also a ddscat07 directory that contains a "shape.dat" file and several directories with "GHz" in their names.  In each of the frequency directory, you have all the files you need to run DDSCAT.  In other words, you'll change directory to the frequency directory, with DDSCAT executable in your path, and run DDSCAT there.  DDSCAT output should be generated in the same directory as well.

The following list provides correspondence between pristine "habits" and aggregation experiments.  The numbers in the "Habit" column refer to the particles depicted in corresponding figure numbers in GG09:\
Habit Aggregation Experiments (UNIX-type wild card)\
13 01_000[5-9]_???, 01_002[5-9]_???, 01_006?_???\
14 01_001[0-4]_???, 01_003[0-4]_???, 01_007?_???\
04 01_000[0-4]_???\
16 01_001[5-9]_???, 01_003[5-9]_???, 01_008?_???\
29 01_002[0-4]_???\
19 01_004[0-4]_???, 01_009?_???\
44 01_004[5-9]_???, 01_011?_???\
46 01_005[5-9]_???, 01_012?_???\
43 01_005[0-4]_???, 01_010?_???
