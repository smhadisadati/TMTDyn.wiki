**A Simple Example**

As an example, a simple single-segment beam in planar motion (2-DOF: a bending about y-axis "theta_1" and an elongation along the backbone "l") of a beam with a single element ("n_d=1" for SRL, EBR, and EBA) or expressed with a first order polynomial ("n_r=1" for ROM). is used to showcase the use of "TMTDyn" package in modeling a continuum beam based on the four presented models in [Sadati et al. 2019](https://www.researchgate.net/publication/332980482_Reduced_Order_vs_Discretized_Lumped_System_Models_with_Absolute_and_Relative_States_for_Continuum_Manipulators_Author_Names_Omitted_for_Anonymous_Review).
Figure below shows these modeling assumptions.

![Our simple example](http://smhadisadati.com/wp-content/uploads/2019/06/rods.png)

We refer to this example as "our simple example" in the rest of this section.
The figure below presents the parameters of our simple model.

![Our simple example](http://smhadisadati.com/wp-content/uploads/2019/06/simp.png)

**System Declaration**

The following table shows the different elements of the package text-based user-interface.

![Interface 1](http://smhadisadati.com/wp-content/uploads/2019/06/interface1.png)
![Interface 2](http://smhadisadati.com/wp-content/uploads/2019/06/interface2.png)
![Interface 3](http://smhadisadati.com/wp-content/uploads/2019/06/interface3.png)

The interface of our package, or more broadly a HLL or DSL, need to be fluent, i.e. it has a human language-like flow.
Properly named elements and utilizing a human language-like structure are the necessary considerations to this end.
Use of method completion, where suggestions are provided to complete a syntax, or a dynamic language environment, where an agent can interpret the intention of the user from a less strict syntaxes structure, are the more advanced steps toward a fluent user interface.
While method completion and dynamic language are not implemented in the current step of our package development, we have tried to use proper names and develop a sensible structure based on standard interpratation of kinematics of a multi-link mechanism, e.g. similar to DH (Denavit–Hartenberg) parameters.
As a result, basic knowledge about the kinematics and dynamics of multi-link mechanisms is helpful with understanding the implemented user-interface.

The package control parameters, and the system properties (geometrical, inertial and stiffness) and inputs (actuator inputs, external loads) are described in "system.m" file, using a text-based High Level Language.
The HLL inputs are Matlab structure variables that store the package control parameters ("par"), properties of the simulation environment ("world"), and a dynamic system consisting of bodies ("body"), joints ("joint"), mesh elements from a CAD (Computer Aided Design) file ("mesh"), and external loads ("exload").
We continue with our simple example to show how different elements of the package user-interface can be used.
The fields, types, input options, default values, and suggested unit for these structure variables are explained in detail in the above tables.
Then different modules are called respectively based on the package control parameters "par".
These modules derive the EOM ("tmt_eom_derive(...)"), solve static equilibrium ("equil(...)"), perform linear modal analysis ("modal(...)"), simulate the system dynamics ("dyn_sim(...)"), present and record simple animation of the system geometry and motion ("anim(...)"), and perform user-provided post processes on the results ("post_proc(...)").

"par" contains the package control ("par.anim," "par.mov, par.derive, par.fun, par.mex, par.equil," "par.modal, par.dyn, par.nint") and modeling ("par.sym," "par.var") parameters. 
The modeling parameters, e.g. system dimensions, can be set to numeric values or symbolic variable, stored in "par.sym".
It is possible to vary the symbolic values, stored in "par.sym", after deriving the system EOM to provide flexibility.
The numeric values remain constant speeding up the derivation, function optimization/generation and simulation processes.
"par.sym" is considered as an input for the generated functions from derived EOM.
"par.var" contains the numeric values for "par.sym" to be set after EOM derivation, e.g. for numerical simulation.
For example, if we want to derive the EOM for our simple example which gives us flexibility to change the structural parameters ("l_0, m_1, I_1"), input ("f_{u_3},tau_{u_2}"), or control ("u_{c_z},u_{c_theta}") values later, we can use the following syntax in Matlab language

![Eq. 44](http://smhadisadati.com/wp-content/uploads/2019/06/eq44.png)

Then "par.var" stores the numeric values for "par.sym" that can be changed before or during numerical simulation.

"world.g" stores the gravity vector as "[g_x,g_y,g_z]".
It is "world.g=[0,0,-9.81]" in the case of our simple example.
"body", "joint", and "exload" store the system structural parameters.
Assume a system with "n_m" different bodies or body sets ("body"), "n_j" joints or joint sets ("joint"), and "n_l" external loads ("exload").
A single "joint" or "exload" my describe a set of "n_d" elements with similar properties, which we call a mesh.
Series of links with relative DOFs, nodes with absolute DOFs, and any arbitrary interconnections between the nodes in a mesh are possible.
A "joint" with "rom" field defines a continuum rod modeled with ROM.
A mesh geometry cannot be defined with a ROM "joint".
Our simple example has a "body" ("n_m=1"), a "joint" ("n_j=1") in the case of ROM, SRL, and EBR, or two joints ("n_j=2") in the case of EBA.
The two joints for the EBA model is to define the body absolute DOF as well as the Euler-Bernoulli beam connecting it to the ground.
We can assume an external load "exload" at the tip too ("n_l=1").

The first "joint" that is connected to a "body" is a member of the Main Kinematic chain (MK).
Any other "joint" connected to a body is a compliant element (if "spring", "damp", or "input" fields are defined) or a geometric constraint (if "fixed" field is defined).
A "body" that is connected to a mesh "joint" defines the inertial properties of the mesh elements.
An alternative way to define a mesh body is importing a mesh CAD file.
The "mesh" structure stores the CAD file name, a "body" field to be assigned to the mesh nodes, and two "joint" fields to define the bodies absolute DOFs (with respect to reference frame) and to assign to the mesh edges.
To generate a mesh geometry with a ROM "joint", a "mesh" with such joints can be defined to assign to a CAD file imported geometry.
Brief descriptions for the fields in each structure variable are provided below.
We use SI units throughout this paper.

"body" has the following fields.
"m" is the body mass, "I" is the "3 x 3" inertia matrix, ".l_ com" is the COM position vector, and "tip" is the link tip position vector, both in local frame.
If a "body" describes a mesh with "n_d" elements, each of the above fields can have different values for each mesh elements.
A "n_d x 1" column vector is assigned to each parameter that each row stores the value for a mesh element with corresponding row number.
We follow the convention throughout this paper, that individual values for mesh elements are stored in a different column of a vector or matrix, except for "I" that becomes a "3 x 3 x n_d" cube variable.
For our simple example we can write

![Eq. 45](http://smhadisadati.com/wp-content/uploads/2019/06/eq45.png)

where "eye(3)" is a Matlab function that generates a "3 x 3" unit matrix.
In case of ROM continuum elements, all the fields present differential values with "per unit length" unit.
"n_m" is the total number of bodies defined, "i_m" is their unique numerator, and "n_{md}" is the total number of masses defined in the system.

"joint" describes the system geometric connections and defines one of the following: i) system DOFs if being a member of MK, ii) a continuum ROM element if it contains "rom" filed and is in MK, iii) a compliant connection, e.g. spring, viscous damper, or actuator input, if not being a member of MK and contains any of "spring", "damp", or "input" fields, iv) a geometric constraint if the "fixed" field is defined and "joint" is not in MK.
It can define a mesh too if it is connected to multiple instances of a "body", in any of the above cases, except for a ROM "joint".

"joint" has the following fields.
"rom" defines if the "joint" is a ROM link.
"rom" has one filed "order" setting the ROM polynomial order ("n_r") that should be defined (SBD).
If the ROM with a 1st-order polynomial is considered to model our simple example, we write

![Eq. 46](http://smhadisadati.com/wp-content/uploads/2019/06/eq46.png)

Otherwise, we do not need to define it.

"first" and "second" are "1 x 2" or "1 x n_d+1" row vectors defining the "body" number and instance/axial location that the "joint" ends are connected to.
The first element of the row defines the "body" number.
Either of the ends should be connected to a single "body".
In the case of a "1 x 2" vector, i) the second element defines the ROM continuum beam length, if "joint" is a ROM (has "rom" field) in MK, ii) it is axial location of contact on the continuum beam, if "joint" is not in MK and the target body is a ROM, or iii) it is the instance of the "body" that the "joint" is connected to if "joint" is not in MK and the target "body" is not ROM.

There is a single joint in our simple example that connects the beam to the ground.
As in Appendix 4, we can leave "joint(1).first" undefined since its default value is zero, i.e. the joint first end is connected to the ground.
For the joint other end, depending on the chosen modeling approach, we write

![Eq. 47](http://smhadisadati.com/wp-content/uploads/2019/06/eq47.png)

In the case of a "1 x n_d+1" vector, i) the "joint" creates a mesh with "n_d" elements if "joint" is in MK, and ii) it connects to instances of the body defined in "2:n_d+1" elements if "joint" is not in MK.
"joint" cannot be a ROM when defining a mesh.
Leaving these fields completely empty (fields' default value) means connecting to the reference frame (ground), and if a scalar is assigned, the first instance of the "body" is used.
"first" and "second" must have the same number of elements, if both are defined and their assigned vectors have three or more elements.

Each "joint" can define "n_t" number of consecutive transformation between its ends that are defined in the "tr" field.
Each "tr" has a translation followed by a rotation pair defined in "trans" and "rot" fields with zero default values.
"trans" is a "1 x 3" position vector in local frame.
"rot" can be i) a principal axis and rotation set defined as elements of a "1 x 2" vector respectively (eg. "[2, theta]" defines a rotation of "theta" around local frame "y"-axis), ii) a "1 x 3" vector defining the axis of a unit quaternion ("Q_r"), iii) a non-unit quaternion "1 x 4" vector if the first element is "inf", or iv) an angle-axis "1 x 4" vector, if the first element is any other number, with the first element as the angle (cannot handle DOF).

