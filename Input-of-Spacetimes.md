# Input of spacetimes
Spacetimes are specified within GRTensorIII through use of the makeg() facility. They can be entered in the following forms:

**Metric**, gab A n × n symmetric matrix;

**Line element** An equation of the standard form ds2 = . . .;

**Non-holonomic basis** A set of basis vectors (covariant or contravariant) with an inner product;

**Null tetrad** As described by the Newman-Penrose formalism.

As an illustrative (but computationally trivial) example, we consider the twisting Einstein- Maxwell solution described on p. 135 of Kramer, et al. [1],

2 􏰄a dy 􏰅􏰆 􏰄a dy 􏰅􏰇 kds = −2 x du− (a+1)x dt+a(tdx+dy)/x+f(t) x du− (a+1)x  
+ (dx2 + dy2)(t2 + 1)/2x2,

We can enter this metric directly in this form using makeg(), giving it the name ‘sm’:

*In Maple worksheets the following prompts will appear in dialog boxes. In the example here we show the responses in command-line mode.*  

> makeg ( sm ):
   Makeg 2.0:  GRTensorIII metric/basis entry utility
   To quit makeg, type ’exit’ at any prompt.
Do you wish to enter a 1) metric [g(dn,dn)],  
                           2) line element [ds],  
                           3) non-holonomic basis [e1...e4], or  
                           4) null tetrad [l,n,m,mbar]?  
> 2:
   Enter coordinates as a LIST (e.g.  [r,theta,phi,t]):
> [ t, x, y, u ]:  

Enter the line element using ’d[coord]’ to indicate differentials. (for example, r^2*(d[theta]^2 + sin(theta)^2*d[phi]^2)
[Type ’exit’ to quit makeg]
ds^2 =

> 1/k*(-2*(x^a*d[u] - d[y]/((a+1)*x))*(d[t] + a*(t*d[x]
   + d[y])/x + f(t)*(x^a*d[u]-d[y]/((a+1)*x))) + (d[x]^2 +
   
   d[y]^2)*(t^2+1)/(2*x^2)):

*Note that in the above expression the coordinate differentials are labeled using the variables d[coordinate], allowing the line element to be entered in exactly the form that it is given in [1]. The output from makeg is:*

2 dtdy xadtdu 􏰄1t2 11􏰅 2 atdxdy ds =2k(a+1)x−2 k + 2kx2 +2kx2 dx +2k(a+1)x2  
xaatdxdu 􏰄 a f(t) 1t2 11􏰅 2 −2 kx + 2k(a+1)x2 −2k(a+1)2x2 + 2kx2 + 2kx2 dy  
􏰄 xaa xaf(t) 􏰅 (xa)2f(t)du2 +2 −kx+2k(a+1)x dydu−2 k  
   makeg completed.  
*The parameter values can now be set for the particular Type-III case studied by Siklos and MacCallum [2] (referred to in [1] on p. 135):*  

> a := 1/2:  k := -32/(78*lambda):  f(t) := (13*t^2+17)/32:

*For this metric, we calculate the (rather uninteresting, in this case) components of the Ricci tensor:*

> grcalc ( R(dn,dn) ):  
> grdisplay (   ):

For the sm metric:
00−131 39√x
                      0 Rab =  13 1
39 t
−39t2+1 32 x2
8x 16
−13 t 16x2
       −8x
13 t −16x2
65 5+t2 −192x2
32√x  13 5+13t2  −128 √x 
          39√x
16 32 x 128 x 256
39 t −13 5+13t2 √√
39x(13t2+17)

*The specification of metrics and bases is described more fully in Booklet B: Specifying space- times. The grcalc(), gralter() and grdisplay() commands are the subject of Booklet C: Calculating tensor components.*