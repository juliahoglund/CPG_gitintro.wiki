## Analyzing your follow-up study’s results

Coffee: drank it. Late nights: yes. Headaches: Ibuprofen. Bad jokes repeated: you bet.

For your follow-up study you decided that what would be most helpful, is a comparison of the Swedish catfish populations against other catfish populations elsewhere in Europe. This way you can effectively compare populations that underwent decline and recovery, against populations that have remained at a constant large size. This should be easy, because there are many large catfish populations. You decided to distribute your samples the same way, leading you to sample 20 individuals from three populations. After calling in some favours, your supervisor manages to get samples sent over from the Czech Republic, France, and Spain. After some trouble in the lab, you’re left with 20 sequences from both the Czech Republic and France, and 17 from Spain (again, that’s life).

Now it’s time to look at all the results again. Starting off with our old friend, the PCA. 

<img src="https://i.ibb.co/dsbzW7tK/PCAall.png" alt="PCAall" border="0">

**A. What can this plot tell us about the genetic diversity within populations in Sweden versus in Europe? What can it tell us about the differentiation between the populations?**
Hint 1: Look at the percentage of variance each of the two axes explains.
Hint 2: Compare this PCA with the one for Swedish samples.

Now you can get to the most important results of your follow-up study. It’s finally time to have a look at the difference in genetic diversity between Sweden and other European populations.

<img src="https://i.ibb.co/twRWpCGV/Diversity2.png" alt="Diversity2" border="0">

**B. Compare the genetic diversity between Swedish and European populations.** How do these results affect your initial assessment of the genetic diversity of Swedish catfish?

One thing you noticed when you looked at the PCA is that the European populations cluster very distinctly apart from one another. You think this could indicate high levels of genetic divergence. To check whether this is true, you calculate pair-wise FST again. 

<img src="https://i.ibb.co/3YPJNH94/Fst2.png" alt="Fst2" border="0">

Much of what you see is as you expect. The Swedish populations are different from the European populations. However, one thing strikes you as odd. The differentiation between the European populations is the lowest values you observe, even though they look so distinctly separated on your PCA. The Swedish populations cluster really closely together on the PCA, but still show considerable FST values. You ask your supervisor about this. They tell you to have a good look at the formula for FST. After struggling with it for a bit, you write it down this way:

<img src="https://i.ibb.co/hxRBxLPT/Formula.png" alt="Formula" border="0">

**C. Explain the pattern of differentiation between all the populations, keeping in mind the formula above, and what you now know about the intraspecific variation of all the populations**

You realise that FST alone isn’t good enough to understand how differentiated the populations are. A colleague tips you off about a metric called DXY, or sequence divergence. This is also a pair-wise comparison of populations. Instead of looking at allele frequencies in a population, this metric directly compares how different the genome sequences are. You’re told it’s less sensitive to differentiation from genomic drift, which is exactly what you’re looking for. The results look as follows:

<img src="https://i.ibb.co/whSQFBcD/Dxy.png" alt="Dxy" border="0">

**D. Compare the FST and DXY results. When combined, what do these results tell us about the relative importance of drift and adaptation to the Swedish populations?**