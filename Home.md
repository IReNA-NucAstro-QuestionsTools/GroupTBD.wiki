# Introduction

Elements heavier than Fe can not be created by nuclear fusion, and neutron capture mechanisms are responsible for the creation of those elements. To explain the abundance patterns observed in Carbon Enhanced Metal Poor (CEMP) stars and Rapidly Accreting White Dwarfs (RAWDs), which can not be explained by rapid (r-) or slow (s-) neutron capture process, an intermediate neutron capture process (called i-process) has been proposed. The sensitivity study performed by P.A. Denissenkov et al. (in Ref[1]) suggests that the rate of $^{141}\mathrm{Ba(n, \gamma)}$ reaction affects the abundance of a tracer element Pr. We performed a nuclear reaction network calculation in $\texttt{WinNet}$[2] to reproduce the results from the sensitivity study.

# Methods

We used $\texttt{WinNet}$ to perform the network calculations, which, by default, imports reaction rates from a comprehensive library of nuclear reaction rates called $\texttt{REACLIB}$[3]. The trajectory mode was set to static in $\texttt{WinNet}$, X(H) values and temperature were set to 20% and 0.2 GK, respectively. These values provided a neutron density of $~10^{15} \mathrm{cm}^{-3}$. After setting these parameters, we first performed the calculation using an i-process parameter file provided as an example in $\texttt{WinNet}$ with default rates in $\texttt{REACLIB}$. Then we modified the parameter values in $\texttt{REACLIB}$ such that the reaction rate for 141Ba(n,g) increased by a factor of 10 and 100 and decreased by a factor of 10 and 100. We extracted the ratios of modified reaction rate to the default rates. An example of this is shown in the animation below, where on the left panel we have plotted the ratio of abundance ($Y_i$) for $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate increased by a factor of 100 to default $\texttt{REACLIB}$ rates versus atomic number ($z$), and the right panel shows the abundance ratios with the rate decreased by a factor of 100.

![](https://github.com/IReNA-NucAstro-QuestionsTools/GroupTBD/blob/main/winnet_project/output/Yi_ratio_animation_realdata.gif)

# Results

## 141Ba neutron-captured Reaction


![Fig. 1](https://github.com/IReNA-NucAstro-QuestionsTools/GroupTBD/blob/main/winnet_project/output/Plot1.png)

The figure above represents the ratio of abundance ($Y_i$) for modified $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate to default $\texttt{REACLIB}$ rates versus atomic number ($z$). The blue line represents the reaction rate increased by a factor of 10, and the red line represents the reaction rate increased by a factor of $100$. We observed that the increase in $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate affects the abundance of elements around $z=60$. This result is in agreement with the sensitivity study by P. A. Denissenkov in Ref. [1], where they report that the $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate affects the abundance of element Pr ($z=59$).  


![Fig. 2](https://github.com/IReNA-NucAstro-QuestionsTools/GroupTBD/blob/main/winnet_project/output/Plot2.png)

When we decreased the $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate by a factor of 10 (light blue in above figure) and 100 (light red in above figure), we observed that the abundance ratio is greater than 1 for elements with low $z$ (between 10 to 15), and abundance ratio of all elements with $z$ greater than 15 are lower than 1. This suggests that the decrease in $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate causes a decrease in the abundances of all elements with $z$ above 15, and the elements around $z=57$ are most sensitive to this effect.

# Conclusion

We performed a nuclear reaction network calculation in $\texttt{WinNet}$ to study the sensitivity of the $^{141}\mathrm{Ba(n, \gamma)}$ reaction on the abundance of i-process tracer elements. We report that the rate of $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate affects the elemental abundances around z = 60, which aligns with the sensitivity study by P. A. Denissenkov et al., which reports that this reaction impacts the abundance of praseodymium (z = 59). An experimental constraint on this reaction will be useful in reducing the uncertainties in predicted abundances of i-process tracer elements and understanding how heavier elements are synthesized in CEMP stars and RAWDs.

# 

## $^{139}\mathrm{Ba(n, \gamma)}$ Reaction

![](https://github.com/IReNA-NucAstro-QuestionsTools/GroupTBD/blob/main/winnet_project/output/Sensitivity_139Ba.png)

# Reference

[1] P.A. Denissenkov, F. Herwig, P.G. and H. Schatz, MNRAS 503, 3913–3925 (2021). 

[2] M. Reichert et al., ApJS 268, 66,(2023).

[3] Richard H. Cyburt et al., ApJS 189, 240 (2010).
