_Course: VT24 Bioinformatics 1 (SC00037)_
<hr>

**The aim of this practical it to introduce you to databases and their corresponding web tools to perform functional analysis on a set of genes**

**1. String.** A database of known and predicted protein-protein interactions

**2. The Gene ontology resource.** The world’s largest source of information on the functions of genes

**3. DAVID Bioinformatics Resources.** A knowledgebase with a set of functional annotation tools

**4. reactome.** An open-source, open access, manually curated and peer-reviewed pathway database

**5. Enrichr.** A suite of gene set enrichment analysis tools _(OPTIONAL)_
<hr>

<p align="center">

<img src="https://github.com/bcfgothenburg/VT22/blob/main/string.png" width="20%">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/gorilla.PNG" width="20%">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/panther.PNG" width="20%"><br>
<img src="https://github.com/bcfgothenburg/VT18/blob/master/reactome.PNG" width="20%">
<img src="https://github.com/bcfgothenburg/VT18/blob/master/david.PNG" width="20%">
<img src="https://github.com/bcfgothenburg/VT22/blob/main/enrichr.png" width="20%">
</p>

<hr>

Whenever we end up with lists of proteins or genes, we would like to investigate 
what are their functions and/or to which pathways they belong to, in other words do a functional analysis.


The data set used in the proteomics analysis was from HeLa cell. The control group was grown in normal conditions, and a treatment group was grown in hypoxic conditions, that is with a limited amount of oxygen. Let's try different tools for analysis of functional consequences using the DE proteins you obtained from previous exercise. If you do not have the file, you can download it here: [results_proteomics.xlsx](https://github.com/bcfgothenburg/VT22/blob/main/results_proteomics.xlsx )


# Protein Interaction

Open the excel file and answer the following questions.

>Q1. What is the accession ID of the most significant differentially expressed protein?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
P15170 and P21980, both with an fdr = 0.00124
```
</details><br>-->

>Q2. What are the accession IDs of the most up- and down-regulated proteins that are also significant? use fdr < 0.05 as threshold

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
 lowest P49585 with -1.06636 FC and 0.006 fdr
 highest P05120 with 2.39839 FC and 0.006 fdr
```
</details><br>-->

## Uniprot

