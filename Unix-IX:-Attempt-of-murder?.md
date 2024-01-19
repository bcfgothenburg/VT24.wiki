### Course: VT24 Unix applied to genomic data (SC00036)
<hr>

**In this exercise you will do a phylogenetic analysis to determine if there is
enough evidence to support an attempt of murder. The data and the whole story can be
found in this [article](http://www.ncbi.nlm.nih.gov/pubmed/12388776). You will also practice how to install some software**

***
<p align="center"><img src="https://github.com/bcfgothenburg/HT17/blob/master/tree.PNG" width="40%">

<hr>

Copy the ``rt.fa`` file from ``/home/marcela/unix/files``, this contains HIV sequences from the RT gene (reverse
transcriptase). Each sequence reflects the origin of the clone:

```
 - P = patient
 - V = victim
 - LA = Lafayette area (a suburb somewhere in the USA)
```

>**Q1. How many sequences of each clone origin do we have?**
<!-- more rt.fa | grep ">" | cut -f4 -d " " | cut -c1 |sort |uniq -c
     25 L
     13 P
      4 V
-->


The first thing we need to do is to install [Clustalw2](http://clustal.org/download/current/), a program that will help us
to align the sequences, so we can identify any differences. 

* Use ``wget`` to download installation package: ``http://clustal.org/download/current/clustalw-2.1.tar.gz``

<!--
wget http://clustal.org/download/current/clustalw-2.1.tar.gz
-->

* Uncompress the file and go into the newly uncompressed directory

<!--
tar xvzf clustalw-2.1.tar.gz
cd clustalw-2.1
-->

* Following the instruction in the README file, where usually instructions for installing the program are saved, run the following command to configure the file to do the installation (make sure to replace the installation path with wherever you downloaded the software):

```
./configure --prefix=/path_to_where_you_want_to_install_clustalw2/clustal-omega-1.2.1
```

We use ``--prefix`` here because we don't have permissions in this server to make global installations, so we are installing the program in our directory.

* Run the actual installation process:

```
make
make install
```

Have a look under the ``bin`` directory, you should see ``clustalw2`` as an executable program.

* To run ``clustalw2`` via the command line without having to type the absolute path, open your ``~/.bashrc`` with a text editor and add the following line (don´t forget to add the correct path):

```
export PATH=/home/path_to_clustalw2_installation/bin:$PATH
```

* Save the document and close it
* Run this command to execute the export command you just added:

```
source ~/.bashrc
```

Now you can run ``clustalw2``:

```
clustalw2 -help
```

There are a lot of
flags you can use to fine tune your analysis. This is quite common for most of the
bioinformatics tools. For this exercise you can run the program using only the
``-INFILE`` flag. 

Once you have run the tool, you will get an alignment file: ``rt.aln``. Have a look at the file. 

>**Q2. What can you conclude from this result?**

To make this easier let's look at the data in a more graphic way. In this case, we will use [``figtree``](http://tree.bio.ed.ac.uk/software/figtree/). 
* Download the compiled binaries using ``wget``  on ``https://github.com/rambaut/figtree/releases/download/v1.4.4/FigTree_v1.4.4.tgz``. 
* Uncompress the file and go into the newly uncompressed directory. 
* Check how to install the program by looking at the ``README`` file. As you may noticed, we do not need to do any compilation, the executable is already available and _almost_ ready to use. Following the instructions of the ``README`` file, we just need to __execute the "figtree" shell script__. 
* Go to the ``bin`` directory, there is a file called ``figtree``. As first glance we may think this is the program to be used. 
* Make it executable, using ``chmod``
* Run it by typing:

```
./figtree
```

You will get an access error for the ``lib/figtree.jar``. To understand this error, display the content of ``figtree``. 

Indeed, it is a script but it is not the actual program. 

>**Q3. What is this script for? where is the ``figtree`` executable?**

Once you have located the executable, run the program with the following code:

```
java -jar [location_to_the_program] &
```

_Note: remember to make it executable (chmod)_

To make this program available wherever you are, let's create an ``alias``. 
* Open your ``.bashrc``
* Type: ``alias run_figtree='java -jar /home/path_to_the_jar_file/figtree.jar &'``
* Save the file
* Source the file: ``source .bashrc``

Now you can type ``run_figtree`` and the application will automatically open.

<!--
wget https://github.com/rambaut/figtree/releases/download/v1.4.4/FigTree_v1.4.4.tgz
tar xvzf FigTree_v1.4.4.tgz
-->


Back to the practical, within ``figree`` open the dendogram: ``rt.dnd``. Now you have a phylogenetic representation of the analyzed samples (how they are related genetically). 

>**Q4. What can you conclude from this phylogenetic tree?**

It is still a little difficult to interpret due to the sample names. Modify the name of the sequences in the original file (``rt.fa``), from:

```
>gi|24209939|gb|AY156734.1| HIV-1 clone P1.BCM.RT from USA reverse transcriptase (pol) gene, partial cds
```
to:

```
>P1.BCM.RT
```

<!--
 more rt.fa | sed 's/>.*clone />/' | sed 's/ .*//' > rt.ren.fa
-->

Save the modified sequences into a file and run again ``clustalw2``. Open the corresponding dendogram in ``FigTree``.

>**Q5. Is there any evidence that the defendant was guilty?**


***
### Home: [Unix applied to genomic data](https://github.com/bcfgothenburg/VT24/wiki/Unix-applied-to-genomic-data) 
***

_Developed by Marcela Dávila, 2018._
_Modified by Marcela Dávila, 2021._