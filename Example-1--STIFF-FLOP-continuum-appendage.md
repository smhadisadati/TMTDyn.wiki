**Case studies**

Two cases of hybrid rigid-continuum systems are modeled and the results are verified in comparison to experimental results.
The studied cases are as follows.
* [Dynamic motion of a single STIFF-FLOP continuum appendage in presence of external loading (E1)](https://github.com/hadisdt/TMTDyn/wiki/Example-1--STIFF-FLOP-continuum-appendage) - [see code here.](https://github.com/hadisdt/TMTDyn/tree/master/Samples/Rods/1.%20STIFF-FLOP)
* [Dynamic deformation of a fabric sleeve worn on an elbow-like rigid-link pendulum (E2)](https://github.com/hadisdt/TMTDyn/wiki/Example-2--Fabric-dynamics-worn-by-a-rigid-link-pendulum) - [see the code here.](https://github.com/hadisdt/TMTDyn/tree/master/Samples/Fabric/2.%20Passive)

Different modeling assumptions for continuum rods are tested and compared for E1 in terms of modeling complexity, EOM derivation time, dynamic and static simulation time, and accuracy of the results in comparison with experiments.
As a result, the most efficient and accurate method for modeling 1D continuum elements, i.e. continuum rods, is identified.
The challenges in modeling a 2D (fabric) continuum media are investigated in E2.
The case studies show how the proposed unified modeling framework and software package help in deriving simple Lagrange EOM for hybrid systems.
Where applicable, unit quaternions are used to model the systems since a rotation larger than 180 [deg] is not observed in our test cases.

**Dynamics of A Continuum Appendage**

[See the code for this section here.](https://github.com/hadisdt/TMTDyn/tree/master/Samples/Rods/1.%20STIFF-FLOP)

**STIFF-FLOP Continuum Appendage**

A STIFF-FLOP (STIFFness controllable Flexible and Learn-able manipulator for surgical OPerations) module (Fras et al. 2015) is a pneumatic continuum appendage (figure below).
Earlier tests show their high repeatability and negligible performance change due to aging and fatigue.

![STIFF-FLOP Structure](http://smhadisadati.com/wp-content/uploads/2019/06/struct.png)

The manipulator is made of silicone elastomer (Ecoflex 50 from Techsil) and selective actuation of the three braided pneumatic chamber pairs (6 chambers in total) via separate electronic proportional micro pressure regulators (Camozzi K8P) provides 3-DOF (one axial elongation and two side-bendings) of the appendage tip (figure below).

![STIFF-FLOP DOF](http://smhadisadati.com/wp-content/uploads/2019/06/dof.png)

The first chamber pair is placed along the manipulator "+y"-axis with 120 [deg] offset from the other pairs.
Chambers in each pair have about 40 [deg] polar offset with each other ("phi_{po} = 20" [deg] with respect to their symmetry line).

The pressure regulators are connected to a compressor (BAMBI MD Range Model 150/500) and controlled via a data acquisition (DAQ) board (National Instruments Inc. NI-DAQmx USB-6411) and its control software.
A control diagram for this study is presented in figure below.

![STIFF-FLOP control](http://smhadisadati.com/wp-content/uploads/2019/06/control.png)

An ATI Mini40 6-axis force sensor is mounted at the appendage base and an ATI Nano17 6-axis force sensor is connected at the manipulator tip to measure the external loads at the appendage tip ("f_{l_t}").
Sequences of the experiments with and without tip external loads are shown in figure below.

![STIFF-FLOP seq](http://smhadisadati.com/wp-content/uploads/2019/06/seq.png)

The measured and identified structural parameters of the experimental setup are presented in Table below.

![STIFF-FLOP table](http://smhadisadati.com/wp-content/uploads/2019/06/table1.png)

**Modeling Assumptions & Program Input**

Each STIFF-FLOP module has 3 pairs of braided pneumatic actuators so we set "p_{2i-1}=p_{2i}" for the three input pressures with index "i in [1,3]".
Their resulting axial force is "f_{u}=Sigma_{i=1}^6 p_i a_{p}" and the vector of bending/torsion is "tau_{u}=Sigma_{i=1}^6 p_i a_{p} r_{{O}_i}x [0,0,1]", where "r_{p}" and "a_p = pi r_p^2" are the pneumatic chamber inner radius and area.

Links are considered as EB beams with linear elasticity "K_epsilon={diag}(a_{c}[G,G,E])" and "K_alpha={diag}([E,E,G]).{diag}(J)" which are diagonal stiffness matrices associated with strains ("epsilon") and curvatures/torsion ("alpha") respectively, in the "d_i" frame. Here, "E" and "G = E/3" are the material elasticity and shear modulus, "J = pi/4(r_{a_2}^4-r_{a_1}^4-6r_{p}^4).[1,1,2]-a_{p} {diag}(r_{O}.r_{O}')" is a "1 x 3" vector consisting of the cross-section second moments of areas.
"r_{O}" is a matrix of which rows are position vectors of the chambers in the manipulator cross-section plane as

![eq.57](http://smhadisadati.com/wp-content/uploads/2019/06/eq57.png)

where "r_{o}" is the radial offset of the chambers from the center.

The finite length or infinitesimal length masses are assumed to be cylinders which are attached to the point of interests, e.g. joint in discretized methods, at their COM.
As a result, we have a symmetric distribution of mass in the body fixed local frames.
For ROM the model we assume a hollow disk with differential moment of inertia "I_m=diag( (r_{a_2}^2+r_{a_1}^2) [1/4,1/4,1/2]) dm_2)", where "{d}m_2=m_2/l_{m_2} ds".
For discretized methods we have "I_m=diag(m_2 ((r_{a_2}^2+r_{a_1}^2) [1/4,1/4,1/2]) + (l_{m_2}/n_d)^2 [1/12,1/12,0])".
The effects of actuation chambers are neglected here.

The four modeling assumptions presented in figure below

![Rod models](http://smhadisadati.com/wp-content/uploads/2019/06/rods.png)

are implemented using the "TMTDyn" package as in the Tables below.

![ROM-SRL](http://smhadisadati.com/wp-content/uploads/2019/06/rom-srl.png)

![EBR-EBA](http://smhadisadati.com/wp-content/uploads/2019/06/ebr-eba.png)

The properties of these models and the abbreviation used to describe each are presented in Table below.

![Model states](http://smhadisadati.com/wp-content/uploads/2019/06/states.png)

**Numerical Integration Mid-step Function**

An intermediate step is applied in the numerical integration to account for the material hyper-elastic deformation as "r^=r/sqrt(|epsilon_3|)" for all radii, "l^=|epsilon_3| l" for link lengths and "E^ or G^=E or G/|epsilon_3|", except for "r_p" which remains constant due to the dense braid constraint ("braiding lead angle = pi/2") and in calculating "f_g" which is independent of the cross-section deformation.
"|epsilon_3|" is the rod mean axial stretch which is "int_{s=0}^{l} xi_{3} ds" for ROM model, where "xi_{i_3}=sprdmp(i).dl".
For SRL and EBR models we have "Sigma_{i=1}^{n_d} epsilon_{i_3}", where "epsilon" is a part of system total states ("Z").
The same relation is valid for the EBA model, but "epsilon_{i_3}=sprdmp(i).dl" is the linking EB beam lengths.

In addition, the force and moment due to input pressure "f_{u_p},tau_{u_p}" needs to be updated during the simulation.
The code to implement these considerations is provided in "int_mid_step.m" module.
We introduce some symbolic variables in "par.sym" for "|epsilon_3|,f_{u_p},tau_{u_p}" and update their corresponding values in "par.var" in "int_mid_step.m" module.


