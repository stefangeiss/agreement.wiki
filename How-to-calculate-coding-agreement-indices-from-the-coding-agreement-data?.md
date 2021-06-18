# How to calculate coding agreement indices from the coding agreement data?

The observed coincidence matrix for v1 (only c1 and c2) looks like this. See that the coincidence matrix is always symmetric and each potential coding agreement is counted twice, once for each of the two coders that are compared. The number of entries is calculated according to the formula: U*2*(■(C@2)). In our case with three coders (c1, c2, c3) and eight units, the number of coincidences would be U*2*(■(C@2))=8*2*C!/(2!*(C-2)!)=8*2*6/(2*1)=8*2*3=48. The diagonal entries (grey cells) are agreements, the non-diagonal entries (white cells) are disagreements

Calculating the coding agreement indices involves four components: (1) the observed coincidence matrix (a way to put the agreement data into a form that is more convenient for the computation), (2) the expected coincidence matrix (a theoretical coincidence matrix that describes what kinds of agreements would be expected by chance), (3) the weighting matrix (describing how “severe” disagreements that occur should be “punished” in the coding agreement index).
While the observed coincidence matrix is the same for all coding agreement indices, they vary in how they calculate the expected coincidence matrix (i.e. how they conceptualize/define chance agreement) and in the weighting matrix they use (but basically all agreement indices can be coupled with all weighting matrices – the choice of expected coincidence matrix and weighting matrix is independent. 
Percent agreement: No expected coincidence matrix is calculated. Therefore, 0 means “no agreement” and negative values are not possible. The formula is simple:

PA=1-Disagreement/Coincidences=1-2/16=0.875    or 87.5%. 

Krippendorff’s alpha: The expected coincidence matrix is calculated from the joint marginal distribution across coders (Krippendorff’s Alpha also includes a slight adjustment based on the number of units (U). If this adjustment is not done, it is called Fleiss kappa. The differences between Fleiss’ kappa and Krippendorff’s alpha is marginal and grows smaller the greater U is).  0 means “observed agreement is as high as chance agreement” and hence all observed agreement might be attributable to chance. 

## Expected coincidence matrix for Krippendorff’s Alpha/Fleiss Kappa, based on observed marginal sums

KA=1-(Disagreement-observed)/(Disagreement-expected)=1-2/6.8=1-0.291=0.709     or 70.9% agreement above chance.

Brennan and Prediger’s kappa. The expected coincidence matrix is calculated from the number of scale points, and all coincidences are distributed equally across the whole scale. 

## Expected coincidence matrix for Brennan and Prediger’s Kappa, based on equal distribution across all scale points

BP=1-(Disagreement-observed)/(Disagreement-expected)=1-2/8=1-0.250=0.750     or 75.0% agreement above chance.

## The weighting matrix:

When we look at the coding of word numbers per article, the above formulas would suggest very low agreement. And in fact coders 1 and 2 rarely agree perfectly. Our intuition, however, would say that the differences by one or two words are marginal – and that intuition is right; this suggests that there is some measurement error, but that it is not very bad. 

This problem can be solved by using an appropriate weighting matrix. Both the observed and the expected coincidence matrix is multiplied with that weighting matrix. The weighting matrix states how bad a disagreement actually is compared relative to other disagreements. 

The expected disagreement is harder to calculate but if we compare how much of a penalty randomly mixing the coders’ assigned word counts produces (as an approximation of chance agreement), we observe that the observed disagreement score (“weighted sum”) is dwarfed by the expected disagreement score for linear and quadratic weighting matrices.

## Coding agreement data for variable 2 (“Word count”) for the raw data

## Coding agreement data for variable 2 (“Word count”) after shuffling the data (as an approximation of chance agreement)


