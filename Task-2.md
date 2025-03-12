## Analysing results

After some late nights, coffee, and the accompanying headaches, you made the decission to sample 4 of the 5 Swedish catfish populations. You received 20 samples each from the 3 native populations, and 15 samples from the re-established population that was established using fish from all three native populations (you asked for 20, but only got 15. That’s life.). Tissue samples were collected from juvenile catfish, sampled haphazardly throughout each of the lakes/rivers. After isolating DNA, preparing DNA libraries, sequencing, processing your raw DNA reads, mapping to the reference genome, calling variants and filtering them, you have information on 217,458 SNPs. 

The first thing you do is visualize your data in the form of a Principal Component Analysis (PCA) plot to get an overview of what you’re dealing with. 

<img src="https://i.ibb.co/tMnmqMDx/PCAsweden.png" alt="PCAsweden" border="0">

**A. What strikes you about this PCA?** What can this plot tell us about the genetic diversity within populations? What can it tell us about the differentiation between the populations?

**Bonus questions: What does a PCA display? Is a PCA a genetic analysis? Why/why not?**

After seeing some pretty colors in your PCA, you feel ready to tackle the dry genetic metrics. You settle on three metrics: the observed heterozygosity (HO), which is the observed proportion of heterozygotic individuals averaged over loci, the nucleotide (or sequence) diversity (π), which is the fraction of sites in the genome that are polymorphic, and finally the proportion of the total genetic diversity that is represented each of the populations (_P_).

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:w="urn:schemas-microsoft-com:office:word"
xmlns:m="http://schemas.microsoft.com/office/2004/12/omml"
xmlns="http://www.w3.org/TR/REC-html40"><head></head>
Population | HO |   | P
-- | -- | -- | --
Emån | 0.075 ± 0.010 | 0.0789 | 0.54
Möckeln | 0.059 ± 0.006 | 0.0576 | 0.48
Båven | 0.058 ± 0.005 | 0.0571 | 0.46
Helge å | 0.082 ± 0.018 | 0.0825 | 0.61

</html>

**B. Write a brief interpretation of each of these metrics.**
**Bonus question: is genetic diversity high or low in these populations?** Hint: can you even answer that question with these results?

That was pretty dry, so it’s time for pretty colors again. You decide to run an admixture analysis to assess whether there are signs of gene flow and to check for signs of admixing in the introduced population. You produce the following plots:

<img src="https://i.ibb.co/5XnY6sRh/Kdistribution.png" alt="Kdistribution" border="0">

The value of K is the number of sub-populations you tell the program ADMIXTURE to assume are present. The cross-validation value is analogous to the proportion of unexplained variance in the model. The lower this value is, the better. 

<img src="https://i.ibb.co/tp37fcbT/K2.png" alt="K2" border="0">
<img src="https://i.ibb.co/HfYxGSs6/K3.png" alt="K3" border="0">
<img src="https://i.ibb.co/6RBtNCsb/K4.png" alt="K4" border="0">

The colors in the bar plots represent separate genetic clusters assumed by the ADMIXTURE program. Each vertical bar represents one individual. Along the Y-axis, we measure the proportion of ancestry traced to a genetic cluster.

**C. Which of the scenarios above (2, 3, or 4 genetic clusters present in the total population) do you deem the most likely?**

**D. Interpret the plot you think best represents the Swedish catfish populations.** What does it tell us about potential gene flow between the populations? What does it tell us about the re-established population?

After seeing the admixture results, you are keen to quantify the degree of genetic differentiation between the populations. You calculate pairwise FST for the Swedish populations and find the following:

<img src="https://i.ibb.co/9k2n6HnT/Fst1.png" alt="Fst1" border="0">

**E. Interpret these results. Bear in mind what you learned from the admixture plots and what you know about the re-introduction measures for catfish.**

To finalize your assesment of the Swedish catfish, you would like to quantify the degree of inbreeding within each of the populations. You decide to measure the proportion of the genome that is found in runs of homozygosity (ROHs). You try to detect both long (>1000Kb) and short (>100Kb) ROHs. You did not detect any long ROHs.

**F. What does the fact that we cannot detect long ROHs tell us?**

<img src="https://i.ibb.co/zHjCw4QX/ROH.png" alt="ROH" border="0">

The plot above shows the fraction of the genomes that is in short ROHs for all the individuals. 

**G. What does this result tell us about the degree of inbreeding in each of the populations?**