Go to [Uniprot](https://www.uniprot.org/uniprot/) and **Search** for you most downregulated protein:

>Q3. What is the full name of the protein? And what is its function?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_uniprot.png" width="100%">


```
Choline-phosphate cytidylyltransferase A
Catalyzes the key rate-limiting step in the CDP-choline pathway for phosphatidylcholine biosynthesis
```
</details><br>-->

Remember that from most databases you can access information from other databases. In this case gene ontology, pathways, etc are scattered throughout the entry.

## Human Protein Reference Database (HPDR)


Go to [HPRD](http://www.hprd.org) and query the same protein:

>Q4. How many interactions does this protein have in HPRD?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_hprd.png" width="100%">
<hr>
<img src="func_hprd_res.png" width="100%">
<hr>
<img src="func_hprd_res_interaction.png" width="100%">
<hr>

```
3 direct interaction: Actin beta, caspase 6 and caspase 8
```

</details><br>-->


## BioGRID

Now go to [BioGRID](https://thebiogrid.org) and check the same protein here.

>Q5. How many interactions do you find for the two genes in BioGRID? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_biogrid.png" width="100%">
<hr>
<img src="func_biogrid_res.png" width="100%">
<hr>
<img src="func_biogrid_res_interactions.png" width="100%">
<hr>
<img src="func_biogrid_res_physical.png" width="100%">
<hr>
<img src="func_biogrid_res_network.png" width="100%">
<hr>
<img src="func_biogrid_res_legend.png" width="100%">
<hr>


```
69 physical + 2 genetic + 1 chemical
```

</details><br>-->

>Q6. Why do you think there is a difference between this result and the one you got at HPDR? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
Type of interaction, physical, type of evidence, 
experiment, databases, textmining, curated, update of database
```

</details><br>-->

## String

Let's look at [String](https://string-db.org). Here you can upload more than one protein at once. Upload the 20 most significant genes. _Hint: Check the left menu._

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_string.png" width="100%">
<hr>
<img src="func_string_check.png" width="100%">
<hr>
<img src="func_string_res.png" width="100%">
<hr>
</details><br>-->


Note that here edges do not necessarily mean that proteins physically bind to each other. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_string_res_nointeraction.png" width="100%">
<hr>
</details><br>-->


Note also that all interactions may not be shown. Go to ``Settings`` and change **max number of interactors to show** to ``50``. You can check the color coding under legends to see what kind of interactions there are in the graph. 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_string_res_interactors.png" width="100%">
<hr>
</details><br>-->


Under ``Settings -> active interaction sources``, tick only ``Databases`` and ``Experiments`` . Change the **max number of interactors to show** back to ``-none /query proteins only``, otherwise there will be a lot of data to digest!

>Q7. Do any of the proteins functionally interact? Click on the edge, what does it tell you?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_string_res_curated.png" width="100%">
<hr>

```
 L1CAM and DPYSL2, Association in curated databases 
```
</details><br>-->

Have a look under the ``Analysis`` tab. Make a note of the type of information displayed. Go to ``Settings`` and change **max number of interactors to show** to ``50``. Check the ``Analysis`` tab again.


>Q8. Why do you have different information?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_string_res_analysis.png" width="100%">
<hr>
<img src="func_string_res_analysis_50.png" width="100%">
<hr>

```
More data
```
</details><br>-->

 

# GO analysis with GOrilla

[GOrilla](http://cbl-gorilla.cs.technion.ac.il) is one of many tools for identifying and visualizing enriched GO terms in ranked lists of proteins/genes. It can be used in two ways: 

 * one single ranked list (ranked by adjusted p-value/fdr) or
 * upload two lists, your chosen significant set and a background 
 
## Single ranked list of genes


* Sort your list of DE proteins by ``fdr``
* Go to the GOrilla webpage
* Select the ``Single ranked list of genes`` as **running mode** 
* Paste your ranked list of protein names (you could instead, upload a file with the Uniprot accession IDs if you like)
* Select ``Process`` as **Ontology**
* Under ``Advanced parameters`` tick ``Show output also in REViGO``
* Run the analysis


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_gorilla_one.png" width="100%">
<hr>
</details><br>-->

>Q9. What is the most enriched GO term?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_gorilla_one_go.png" width="100%">
<hr>
<img src="func_gorilla_one_go_bottom.png" width="100%">
<hr>

```
GO:0019752 - carboxylic acid metabolic process single ranked list
```
</details><br>-->


Click ``Visualize output in REViGO``. Use default settings and ``start REViGO``:


>Q10. Based on the scatterplot, what is the most enriched GO term? What is the interpretation of this graph?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_revigo.png" width="100%">
<hr>
<img src="func_revigo_interactive.png" width="100%">
<hr>
<img src="func_revigo_tree.png" width="100%">
<hr>

```
small molecule metabolic process and organic acid metabolic process, the first is the parent of the second


```
</details><br>-->


## Two unranked lists of genes


* Extract the genes from your list that are significant using the threshold ``fdr < 0.05`` 
* Divide the list in up-regulated and down-regulated proteins
* Go to the GOrilla webpage
* Select the ``Two unranked lists of genes`` as **running mode** 
* Paste the down-regulated Uniprot accession IDs as the **Target set**
* Paste all the protein accession IDs as the **background set** 
* Select ``Process`` as **Ontology**
* Under ``Advanced parameters`` tick ``Show output also in REViGO``
* Run the analysis

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_gorilla_dos.png" width="100%">
<hr>
<img src="func_gorilla_dos_go.png" width="100%">
<hr>
<img src="func_gorilla_dos_tree.png" width="100%">
<hr>
</details><br>-->

* Run REViGO and take a snapshot of the ``Interactive Graph``


Now repite the analysis for the up-regulated dataset

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_gorilla_tres.png" width="100%">
<hr>
<img src="func_gorilla_tres_tree.png" width="100%">
<hr>
</details><br>-->

>Q11. What are the most enriched GO terms for the up-regulated and down-regulated datasets? What are your conclusions from the interactive graphs?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
down double-strand break repair via break-induced replication GO:0000727
up small molecule metabolic process GO_0044281

We can distinguish now, which are the GOs affected by up or down-regulated genes.
```

<img src="func_revigo_dos.png" width="100%">
<hr>
<img src="func_revigo_tres.png" width="100%">
<hr>


</details><br>-->

# GO analysis with PANTHER

[PANTHER](http://pantherdb.org/) is another tool that can be used to perform an overrepresentation analysis of GO terms.

* Go to the PANTHER webpage
* Paste your list of significant protein names, using `fdr < 0.05`` (you could instead, upload a file with the Uniprot accession IDs if you like) 
* Select ``ID list`` under **List Type**
* Select the corresponding organism
* Under ``Select Analysis`` tick ``Statistical overrepresentation test``
* Choose ``GO biological process`` as **Annotation set**
* Run the analysis


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_panther.png" width="100%">
<hr>
</details><br>-->

* Select ``Homo sampiens genes`` as **Default whole-genome lists**

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_panther_2.png" width="100%">
<hr>
</details><br>-->

* Select ``Fisher's exact test`` as **Test type**
* Select ``Calculate False Discovery Rate`` as **Correction**
* Run the analysis

>Q12. What does the ``+/-`` column indicate?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_panther_res.png" width="100%">
<hr>

```
 A plus sign indicates over-representation of this category 
 in your experiment: you observed more genes than expected 
 based on the reference list (for this category, the number 
 of genes in your list is greater than the expected value). 
 Conversely, a negative sign indicates under-representation.
```
</details><br>-->


>Q13. What are the most significant overrepresented GO terms? Are they the same as the ones you got with the single ranked list of gene in GOrilla?
<!--
```
cellular metabolic process
FDR= 5.15E-23

They are quite general terms, the carboxylic acid metabolic process 
is a child of the cellular metabolic process

it is necessary to have an idea of the tree structure to compare the results
```

<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_panther_res_carbo.png" width="100%">
<hr>
<img src="func_carbo.png" width="50%">
<hr>
</details><br>-->


# Pathway analysis with REACTOME

Besides the function of the genes annotated as GO terms, proteins and genes can also be placed in pathways. Reactome is a pathway database that can be used for overrepresentation analysis.  [REACTOME](https://reactome.org) is a curated open source pathway database, that may show us a visualization of how molecules interact with each other.

* Go REACTOME
* Select ``Analysis tools`` 
* Paste the list of significant proteins
* Click ``Continue``
* Leave the default values
* Click ``Analyse!``


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_reactome.png" width="100%">
<hr>
<img src="func_reactome_data.png" width="100%">
<hr>
<img src="func_reactome_res.png" width="100%">
<hr>
</details><br>-->


In the **detail panel** (lower panel) you will see a sorted list with the most enriched pathways at top. Click on one of them and see how this pathway is placed in the **event hierarchy** (left panel). The **view port**(central panel) will  zoom in to the corresponding pathway.


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_reactome_res_select.png" width="100%">
<hr>
</details><br>-->


>Q14. What does the yellow coloring in the view port mean?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```
It indicates that we some of our proteins have been mapped 
to those specifi pathways
```
</details><br>-->

>Q15. How many proteins from our dataset were found in the most enriched pathway? What proteins are those?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>
```
12

P41252    P26639    P07814    P56192
P14868    P41250    P54577    O43324
Q9NSD9    Q9P2J5    P49589    P49588
```
</details><br>-->


Now click at the node representing the most enriched pathway in the **view port**. We will zoom in to the specific reactions. Take a snapshot of the pathway. _Hint: there is an **export diagram** icon at the top right of the viewer_

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="R-HSA-379724.png" width="100%">
<hr>
</details><br>-->


There are some proteins/complexes that are filled (or half filled) in a darker yellow color. Zoom in to any of the ``aminoacyl-tRNA synthetase multienzyme complexes``. Hover over the complex, a blue arrow will appear. Click on it, you will get the proteins that belong to that complex.

>Q16. Why are some proteins highlighted and others are not?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_reactome_zoom.png" width="100%">
<hr>
```
It indicates our proteins within the entire pathway
```

</details><br>-->


Search for the ``VARS`` protein. _Hint: you could use the **Search in the diagram** icon at the top left of the viewer_

You will see a ``6``, which indicates the interactions this protein has. Click on it.

>Q17. Which proteins interact with ``VARS``?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_reactome_interact.png" width="100%">
<hr>
```
JUN, FOS, CAMK2A, CAMK2B, CACO2, EEF1A2
```

</details><br>-->


Let's zoom out. In the **Event hierarchy**, click on each one of the parents of the``Cytosolic tRNA aminoacylation`` pathway and take a snapshot of the highest level pathway.


>Q18. Which is the highest level pathway?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_reactome_tRNApng.png" width="100%">
<hr>
<img src="func_reactome_translation.png" width="100%">
<hr>
<img src="func_reactome_metabolism.png" width="100%">
<hr>

```
Metabolism of proteins
```

</details><br>-->


>Q19. Considering the pathways with and FDR < 0.001, what are the common high level pathways?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

```
Cytosolic tRNA aminoacylation             -> Metabolism of proteins
tRNA Aminoacylation                       -> Metabolism of proteins
Metabolism of amino acids and derivatives -> Metabolism of amino acids and derivatives
DNA strand elongation                     -> DNA replication
Translation                               -> Metabolism of proteins
Metabolism                                -> Metabolism
```

</details><br>-->


# Functional annotation with DAVID

[DAVID](https://david-d.ncifcrf.gov/) is a Database for annotation, Visualization and Integrated Discovery. It provides a comprehensive set of functional annotation tools for any given gene list. You can identify enriched biological GO terms, visualize genes on BioCarta & KEGG pathway maps and convert gene identifiers from one type to another, among others.

* Go the DAVID
* Under **Shortcut to DAVID Tools** select ``Functional Annotation Clustering``
* Under the **Upload** panel, paste the list of the significant proteins
* Select ``UNIPROT_ACCESSION`` as **Identifier**
* Select ``Gene List``as **List Type**
* Submit


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_david_uniprot.png" width="100%">
<hr>
<img src="func_david_res.png" width="100%">
<hr>

</details><br>-->

Click on ``Gene_Ontology`` within the **Annotation Summary Results**:

>Q20. Why are there some terms in ``red``?

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_david_red.png" width="100%">
<hr>

```
Red annotation categories denote DAVID defined defaults
```
</details><br>-->

Click on the ``Chart`` button of the **GOTERM_BP_1**. This will open a window with the GO terms of all your proteins. 

* Display the ``Options`` menu 
* Set the ``EASE`` field to ``0.001``. EASE is a modified Fisher Exact p-value for gene-enrichment analysis
* Make sure only ``Fold Enrichment`` and ``FDR`` are selected
* Rerun

The ``_1`` points to the highest level of the GO tree, thus it provides low specificity, just have a look at the resulting terms in your Functional Annotation chart.

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_david_bp1.png" width="100%">
<hr>

</details><br>-->

Check the ``Chart`` for the **GOTERM_BP_3**:

>Q21. At which level do you find the terms you found at the Gene Ontology webpage? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_david_red.png" width="100%">
<hr>

```
BP_5:   carboxylic acid metabolic process
BP_ALL: double-strand break repair via break-induced replication 
BP_3:   small molecule metabolic process

All are at different levels, which one to choose, the more specific the more data 
```
</details><br>-->


Let's investigate the Pathways, so look at the ``Chart`` from the **REACTOME_PATHWAY** and rerun with the options we used for the GOTERMS. 

>Q22. Do you find the top pathways you got at the REACTOME webpage? 

<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_david_reactome.png" width="100%">
<hr>

```
via DAVID    REACTOME
yes          Cytosolic tRNA aminoacylation    
yes          tRNA Aminoacylation  
yes          Metabolism of amino acids and derivatives 
yes          DNA strand elongation  
yes          Translation                               
yes          Metabolism                                

```
</details><br>-->


>Q23. Are there any relevant OMIM terms related to your dataset?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_david_omim.png" width="100%">
<hr>

```
non statistically significant                              

```
</details><br>-->


As you may see, the data to analyse tends to be a lot! especially because there is redundancy. The ``Functioal Annotation Clustering``groups similar annotations together making it easier to browse the results. As an example:

* Check that only the **REACTOME_PATHWAY** is selected (unselect everything else)
* Click the ``Fucntional Annotation Clustering`` button at the bottom of the page
* Display the ``Options`` menu 
* Set the ``EASE`` field to ``0.001``
* Make sure only ``Fold Enrichment`` and ``FDR`` are selected
* Rerun

>Q24. How many clusters were found? Do you think they are correctly clustered?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_david_clustering.png" width="100%">
<hr>

```
4, they seem to be related

```
</details><br>-->


# OPTIONAL: Enrichr

[Enrichr](https://maayanlab.cloud/Enrichr/) is a suite of gene set enrichment analysis tools and as for today they have 192 different library reference sets.

Input the list of significant proteins, analyze and browse the results. Note that you need the ``ENTREZ gene symbols`` as input, you can use DAVID's ``Gene ID Conversion`` tool for this purpose.


>Q25. Are the results similar to what you have obtained so far?


<!--<details>
  <summary><font color="SteelBlue"><i>Click here for output</i></font></summary>

<img src="func_enrichr.png" width="100%">
<hr>
<img src="func_enrichr_res.png" width="100%">
<hr>
<img src="func_enrichr_reactome.png" width="100%">
<hr>

</details><br>-->




***
### Home: [Bioinformatics 1  (SC00037)](https://github.com/bcfgothenburg/VT24/wiki/Bioinformatics-I)
***

_Developed by Katarina Truvé and Marcela Dávila, 2018. Modified by Marcela Dávila, 2022. by Marcela Dávila, 2022._