# Calculating components

## Black holes - Schwarzschild

## Cosmology - FRW


***

Tensors are specified by their name and index configuration, using the abbreviations dn and up to indicate covariant and contravariant indices, respectively. For instance, the Ricci tensor could be referenced  

R(dn,dn) (= Rab), R(up,dn) (= Rab), R(bup,bdn) (= R(a) ), (b)
 
where the last example uses the labels bup and bdn to reference the components of the Ricci tensor in terms of a basis rather than metric coordinates.  

Three commands are used most frequently within a GRTensorIII session: 

grcalc calculates the components of tensors;

grdisplay displays the components;

gralter applies simplification routines to tensors;

Thus, to calculate the covariant Ricci tensor for the predefined Kerr metric, we might use the command sequence

> qload ( kerr ):  
> grcalc ( R(dn,dn) ):  
   Calculating g(dn,dn,pdn) for kerr ...  Done.  
   Calculating Chr(dn,dn,dn) for kerr ...  Done.  
   Calculating detg for kerr ...  Done.  
   Calculating g(up,up) for kerr ...  Done.  
   Calculating Chr(dn,dn,up) for kerr ...  Done.  
   Calculating R(dn,dn) for kerr ...  Done.  

> grdisplay ( R(dn,dn) ):  

*For the kerr spacetime:  
Covariant Ricci*

Rrr =−a2􏰂r2−r2sin(θ)2+2r2cos(θ)4−3r2cos(θ)2+2r2sin(θ)2cos(θ)2+a2cos(θ)4

− a2 cos( θ )2 + a2 cos( θ )2 sin( θ )2􏰃 􏰈􏰂􏰀−1 + cos( θ )2􏰁 ( r2 − 2 m r + a2 ) 􏰀r2 + a2 cos( θ )2􏰁2􏰃

Rθθ =...etc.

At this point, since no simplifications of the results have been applied, the components of Rab
are not obviously zero as we would expect. The following commands are needed:

> gralter ( R(dn,dn), trig ):  
> grdisplay ( R(dn,dn) ):  

*For the kerr spacetime:  
Covariant Ricci  
R(dn,dn) = All components are zero*

The first command applies trigonometric simplification to the components of R(dn,dn). Upon using grdisplay(), we see that the the simplification has indeed reduced the components to zero.  

Note that for a more complicated metric, it may be the case that it is better to carry out the computation in stages. That is, we can first calculate the Christoffel symbols and apply
simplifications, then the Ricci tensor, and finally, for instance, the Ricci scalar.  

A number of alternate simplification routines exist within gralter(), including trigonometric, radical, expansion and factorization techniques. The command grmap() can also be used to apply
any Maple function to the components of a tensor.
 
The commands listed in this Section are described in more detail in Booklet C: Calculat- ing tensor components. The calculation of objects in a coordinate basis is described in Booklet E: Bases and tetrads.