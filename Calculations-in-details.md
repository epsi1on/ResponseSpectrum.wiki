The equation of motion for a damped SDoF (Single Degree of Freedom) system under given force is:

$$ M . x'' + C . x' + K . x = F $$


It can be shown that when we have no external force and system is subjected to ground excitation x''<sub>g</sub>, then the equation of motion turns to this form:

$$ M . x'' + C . x' + K . x = x''_g $$


Let’s say we have n SDoF systems with mass of M<sub>i</sub>, damping coefficient of C<sub>i</sub> and stiffness of K<sub>i</sub> for i’th system. Equation of motion for each system when subjected to ground excitation x''<sub>g</sub> is:

M<sub>i</sub> . x''<sub>i</sub> + C<sub>i</sub> . x'<sub>i</sub> + K<sub>i</sub> . x<sub>i</sub> = -M<sub>i</sub> . x''<sub>g</sub>

This differential equation can numerically solve by methods like Newmark-Beta or central difference or … then x<sub>i</sub>(t) will be obtained. Same approach can be use to obtain the x'<sub>g</sub>(t) (ground speed) and x<sub>g</sub> (ground displacement) from x''<sub>g</sub>. After solving the eq. 3 for all systems, we will have x<sub>i</sub>, x'<sub>i</sub> and x''<sub>i</sub> and also T<sub>i</sub> which is period of i’th system. Defining these parameters

PGA = MAX (|x''<sub>g</sub>(t)|) 
PGV = MAX (|x'<sub>g</sub>(t)|) 
PGD = MAX (|x<sub>g</sub>(t)|) 

The spectrum for i’th system is obtained by

S<sub>a,i</sub> = max(|x''<sub>i</sub>(t) + x''<sub>g</sub>(t)|)/PGA

S<sub>v,i</sub> = max(|x'<sub>i</sub>(t)|)/PGV

S<sub>d,i</sub> = max(|x<sub>i</sub>(t)|)/PGD

Then we will have S<sub>a,i</sub>, S<sub>v,i</sub>, S<sub>d,i</sub> and T<sub>i</sub> for every system and now can draw them into three charts of S<sub>a</sub> against T, S<sub>v</sub> against T and S<sub>d</sub> against T. Here is the example charts for this record:
* “The Imperial Valley (USA) earthquake of October 15, 1979.
* Source: PEER Strong Motion Database
* Recording station: USGS STATION 5115”

The top most chart is S<sub>a</sub> which vertical axis is denoted by Max(a)/PGA, second one is S<sub>v</sub> and third one is S<sub>d</sub>.
![chart](https://user-images.githubusercontent.com/7839141/82118308-b0c26680-978b-11ea-8ebc-baf49a35431a.png)