# Introduction

We are aiming to perform a sensitivity study for the i-process by using WinNet. Specifically, we are quantifying how the abundance varies for the i-process nucleosynthesis by varying the reaction rate.

# Methods

In general, we use the parameters of i-process given in _WinNet_, '_Example_process_dardelet_dec.par_,' to simulate the reaction. In order to vary the reaction rate, we change the parameter $a_0$ of the target reaction listed in the $\texttt{Reaclib}$ file, which can be found in folder $\texttt{./data}$ .

For the $^{141}\mathrm{Ba(n ,\gamma)}$ reaction, since there is no experimental data, we tuned the reaction rate $a_0$ by $10$, $100$, $\frac{1}{10}$, and $\frac{1}{100}$.

For the $^{139}\mathrm{Ba(n, \gamma)}$ reaction, we use the upper and lower bounds of the reaction rate provided from Spyrou et al. (2024).



# Results

## 141Ba neutron-captured Reaction


![Fig. 1](https://github.com/IReNA-NucAstro-QuestionsTools/GroupTBD/blob/main/winnet_project/output/Plot1.png)

The figure above represents the ratio of abundance ($Y_i$) for default to modified $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate versus atomic number ($z$). The blue line represents the reaction rate increased by a factor of 10, and the red line represents the reaction rate increased by a factor of $100$. We observed that the increase in $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate affects the abundance of elements around $z=60$. This result is in agreement with the sensitivity study by P. A. Denissenkov in Ref. [1], where they report that the $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate affects the abundance of element Pr ($z=59$).  


![Fig. 2](https://github.com/IReNA-NucAstro-QuestionsTools/GroupTBD/blob/main/winnet_project/output/Plot2.png)

When we decreased the $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate by a factor of 10 (light blue in above figure) and 100 (light red in above figure), we observed that the abundance ratio is greater than 1 for elements with low $z$ (between 10 to 15), and abundance ratio of all elements with $z$ greater than 15 are lower than 1. This suggests that the decrease in $^{141}\mathrm{Ba(n, \gamma)}$ reaction rate causes a decrease in the abundances of all elements with $z$ above 15, and the elements around $z=57$ are most sensitive to this effect.

#animation placeholder
<video src="[[https://user-images.githubusercontent.com/…/video.mp4](https://github.com/IReNA-NucAstro-QuestionsTools/GroupTBD/blob/main/winnet_project/output/Yi_ratio_animation_realdata.mp4](https://github.com/IReNA-NucAstro-QuestionsTools/GroupTBD/raw/refs/heads/main/winnet_project/output/Yi_ratio_animation_realdata.mp4))" controls></video>    


## $^{139}\mathrm{Ba(n, \gamma)}$ Reaction

![](https://github.com/IReNA-NucAstro-QuestionsTools/GroupTBD/blob/main/winnet_project/output/Sensitivity_139Ba.png)