"trans" and "rot" can define a fixed transformation, if their elements are set to numeric values, or a free DOF, if set to "inf".
The properties for each DOF are defined in a "dof" field with zero default value.
"n_h" is the number of DOF definitions and "n_q" is the total number of states (generalized coordinates) in a system.

In the case of SRL, EBR, and EBA there are two transformations ("n_t=2") for the "joint" in our simple model, one the axial transformation of "l_0" and one the shears and bending DOFs.
However, the way the DOFs are defied is the key element that distinguishes between the four presented kinematic models.
For the SRL case, we have transformation "epsilon_0" along local "z"-axis, followed by a rotation "alpha_{0_2}" around reference frame "y"-axis,

![Eq. 48](http://smhadisadati.com/wp-content/uploads/2019/06/eq48.png)

The EBR case is similar but with a translational strain "epsilon_0" along local "z"-axis, followed by a bending strain "alpha_{0_2}" around reference frame "y"-axis,

![Eq. 49](http://smhadisadati.com/wp-content/uploads/2019/06/eq49.png)

The EBA defines the general translation and rotation (expressed with quaternions) of a free mass in 2D space,

![Eq. 50](http://smhadisadati.com/wp-content/uploads/2019/06/eq50.png)

Note that a unit quaternion is used, resulting in a system with three DOFs "[x_1,z_1,Q_{r_2}]".
Alternatively, a non-unit quaternion can be used as "joint(1).tr(1).rot=[inf,0,inf,0];" resulting in a system with four DOFs "[x_1,z_1,Q_{0_1},Q_{r_{1_2}}]".

In the ROM case, "join" have only one transformation ("n_t=1") that defines the free directions of the curvilinear frame

![Eq. 51](http://smhadisadati.com/wp-content/uploads/2019/06/eq51.png)

Here, unit or non-unit quaternions should be used to define the curve bending/torsional DOF.
Similar to the EBA case, the system may have three or four DOFs depending on our choice of quaternion representation of rotation.

"dof" has the following fields mostly with zero default values: initial value ("init"), initial values axial location for a ROM "Joint" ("init_s"), elastic properties in "spring" (spring coefficient("spring.coeff"), spring initial value ("spring.init"), and initial compassion ratio ("spring.compr")), active direction ("dir"), damping properties in "damp" (viscous damping coefficient ("damp.visc") and damping power ("damp.pow")), and direct actuator input ("input").
The spring/damping/input elements act in parallel to the DOF (having the same displacement).
If the "spring.init" is set to "nan", this value is assigned automatically based on the system initial configuration (system DOFs' initial value).

"dir" sets the active direction of these elements, not the DOF itself.
It can be a vector setting the active direction for each of the local frame directors individually, or be a scalar and assign the same feature to all the directions.
The former feature can be used to model soft contacts with a surface where the contact point moves along the surface, e.g. bouncing of a ball on a surface while it can freely move parallel to the surface.

In the case of our simple example, all the models have three DOFs with initial value "0".
It is also bidirectional without a compression ratio.
So we can leave most of the "dof" elements undefined.
The beam stiffness acts in parallel to these states for SRL and EBR models, where for the elements in "q" with the order that they are appeared in "tr(1)", we have

![Eq. 52-1](http://smhadisadati.com/wp-content/uploads/2019/06/eq52-1.png)
![Eq. 52-2](http://smhadisadati.com/wp-content/uploads/2019/06/eq52-2.png)

The above syntax changes slightly for EBA model where there is no physical stiffness and damping that act parallel to the system states.
So we leave all the elements of "joint(1).dof(1)" undefined.

For a ROM "joint", "init" is a matrix with 3 rows, for the 3-value Cartesian location of a point at an axial location defined by "init_s", and an unlimited number of columns, the number of points along the axis which is equal to the number of "init_s" elements.
An inverse problem is solved in the "check.m" file to find proper initial values for the coefficients of a "n_r"-order polynomial that passes through all these points.
An initially curved beam can be defined as a ROM body by setting proper values for the "init" and "init_s" fields.

In the case of our simple example with ROM, we leave all the elements of "joint(1).dof(1)" undefined except for the initial condition in the case of ROM.
Any number of points along the beam can be used to define the initial shape of the polynomial curve.
As a general rule, we may use "(1:n_r)l_m" for initially straight curve as

![Eq. 53](http://smhadisadati.com/wp-content/uploads/2019/06/eq53.png)

where the 1st and 3rd DOFs remain zero along the curve initial shape.
The code automatically adds the base point "rho_{(s=0)}=[0,0,0]" to the above set of points.

A "joint" defines a mesh by assigning matrices and vectors with "n_d" rows to its fields, except for a ROM "joint".
All instances of a mesh "joint" have the same "tr" but can have different DOF properties.
This is possible by setting the "dof" subfields to matrices with "n_d" rows.

A "joint" in MK does not need any definition for a transformation regarding the connection to the "second" body frame.
In the case of MK, the "second" body local frame is assumed to be attached to the joint itself.
"tr2nd" defines such transformation with respect to the "second" body local frame if "joint" is not in MK.
We name these "linking" "joints".
They have the same fields as "tr" but cannot have "inf" elements, i.e. define any new DOFs.
A linking "joint" can have "dir", "spring", "damp", and "input" fields as stated above.
A linking "joint" can define an elastic Euler-Bernoulli beam by assigning six-column vectors/matrices to these fields.
The six columns correspond to "[xi,zeta]" states of an Euler-Bernoulli beam.

"spring.init" values can be set to "nan" for a linking EB beam.
By default, such a beam is defined along the "z"-axis of the frame defined by "tr".
Alternatively, a new right-hand orthogonal frame is calculated using the aforementioned "z"-axis and the director axis defined in "xaxis" field.
The matrices assigned to these fields can have "n_d" rows, to define and/or assign different values to elements of a mesh "joint".
If a row vector is assigned for a mesh "joint", same values are assigned to all the mesh elements.

For our simple example, in the case of EBA, an Euler-Bernoulli beam connects "m_1" ("joint(2).second=1") to the ground (there is no need to define "joint(2).first" element.).
This is defined using a linking "joint(2)" as

![Eq. 54-1](http://smhadisadati.com/wp-content/uploads/2019/06/eq54-1.png)
![Eq. 54-2](http://smhadisadati.com/wp-content/uploads/2019/06/eq54-2.png)

Note that, although the model is a planar model, we defined the linking beam "joint" as a 3D link.

A ROM joint is similar to a linking "joint" in having the above fields and definition of an Euler-Bernoulli beam with a few differences.
The assigned values for a ROM "joint" should have the same number of columns as the order of the ROM polynomial.
Also, "spring.init" values should not be set to "nan", neither a mesh can be defined for a ROM "joint".
In the ROM case for our simple example, the same fields as in the above equation are defined for "joint(1)".

Finally, "refbody", "fixed", and "control" define the reference frame in which the constraint is defined, constrained directions, and their desired control value.
"refbody" is assigned similar to "first" or "second" fields of a "body" element.
The constraint is defined in the local frame of the "body" which is defined by "refbody".
If "refbody" is not defined, the constrained are defined in the reference frame.
When a ROM "body" is set as "refbody", the axial position of the local frame should be provided or the tip location is assumed to be the default position of the body local frame (see Appendix 4).

"fixed" accepts a boolean vector and a geometric constraint is defined for each direction that is set to 1.
A "1 x 3" vector can be used to constrain local Cartesian directions ("[x,y,z]") or a "1 x 6" vector to constrain the different states of an EB beam ("[alpha,epsilon]").
This does not override the "spring", "damp", or "input" fields for the constrained directions.
The dynamic actions associated with the compliant elements parallel to the constrained directions should result in zero.
A spring and damper in parallel to these directions act as PD control terms to minimize the numerical simulation errors in satisfying the constraints.

"control" can be set to a symbolic variable and then updated during the simulations with the desired acceleration (since EOM is of 2nd differential order) of the constrained geometry.
Setting it to zero (its default value) fixes the constraint.
It is useful for designing a Jacobian nonlinear controller.
The "dir" field is ignored for constraints.
Also "fixed" field is ignored for a ROM "joint".

For the constrained dynamic model, we need to define a constraint "joint" ("joint(3)" for ROM, or "joint(2)" for SRL, EBR, and ROM) that defines a constraint between the beam tip ("body(1)") and the ground and controls the tip vertical position "z_1" and angle "theta_1" as

![Eq. 55](http://smhadisadati.com/wp-content/uploads/2019/06/eq55.png)

where "u_c" is the control term, e.g. PID term, to be updated in the "int_mid_step.m" file for each time step during the numerical simulation.

An alternative way to define a complex geometry is importing a CAD mesh file with extension "iges" or "stl".
The "mesh" structure has a "file_name" to store the CAD file name, "tol" to set the points' overlap tolerance of the CAD file, "tr" to set initial position and orientation of the imported body, a "body" and two "joint" sub-structures with the same fields as stated before.
A "body" is assigned to each node of the CAD file that at least two edges are attached to it.
Nodes that are only attached a single edge are assumed fixed connecting points with the ground.
Each "body" has absolute DOFs, described in "mesh.joint(1)".
A linking "joint" is assigned to each edge of the CAD file based on "mesh.joint(2)".
The CAD-file coordinates transform based on "tr" filed and then used to define the initial condition of the imported elements.
The links are numbered based on the order of extracted lines from the CAD file and overlapping of the nodes.
Hence, it is hard to predict the assigned numbers to the links and masses.
A plot is shown at the end of the importing process with labels showing the assigned mass numbers.

The imported "bodies" will be added after all the previously defined "body" instances, hence their labels may start with numbers greater than 1.
The imported "joints" will be added before all the previously defined joints to satisfy our definition of MK "joint"s.
The import process is handled in the "mesh_import.m" file.
The file return structure vectors for created "body" and "joint" instances.
Only one "mesh" element can be defined (one CAD-file can be imported) at the moment.

External loads on the system are defined in "exload".
"n_l" is the number of defined external loads.
"exload" has "exbody", "refbody", and "ftau" fields.
"exbody" defines the exerting body number and the body instance, in case of a mesh, or axial location of the external load, in case of a ROM body.
"exload" can define a set of loads if a matrix with multiple rows is assigned to "exbody", the same as defining a mesh with a joint that is explained earlier.
The exerting point location in the local frame is defined by the "trans" and "rot" fields.
The external force is defined as a "1 x 6" vector, in the form of "[f,tau]_l", in the "ftau" field.
"ftau" elements can be set to symbolic parameters and later updated in the "int_mid_step.m" file during the simulation steps.
"ftau" is measured in the local frame of the "body" which is defined by "refbody" (similar to a constraint "joint").
If "refbody" is not defined, "ftau" is then measured in the reference frame.
When a ROM "body" is set as "refbody", the axial position of the local frame should be provided or the tip location is assumed to be the default position of the body local frame (see Appendix 4).

The external tip load in our simple example are exerted at "body(1)" but is defined in the reference frame.
We may define it as

![Eq. 56](http://smhadisadati.com/wp-content/uploads/2019/06/eq56.png)

Most of these fields can be left undefined or empty.
The "check.m" module assigns the default values, formats the input matrices, and performs some simple complication checks for the parameters.
For a complete explanation of the above fields, and their acceptance and default values see the above tables.
Examples of different hybrid systems are provided later to clarify the application of the HLL and text-based user interface.
The inputs are then passed to the "tmt_eom_derive.m" module to derive the system TMT EOM.
After calling the "mesh_import.m" and "check.m" modules, the code proceeds to derive the system TMT EOM and generate optimized Matlab, C-mex, and/or C functions.
