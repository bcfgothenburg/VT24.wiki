_Course: VT24 Bioinformatics 1 (SC00037)_
<hr>

**The aim of these exercises is to introduce you to:**

1. The frequently used **NCBI** system for accessing molecular biology information

2. The **UCSC Genome Browser**, a web-based system for accessing genome information and other molecular biology data

3. **Ensembl** and their retrieval engine BioMart

<hr>
<p align="center">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/ncbi.jpg" width="20%">&nbsp;&nbsp;
<img src="https://github.com/bcfgothenburg/VT18/blob/master/ucsc.PNG" width="40%">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/ensembl.PNG" width="20%">

<hr>

   
Here we will examine the **blood coagulation Factor IX**, which is associated with the bleeding disease: _Hemophilia B_.

# NCBI

## Global search

Go to  [NCBI](http://www.ncbi.nlm.nih.gov/) . You will see all the different databases listed on your left.

Enter ``Factor IX`` and see how many hits you get in the different datasets.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q1_2024.png" width="100%">

-->

>Q1. What would happen if instead of searching for Factor IX you search F9?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>


<img src="ncbi_q1-2_2024.png" width="100%">

-->


From the ``Gene`` section (database), locate the gene that codes for the human ``Factor IX``  and display the record. Scroll down and see what information you can find about this gene. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
<img src="ncbi_info_1_2023.png" width="80%">
<hr>
<img src="ncbi_info_2_2023.png" width="80%">
-->

>Q2. How many different names (aliases) do you find for this gene?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q4_2022.png" width="100%">

```
6 (FIX; P19; PTC; HEMB; THPH8; F9 p22)
```

-->


>Q3. In what tissue is this gene the most expressed? (under ``Expression``, select ``RNA from 20 human tissues``)

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q2_2022.png" width="80%">

```
Liver
```

-->


>Q4. What medical conditions have been associated with this gene? (Look under ``Phenotypes``)

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q5_2022.png" width="100%">

```
3 conditions so far
```

-->


>Q5. How many orthologues genes can you find? (Look under ``General gene information``)

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q3_2024.png" width="100%">
<hr>
<img src="taxon_2022.png" width="70%">

```
290 within vertebrates - 2022
376 within vertebrates - 2023
379 -2024
```

-->


>Q6. How many different isoforms are there of this gene? (Look under ``NCBI Reference Sequences (RefSeq)``)


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q6.png" width="100%">

```
Two, one is shorter than the other
```

-->

Let's have a look at isoform 1. Click on ``NP_000124.1``

>Q7. How many amino acids are there in this isoform 1?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q7_2022.png" width="100%">

```
461
```

-->

Click on ``Graphics``. Now you will see the features of the protein and not the gene!

>Q8. Why do you think one part of the protein is called ``heavy chain`` and the other ``light chain``?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q8_1_2022.png" width="100%">
<hr>
<img src="ncbi_q8_2_2022.png" width="100%">

```
Due to the size of each part respectively, the heavy chain is 235aa and the light chain is 145aa.
```

-->

## 3D structure database

Go back to the ``Gene`` report.

Under the ``NCBI Reference Sequences (RefSeq)`` section follow the link to UniProtKB/Swiss-Prot ID ``P00740``. 
Scroll down and scan what information you can get here. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="uniprot_info_2023.png" width="100%">

-->

Under ``Subcellular location``:

>Q9. Where can F9 be found, according to the ``GO Annotation``? See under the ``subcellular location`` section


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="subcellular_location_2023.png" width="100%">

-->

Posttranslational modifications (PTMs) are covalent processing events that change the properties of a protein by proteolytic cleavage and adding a modifying group, such as acetyl, phosphoryl, glycosyl and methyl, to one or more amino acids. 

Under ``PTM``:

>Q10. What is a ``propeptide``? How many glycosilated residues does F9 have? See under the ``PTM/Processing`` section


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

``` 
Propeptide: part of a protein that is cleaved during maturation or activation 

8 glycosylations
```

<img src="ptms_2023.png" width="100%">

-->



Under ``Structure``. Locate the 3D structure with the entry ID ``1RFN`` and follow any of the external database links. This will open one of the portals for the ``PDB`` database. 

This structure was elucidated via X-ray diffraction using a solution that besides containing ``F9``, contained three ligands.


>Q11. What are those ligands?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q9_1_2023.png" width="100%">
<hr>
<img src="ncbi_pdb_2022.png" width="100%">

```
Calcium Ion, P-Amino Benzamidine, Tertiary-Butyl Alcohol
```

-->

>Q12. What are the weights of the two different chains? (Look under ``Structure analysis``)

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q10_2022.png" width="60%">

```
Heavy Chain A is 26.19 KDa
Light Chain B is 6.26 KDa
```

-->

## OMIM database

Information about diseases associated with this gene can be found at the OMIM (Mendelian Inheritance in Man (OMIM) database. 

Go back to the the Gene report and click ``OMIM`` under ``Related information``. 

Click on the entry ``300746 - Coagulation factor IX; F9``.

There is a lot of information related to this specific gene.

>Q13. What is the mode of inheritance for Hemophilia B?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q11_1.png" width="100%">
<hr>
<img src="NCBI_imgs/ncbi_q11_2.png" width="100%">

```
X linked recessive
```

-->


Under ``Allelic Variants`` there is a list of mutations that are linked to disease. 
One of the allelic variants is called ``SEATTLE-2`` and causes severe hemophilia B.

>Q14. What is the difference between this variant and the normal gene? What is the effect on the protein with this change in the gene?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="NCBI_imgs/ncbi_q12.png" width="100%">

```
In the variant SEATTLE-2 there is a deletion of a single adenine nucleotide in exon 5.

The result is a frameshift that converts an aspartic acid at 
position 85 in the protein to a valine and the formation of a 
stop signal at position 86.
```

-->

## Query retrieval

In this section you will try some queries with the NCBI search tool to understand the 
difference in the syntax as well as learn how to perform advanced searches to retrieve 
specific data. 

To begin with, we will use the ``human MLH1 gene``, implicated in colon cancer, to illustrate some principles.

### Boolean operators

Go to the ``Nucleotide Database``, perform a search for the following terms and make note of the number of hits you get. 

| Term                      |  Counts   |
| ------------------------- | ---------:|
| MLH1 AND cancer AND human |           |
| MLH1 AND cancer OR human  |           |
| MLH1 AND (cancer OR human)|           |
| MLH1 AND cancer NOT human |           |

>Q15. Why do you get different number of hits? Draw a Venn diagram for each term that illustrate what is included in the different searches

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

|            Term            | 2022     | 2023     | 2024     |
|----------------------------|----------|----------|---------:|
| MLH1 AND cancer AND human  | 637      | 837      | 789      |
| MLH1 AND cancer OR human   | 51832378 | 54883150 | 56811680 |
| MLH1 AND (cancer OR human) | 2006     | 2415     | 2650     | 
| MLH1 AND cancer NOT human  | 1131     | 1306     | 1575     |

<img src="venn_2022.png" width="100%">


-->

Go back and search ``"MLH1 cancer human"``. Did you get any hits? Try without the ``“ ”``. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
  
<img src="quotes_2022.png" width="100%">
<hr>
<img src="without_quotes_2024.png" width="100%">
-->


To the right you can see the ``Search details`` (i.e how the search engine interpreted your question 
in the form of a boolean expression). 
You can change the settings in this box and see how the counts change. 
For instance, remove: ``OR human[All Fields]``, and then add ``AND colon[Title]``

>Q16. How does the count change with these two settings?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q14_10_2022.png" width="100%">
<hr>
<img src="ncbi_q14_11_2022.png" width="100%">

```
We are now limiting "Human" to only organism, 
if the word "Human" is in the title or somewhere else it won't be counted. 
And we are only retrieving sequences that have "colon" in the title
```

-->

### Advanced Search Builder

As you saw above you can be more specific and specify in what fields to search for a term.

Click on ``Advanced`` under the search box.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_advanced_search_2022.png" width="100%">


-->



>Q17. How many records do you retrieve when searching for sequences where MLH1 is found in the title of the 
record and where the sequence is from human.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q15_2023.png" width="100%">

```
MLH1[Title] AND human[Organism]

236 - 245 - 251  
```

-->

>Q18. How many chimpanzee sequences that have the word ``mRNA`` in their titles are available?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q16_2023.png" width="100%">

```
mRNA[Title] AND chimpanzee[Organism] 

220602 - 220606 - 228474
```

-->

>Q19. How many of the previous sequences are less than 100 nucleotides? _Hint: Enter a range of ``Sequence length`` where you specify a range in the format 1:100_

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q17_2022.png" width="100%">

```
mRNA[Title] AND chimpanzee[Organism] AND 1:100[Sequence Length]

191 - 191 - 198
```

-->

>Q20. How many of the previous sequences are left if you filter away sequences described as ``partial``?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q18_2022.png" width="100%">
<hr>

```
mRNA[Title] AND chimpanzee[Organism] AND 1:100[Sequence Length] NOT partial

190 - 190 - 197
```

-->

You might also be interested to filter out a list of genes that have been reported with a certain condition. Go to ``Gene database`` and try to identify genes involved in ``Mitochondrial biogenesis`` in humans.

>Q21. What is your search query?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ncbi_q19_2022.png" width="100%">
<hr>
<img src="ncbi_q20_2022.png" width="100%">

```
Mitochondrial biogenesis AND human [organism] 

375 - 445 - 967

"Mitochondrial biogenesis" AND human [organism] 

117 - 141 - 236
```

-->

>Q22. How many genes did you find?


**As a note of caution:** Always browse your results, for instance, check if they are curated or predicted entries, if there are alternative spliced transcripts, if they are non-coding, etc.

# UCSC Genome Browser

## The Browser

Go to the [UCSC](https://genome.ucsc.edu) Genome browser.  At the top of the page you see several links, choose ``Genome Browser``. Under ``Genomes`` choose ``Human hg38`` (otherwise you may have different results).

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_genome_version_2023.png" width="100%">
-->

Type ``Factor IX`` in the search box. You will get a list of matching sequences. Follow the link  ``F9 (ENST00000218099.7)``.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_f9_search_2023.png" width="100%">
-->


Click the ``default tracks`` button, between the browser and the tracks list. In the track section, you can configure the page according to your interest, displaying or hiding genomic information. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/track_ucsc.png" width="100%">
-->


For now set the following tracks (all other tracks that may be set the to **hide**):

 * Base Position -> ``dense``
 * NCBI RefSeq -> ``full``
 * OMIM Alleles -> ``squish``
 * Encode Regulation -> ``show``
 * Conservaton -> ``full``

Click on ``refresh`` 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_tracks_2023.png" width="100%">
-->

The first thing you should notice is that there are two F9 records for in the NCBI RefSeq genes track

>Q23. Why is that? What is the difference?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_q1-10_2023.png" width="100%">

```
One record appears to have a Coding Exon Count of 7 compared to 
the other record which has 8.
Exon 4 is missing in one of the variants
```
-->



Zoom in on the smallest exon until you see the aminoacid sequence:

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_zoom_2023.png" width="100%">

-->


>Q24. What is the amino acid sequence of this exon?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_zoom_second_2023.png" width="100%">

```
TEFWKQYVD
```
-->

A nice feature of this browser is that we can inspect the genomic environment. Zoom out to see other genes in the screen (you may zoom out 100x).

>Q25. What human gene is located "to the right" of Factor IX, and what strand is it on (plus or minus)? Is it the same strand as F9?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_region_2023.png" width="100%">

```
MCF2. They are on different strand, 
MCF2 is on the minus strand and F9 is on the plus strand.
```
-->

The ``OMIM Alleles`` track shows all variants in the OMIM database that have been associated with dbSNP identifiers (single nucleotide polymorphisms that are common in the population).

Zoom again so you only have ``F9`` displayed.

>Q26. Why are they mostly distributed over the exons? You can click on ``OMIM Allelic Variant Phenotypes`` to display all the individual variants. Click again and you will condense the information. If you right-click you can use different format views.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_omim_2023.png" width="100%">

```
The variants in exons are more likely to affect the protein sequence
and therfore a possible change in the phenotype
```
-->


Now, zoom in on the sixth exon of the first transcript (the one with 8 exons). Right-click on ``Omim Alleles`` and select ``full``.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_omim_zoom_2023.png" width="100%">
<hr>
<img src="ucsc_omim_full_2023.png" width="100%">
<hr>
<img src="ucsc_omim_pheno_2023.png" width="100%">

-->




>Q27. What other diseases/phenotypes besides Hemophilia B are related to the variants in this exon? Click on them to learn why are they different fom Hemophilia B

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="UCSC_imgs/omim_hemoBM.png" width="60%">
<hr>
<img src="UCSC_imgs/omim_venous.png" width="70%">

```
 .0031 HEMOPHILIA B(M)  and  
 .0028 DEEP VENOUS THROMBOSIS, PROTECTION AGAINST
```
-->


The ``ENCODE Regulation`` section shows information relevant to the regulation of transcription at different levels. By default the   **H3K27Ac Mark** track is displayed (this show where enhancer regions may be due to the modification of histone proteins)

* Right-click on the track and select ``Configure Layered H3K27Ac track set ...`` (there will be 9 tracks)
* Click on ``TF Clusters`` (this track shows DNA regions where transcription factors, proteins responsible for modulating gene transcription, bind)
* Select ``full`` as **Display mode** 
* Select ``All`` as **Filter by factor** 
* Click **Submit**

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_tf_2023.png" width="100%">

-->

>Q28. Mention some transcription factors (the darker the rectangle the more confidence there is for the specific TF).

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_tf_list_2023.png" width="100%">

```
CTCF, RAD21, NFIC, etc
```
-->



Looking at the ``Conservation`` section, by default you will see:

* the **Cons 100 Verts** track: that shows the conservation across 100 vertebrates Base-wise obtained by PhyloP
* the **Multiz Align** track: that shows the alignment of 100 Vertebrates in pack mode obtained by Multiz

>Q29. According to the ``Cons 100 Verts`` track, what are the most conserved regions? Why are these regions strongly conserved across different organisms?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_phylo_2023.png" width="100%">


```
The most conserved regions are the protein coding regions. 
The strongly conserved regions are likely important for housekeeping
functions in different organisms.
```

-->

## Tools

You can also use the browser to identify a specific sequence.
Below is a primer pair designed to amplify one exon from a human gene: 

    1) TCTCTCCAACTTTGCACTTTTC  Forward
    2) AAGGCTAAGGTCAGCCATGA    Reverse

Try ``BLAT`` under ``Tools`` to find the location of the sequences. Click on the ``browser link`` to visualize the results (zoom to wee both hits)

>Q30. Are the primers unique? For both primers what is the start and end position in bps? To what strand do they bind? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_blat_both_2023.png" width="100%">
<hr>
<img src="ucsc_blat_results_2023.png" width="100%">
<hr>
<img src="ucsc_blat_results_browser_2023.png" width="100%">

```
Yes each primer only has one match.

1. Forward: start 31663762, end 31663783 (span: start 1, end 22)
            binds the plus strand
 
2. Reverse: start 31664042, end 31664061 (span: start 1,  end 20)
            binds the minus strand
```
-->

Now run ``In-Silico PCR`` using the same sequences and with default parameters.


>Q31.What is the name of the gene and the exon number that is supposed to be amplified?  _Hint: Click on the link to get to the browser_

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_insilico_run_2023.png" width="100%">
<hr>
<img src="ucsc_insilico_res_2023.png" width="60%">
<hr>
<img src="ucsc_insilico_browser_2023.png" width="100%">

```
Exon 2 of 5 of the SOD1 gene
```
-->



## The Table Browser

UCSC also provides text-based access to the genome assemblies and annotation data stored in the Genome Browser.

Let's suppose we would like to **_get the sequences of all genes in chrX that are transcribed from the positive strand and that overlap with expression data._**

Go to the ``Table Browser`` under ``Tools`` and make sure the following is selected, since we want human sequences from RefSeq:

 * clade: ``mammal``
 * genome: ``human``
 * assembly: ``Dec. 2013 (GRCh38/hg38)``
 * group: ``Genes and predictions``
 * track: ``NCBI RefSeq`` 
 * table: ``RefSeq Curated``
 * Click **Submit**
 
Now we need to filter the data, set the following:
 
 * position: ``chrX``
 * filter: ``create``, set strand to ``+``

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
<img src="ucsc_table_filter_2023.png" width="100%">
-->

 * intersection: ``create``, then
    * group: ``expression``
    * track: ``GTEx Gene V8``
 * Click **Submit**
    
<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
<img src="ucsc_table_intersect_2023.png" width="100%">
<hr>
<img src="ucsc_table_dataset_2023.png" width="100%">

-->


This will select genes only on the positive strand from the chrX and that has an overlap with some kind of expression data from GTEx.


 Now, set the output format as ``sequence``. Click on ``summary/statistics`` to see how many records matched your criteria. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
<img src="ucsc_table_retrieve_2023.png" width="100%">

-->



>Q32. How many sequence items are you counting?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_table_stats_2023.png" width="50%">

```
1,362  -  1.469 - 1.495
``` 

-->

You can now download the data by clicking get output, for further studies/processing. But we will skip this for the time being.


## Visualization of your own data

If you have information obtained from your own experimental work you may upload it to the UCSC browser. If for instance, you have located novel variants, or novel expressed transcripts it could be interesting to view their location in context of several information resources. Here is a very simple toy example of how to add a custom track to the browser.  

* Go to the ``Genome Browser``
* Click on ``add/manage custom tracks``
* Paste the following in the ``Paste URLs or data`` box 
```
browser position chr22:20114500-20115500
track name=coords description="Chromosome coordinates list" visibility=2, color=255,0,0,  
chr22 20114574 20114685
chr22 20114760 20114875
chr22 20114966 20115079
```
* ``Submit``

In the resulting page all your custom tracks will be displayed. 


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_custom_list_2023.png" width="100%">
-->


* Check that ``Genome Browser`` is selected as **view in**
* Select the Track to Display 
* Click ``go to first annotation``

You should now see a new track with lines corresponding to the regions listed above in red.

>Q33. In this case what is the name of the gene overlapping with your custom tracks?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ucsc_custom_red_2023.png" width="100%">

```
TRMT2A
```

-->

# Ensembl

## The Browser

Go to the [Ensembl](http://www.ensembl.org/index.html) genome browser and choose the human assembly ``GRCh38``.

Search for F9 or directly use its ensemblID: ``ENSG00000101981``


>Q34. How many hits did you find? what kind of hits?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ensembl_q1_2023.png" width="100%">

```
2022- 4, one points to the gene, two are transcripts and one 
lead us to the gene tree of F9

2023- 2, one gene one gene tree

```

-->

Select the gene record. 

>Q35. How many orthologues does this gene have in Ensembl? Was it the same in NCBI?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ensembl_homologues_2023.png" width="100%">

```
2023 - 216
2022 - 215, there are less orthologues found here than in NCBI
2019 - 290
```
-->


>Q36. How many transcripts/splice variants does this gene have? How reliable are they? _Hint: Click on ``Show transcript table`` and explore the ``Flags`` colum_

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ensembl_variants_flags_2023.png" width="80%">

```
2 protein coding F9-201 and F9-202, both with TSL:1 
2 processed transcripts F9-204 and F9-203, TSL:5 or non (transcript support level)
```

-->

>Q37. What is the length in bps of the protein coding transcripts?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
F9-201 => 2800 bp
F9-202 => 1272 bp
```

-->


In the viewer, besides the ``Genes`` track, the ``Regulatory Build`` is depicted. One of the annotated regulators is ``CTCF``

>Q38. Is this annotation consistent to the UCSC annotation on Transcription factors?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/regulation_ensembl.png" width="100%">


-->





Ensembl has some nice features to highlight functional elements in the nucleotide or amino- acid sequence. 

Click on ``Sequence`` in the left menu and scroll down.

>Q39. What is the nucleotide sequence for exon no 2 (copy/paste)?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/ensembl_q7.png" width="100%">

```
TTTTTCTTGATCATGAAAACGCCAACAAAATTCTGAATCGGCCAAAGAGGTATAATTCAG
GTAAATTGGAAGAGTTTGTTCAAGGGAACCTTGAGAGAGAATGTATGGAAGAAAAGTGTA
GTTTTGAAGAAGCACGAGAAGTTTTTGAAAACACTGAAAGAACA
```

-->

Now click on the transcript ``F9-201`` in the **transcript table**, and then ``Exons`` in the left menu. Scroll down and check how the sequence has now been annotated. 

>Q40. How many known stop gained variants can you find in exon 2?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ensembl_stop_gains_2023.png" width="100%">

```
2023- 4
2022- 3
```
-->

Click on ``Protein`` in the left menu and scroll down.

>Q41. Locate the same amino acid sequence as we previously identified in UCSC for the smallest exon. Is it the same? (copy/paste)

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="Ensembl_imgs/protein_ensembl.png" width="100%">

```
TEFWKQYVD
```
-->

## BioMart

Now let's do some data mining. We will identify **sheep genes that are orthologues to human coding genes related to coagulation**.

Go to [BioMart](http://www.ensembl.org/biomart/martview/5ac9b47cf3ebe667be370e92839a6277).

First, let's identify the human coding genes that are related to coagulation.

Select the human database:

 * Database: ``Ensembl Genes 108``
 * Dataset: ``Human genes (GRCh38.p13)``
 
Select protein coding genes that are involved in the coagulation process:

 * On your left click on ``Filters`` 
 * ``Gene -> Gene type -> protein_coding``
 * ``Gene Ontology -> GO Term Name``
      * Type: ``coagulation``

Select the information we would like to display: 

 * On the left menu click on ``Attributes``
 * ``Features -> External -> GO -> Go Term Definition``

By clicking on ``Results`` you will see the list of genes, and we can corroborate that they are involved in coagulation
by reading the GO term definition.

>Q42. How many coding genes are involved in coagulation? Hint: Click on ``Count``


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ensembl_results_2023.png" width="100%">

```
251/69292 (2023)
247/68005 (2022)
```

-->


Now, let's extract the sheep ortologues of these genes:

 * Under ``Filters``
 * ``MULTI SPECIES COMPARISONS -> Homologue filters -> Orthologous Sheep Genes``
 * Under ``Attributes``
 * ``Homologues -> ORTHOLOGUES [P-T] -> Sheep Orthologues``
 * Select the following:
   * ``Sheep gene name``
   * ``Sheep chromosome/scaffold name``
   * ``Sheep chromosome/scaffold start (bp)``
   * ``Sheep chromosome/scaffold end (bp)``
   * ``Sheep orthology confidence [0 low, 1 high]``
 
Count and get the results.

>Q43. How many genes did you find that were orthologues?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="ensembl_sheep_2023.png" width="100%">

```
210 (2023)
207 (2022)
```
-->

***
### Home: [Bioinformatics 1 (SC00037)](https://github.com/bcfgothenburg/VT22/wiki/Bioinformatics-I)
***

_NCBI: Developed by Tore Samuelsson, Marcela Dávila, 2010. Modified by Marcela Dávila and Katarina Truvé, 2017. Updated by Marcela Dávila, 2022_<br>
_UCSC: Developed by Tore Samuelsson and Marcela Dávila, 2010. Updated by Marcela Dávila, 2022_<br>
_Ensembl: Developed by Katarina Truvé, 2017. Updated by Marcela Dávila, 2022_


