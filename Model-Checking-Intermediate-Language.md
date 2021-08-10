# Model Checking Intermediate Language (Draft)

The Model Checking Intermediate Language (MoChIL, for short) is an intermediate language meant to be a common input and output standard for model checker for finite- *and* infinite-state systems.


## General Design Philosophy

MoChIL is an extension the SMT-LIB language with new commands to define and verify systems.
It allows the definition of (finite or infinite-state) multicomponent synchronous reactive systems.
It also allows the specification and checking of state invariants and transition invariants, possibly under fairness conditions on input values. 

It assumes a linear notion of time and hence has a standard trace-based semantics.

Each system definition:
* is parametrized by a state signature, a sequence of sorted variables;
* can contain internal state variables;
* is hierarchical: may include (λ applications) instances of previously defined systems as subsystems;
* may be associated to (proved) state invariants (one-state properties) and transition invariants (two-properties);
* may be abstracted by its associated properties.

Formally, a transition system _S_ is a pair of predicates of the form

_S = (λ **s**:**σ** I[**s**], λ **i**:**δ**, **o**:**τ**, **s**:**σ**, **s'**:**σ** T[**i**,**o**,**s**,**s'**])_

where

* _**i** = (i<sub>1</sub>, ..., i<sub>m</sub>)_ is a tuple of _input variables_ of type _**δ** = (δ<sub>1</sub>, ..., δ<sub>m</sub>)_

* _**o** = (o<sub>1</sub>, ..., o<sub>n</sub>)_ is a tuple of _output variables_ of type _**τ** = (τ<sub>1</sub>, ..., τ<sub>n</sub>)_

* _**s** = (s<sub>1</sub>, ..., s<sub>p</sub>)_ and _**s'** = (s<sub>1</sub>', ..., s<sub>p</sub>')_ are two tuples of _state variables_ both of type _**σ** = (σ<sub>1</sub>, ..., σ<sub>p</sub>)_

* _I[**s**]_ is the system's _initial state condition_ expressed as an SMT-LIB formula over the state variables **s**.

* _T[**i**,**o**,**s**,**s'**]_ is the system's _transition relation_ expressed as an SMT-LIB formula over the input variables **i**, output variables **o**,  state variables **s**, and _next_ state variables **s'**.

## Supported SMT-LIB commands

SMT-LIB is a command-based language with LISP-like syntax designed to be a common input/output language for SMT solvers.

MoChIL adopts the following SMT-LIB commands:

* <tt>(declare-sort _s n_)</tt>

  Declares _s_ to be a sort symbol (i.e., type constructor) of arity _n_.
  Examples:
  ```scheme
  (declare-sort A 0)
  (declare-sort Set 1)
  ; possible sorts: A, (Set A), (Set (Set A)), ...
  ```

* <tt>(define-sort _s_ (_u<sub>1</sub> ⋅⋅⋅ u<sub>n</sub>_) _τ_)</tt>

  Defines _s_ as synonym of a parametric type _τ_ with parameters _u<sub>1</sub> ⋅⋅⋅ u<sub>n</sub>_.
  Examples:
  ```scheme
  (declare-sort NestedSet (X) (Set (Set X)))
  ; possible sorts: (NestedSet A), ...
  ```

* <tt>(declare-const _c σ_)</tt>

  Declares a constant _c_ of sort _σ_.
  Examples:
  ```scheme
  (declare-const a A)
  (declare-const n Int)
  ```

* <tt>(define-fun _f_ ((_x<sub>1</sub> σ<sub>1</sub>_) ··· (_x<sub>n</sub> σ<sub>n</sub>_)) _σ  t_)</tt>

  Defines a (non-recursive) function _f_ with inputs _x<sub>1</sub>_, ..., _x<sub>n_ 
  (of respective sort _σ<sub>1</sub>_, ..., _σ<sub>n</sub>_), output sort _σ_, and body _t_.

* <tt>(set-logic _L_)</tt>

  Defines the model's _data logic_, that is, the background theories of relevant datatypes
  (e.g., integers, reals, bit vectors, and so on) as well as the language of allowed logical constraints 
  (e.g., quantifier-free, linear, etc.).


## MoChIL-specific commands

### Enumeration declaration

<tt>(declare-enum-sort _s_ (_c<sub>1</sub> ⋅⋅⋅ c<sub>n</sub>_))</tt>

Declares _s_ to be an enumerative type with (distinct) values _c<sub>1</sub>_, ..., _c<sub>n</sub>_.

### System definition command

<tt>(define-system _S_</tt><br>
<tt>&nbsp; ((_i<sub>1</sub> δ<sub>1</sub>_)  ⋅⋅⋅ (_i<sub>m</sub> δ<sub>m</sub>_)) ; input vars </tt><br>
<tt>&nbsp; ((_o<sub>1</sub> τ<sub>1</sub>_) ⋅⋅⋅ (_o<sub>n</sub> τ<sub>n</sub>_)) ; output vars</tt><br>
<tt>&nbsp; ((_s<sub>1</sub> σ<sub>1</sub>_) ⋅⋅⋅ (_s<sub>p</sub> σ<sub>p</sub>_)) ; current state vars</tt><br>
<tt>&nbsp; (_sub<sub>1</sub> ⋅⋅⋅ sub<sub>k</sub>_) ; subsystems</tt><br>
<tt>&nbsp;&nbsp; _I_ &nbsp;&nbsp; ; initial state condition</tt><br>
<tt>&nbsp;&nbsp; _T_ &nbsp;&nbsp; ; transition relation</tt><br>
<tt>)</tt>

where

* _S_ is the system's identifier;
* each _i<sub>i</sub>_ is an input variable of sort _δ<sub>i</sub>_;
* each _o<sub>i</sub>_ is an output variables of sort _τ<sub>i</sub>_;
* each _s<sub>i</sub>_ is a current state variables of sort _σ<sub>i</sub>_;
* the system's next state variables are not provided explicitly but are denoted by convention as primed versions of the current state variables (_s<sub>i</sub>'_ for each _i_);
* each _sub<sub>i</sub>_ has the form <tt>(_S<sub>i</sub>_ (_x<sub>i<sub>1</sub></sub> ⋅⋅⋅ x<sub>i<sub>m</sub></sub>_) (_y<sub>i<sub>1</sub></sub> ⋅⋅⋅ y<sub>i<sub>n</sub></sub>_))</tt> where each _x_ is a variable of _S_ and each _y_ is a next state or an output variable of _S_ [to be checked].
* _I_ is an SMT-LIB formula over the current state variables;
* _T_ is an SMT-LIB formula over all of the system's variables.


#### Alternative syntax

<tt>(define-system _S_</tt><br>
<tt>&nbsp; :input ((_i<sub>1</sub> δ<sub>1</sub>_)  ⋅⋅⋅ (_i<sub>m</sub> δ<sub>m</sub>_))</tt><br>
<tt>&nbsp; :output ((_o<sub>1</sub> τ<sub>1</sub>_) ⋅⋅⋅ (_o<sub>n</sub> τ<sub>n</sub>_))</tt><br>
<tt>&nbsp; :state ((_s<sub>1</sub> σ<sub>1</sub>_) ⋅⋅⋅ (_s<sub>p</sub> σ<sub>p</sub>_))</tt><br>
<tt>&nbsp; :sub (_sub<sub>1</sub> ⋅⋅⋅ sub<sub>k</sub>_) ; subsystems</tt><br>
<tt>&nbsp; :init _I_</tt><br>
<tt>&nbsp; :trans _T_</tt><br>
<tt>)</tt>

where each piece of the definition is provided as an SMT-LIB attribute-value pair.
Each of the attributes is optional and the order of the attributes can be arbitrary. 
A missing attribute stands for a default value. 
The default value is <tt>true</tt> for <tt>:init</tt> and <tt>:trans</tt>
and the empty list <tt>()</tt> for attributes <tt>:input</tt>, <tt>:output</tt>, <tt>:state</tt> 
and <tt>:sub</tt>.

#### Semantics

Formally, _S_ is the pair

_S = (λ**s**:**σ** I<sub>S</sub>[**s**], λ**i**:**δ** λ**o**:**τ** λ**s**:**σ** λ**s'**:**σ** T<sub>S</sub>[**i**,**o**,**s**,**s'**])_

defining a transitions systems with initial state condition _I<sub>S</sub>_ and
transition relation _T<sub>S</sub>_ where

* _I<sub>S</sub> = I ∧ ∃^ fst(S<sub>1</sub>)<sub>i</sub> ∧ ⋅⋅⋅ ∧ ∃^ fst(S<sub>k</sub>)_;

* _T<sub>S</sub> = T ∧ ∃^ (snd(S<sub>1</sub>) **x**<sub>i</sub> **y**<sub>i</sub>) ∧ ⋅⋅⋅ ∧ ∃^ (snd(S<sub>k</sub>) **x**<sub>k</sub> **y**<sub>k</sub>)_;

* _fst_ in the first pair projection and _snd_ is the second;

* for any predicate _λ**z**F[**z**]_ there _F_ is a formula with free variables _**z**_,
  the notation _∃^ F_ denotes the existential closure of _F_.

#### Sanity requirements on _I_ and _T_

1. _I_ should denote a non-empty set of states.

2. _T_ should denote a right-total relation over states that also imposes no constraints on the value of the input variables.

The totality restriction ensures that there are no _stuck_ states: from any state and for any possible input there is a possible output and next state. 
(As usual, this is with no loss of generality as a system with a final state can be modeled as one with a self-loop.)

A necessary and sufficient condition for (1) is that _I_ is satisfiable in the (previously specified) background theory.
A sufficient condition for (2) is that the following formula is valid in the background theory: 

_∀ i<sub>1</sub> ⋅⋅⋅ ∀ i<sub>m</sub> ∀ s<sub>1</sub> ⋅⋅⋅ ∀ s<sub>q</sub> ∃ o<sub>1</sub> ⋅⋅⋅ ∃ o<sub>n</sub> ∃ s<sub>1</sub>' ⋅⋅⋅ ∃ s<sub>q</sub>' T_

Note that _T_ is not required to be functional over inputs and current state, thus allowing the modeling of non-deterministic systems.


#### Examples

(Adapted from "Principles of Cyber-Physical Systems" by R. Alur, 2015)


  ```scheme
  (define-system Delay
    :input ( (in Int) )
    :output ( (out Int) )
    :state ( (s1 Int) )
    :init (= s1 0)
    :trans (and (= out s)
                (= s' in)
    )
  )

  (define-system Delay2
    :input ( (in Int) )
    :output ( (out Int) )
    :state ( (s1 Int) )
    :init (<= 0 s1 10) ; more than one possible initial state
    :trans (and (= out s)
                (= s' in)
    )
  )


  (define-enum-sort LightStatus (on off))

  (define-system TimedSwitch
    :input ( (press Bool) )
    :output ( (sig Bool) )
    :state ( (s LightStatus) (s2 Int) )
    :init (and (= s off)
               (= n 0)
    )
    :trans (and
      (= sig s)
      (let ((stay-off (and (= s off) (not press) (= s' off))) 
            (turn-on (and (= s off) press (= s' on)))
            (stay-on (and (= s on) (not press) (= s' on) (= n' (+ n 1))))
            (turn-off (and (= s on) (or press (> n 9)) (= s' off) (= n' 0))) 
           )
       (or stay-off turn-on turn-off stay-on) 
      )
    )
  )

  (declare-datatype Event (par (X)
    (none)
    (some (val X))
  ))

  (define-system NonDetArbiter
    :input ( (req1 (Event Int)) (req2 (Event Int)) )
    :output ( (gran1 (Event Int)) (gran2 (Event Int)) )
    :state ( (s1 Bool) )
    :init true
    :trans (and
      (=> (= req1 req2 none) 
          (= gran1 gran2 none))
      (=> (and (distinct req1 none) (= req2 none))
          (and (= gran1 req1) (= gran2 none)))
      (=> (and (= req1 none) (distinct req2 none))
          (and (= gran1 none) (= gran2 req2)))
      (=> (and (distinct req1 none) (distinct req2 none))
          (ite s1
            (and (= gran1 req1) (= gran2 none))
            (and (= gran1 none) (= gran2 req2))))
    ) 
  )

  (define-system DoubleDelay
    :input ( (in Int) )
    :output ( (out Int) )
    :state ( (temp Int) )
    :sub ( (Delay (in) (temp)) 
           (Delay (temp) (out)) )
    :init true
    :trans true
  )

  (define-system Latch
    :input ( (set Bool) (reset Bool) )
    :output ( (out Bool) )
    :state ( (s Bool) )
    :init true
    :trans (and
      (= out s)
      (=> (and (not set) (not reset)) (not s'))
      (=> (and set (not reset)) s')
      (=> (and (not set) reset) (not s'))
    )
  )

  (define-system OneBitCounter
    :input ( (inc Bool) (start Bool) )
    :output ( (out Bool) (carry Bool) )
    :state ( (set Bool) (reset Bool) )
    :sub ( (Latch (set reset) (out)) ) 
    :trans (and
      (= set (and inc (not reset)))
      (= reset (or carry start))
      (= carry (and inc out))
    )
  )

  (define-system ThreeBitCounter
    :input ( (inc Bool) (start Bool) )
    :output ( (out0 Bool) (out1 Bool) (out2 Bool) )
    :state ( (car0 Bool) (car1 Bool) (car2 Bool) )
    :sub ( (OneBitCounter (inc start) (out0 car0)) 
           (OneBitCounter (car0 start) (out1 car1))
           (OneBitCounter (car1 start) (out2 car2)) 
         )
    :init true
    :trans true
  )


 ```

### System verification command

<tt>(verify-system _S_</tt><br>
<tt>&nbsp; :input ((_i<sub>1</sub> δ<sub>1</sub>_)  ⋅⋅⋅ (_i<sub>m</sub> δ<sub>m</sub>_))</tt><br>
<tt>&nbsp; :output ((_o<sub>1</sub> τ<sub>1</sub>_) ⋅⋅⋅ (_o<sub>n</sub> τ<sub>n</sub>_))</tt><br>
<tt>&nbsp; :state ((_s<sub>1</sub> σ<sub>1</sub>_) ⋅⋅⋅ (_s<sub>p</sub> σ<sub>p</sub>_))</tt><br>
<tt>&nbsp; :assumptions (_a<sub>1</sub> ⋅⋅⋅ a<sub>h</sub>_)</tt><br>
<tt>&nbsp; :conjectures (_c<sub>1</sub> ⋅⋅⋅ c<sub>j</sub>_)</tt><br>
<tt>&nbsp; :properties (_p<sub>1</sub> ⋅⋅⋅ p<sub>k</sub>_)</tt><br>
<tt>)</tt>


where

* _S_ is the identifier of a previously defined system ;
* each _i<sub>i</sub>_ is a renaming of the corresponding input variable of _S_ of sort _δ<sub>i</sub>_;
* each _o<sub>i</sub>_ is a renaming of the corresponding output variable of _S_ of sort _τ<sub>i</sub>_;
* each _s<sub>i</sub>_ is a renaming of the corresponding state variable of _S_ of sort _σ<sub>i</sub>_;
* each _a<sub>i</sub>_ is pLTL formula over input and state variables;
* each _c<sub>i</sub>_ is pLTL formula over input, output and state variables;
* each p<sub>i</sub>_ is pLTL formula over input, output and state variables;


Let _I<sub>S</sub>_ and _T<sub>S</sub>_ be respectively the initial state condition and transition predicate of _S_.

The command succeeds if every _i<sub>i</sub>_ is invariant for _S_ under the assumptions a<sub>i</sub>_ ∧ ⋅⋅⋅ ∧ _a<sub>n</sub>_, that is, if 

(I<sub>S</sub> ∧ always T<sub>S</sub>) ∧ _a<sub>i</sub>_ ∧ ⋅⋅⋅ ∧ _a<sub>n</sub>_ → always (_g<sub>i</sub>_ ∧ ⋅⋅⋅ ∧ _g<sub>n</sub>_)

is a valid LTL formula (over the chosen background theory).

Each conjecture _c<sub>i</sub>_ is a _possible_ auxiliary invariant of _S_. If it is indeed invariant, it may be used to help prove the properties _p<sub>i</sub>_.

#### Examples

```scheme
  (define-fun occurs ( (e (Event Int)) ) Bool
    (distinct e none)
  )

  (verify-system NonDetArbiter
    :input ( (r1 (Event Int)) (r2 (Event Int)) )
    :output ( (g1 (Event Int)) (g2 (Event Int)) )
    :properties (
      (=> (occurs g1) (occurs r1))
      (=> (occurs g2) (occurs r2))
      (not (and (occurs g1) (occurs g2)))
      (=> (and (occurs r1) (occurs r2)) 
          (or (occurs g1) (occurs g2))) 
    ) 
  )

  (define-fun toInt ((b Bool)) Int
    (ite b 1 0)
  )

  (define-fun count ( (b2 Bool) (b1 Bool) (b0 Bool) ) Bool
    (+ (* 4 (toInt b2)) (* 2 (toInt b1)) (toInt b0))
  )

  (verify-system ThreeBitCounter
    :input ( (inc Bool) (start Bool) )
    :output ( (o0 Bool) (o1 Bool) (o2 Bool) )
    :state ( (c0 Bool) (c1 Bool) (c2 Bool) )
    :properties (
      (=> start (= (count o2 o1 o0)))
      (=> (historically (not inc)) (= (count o2 o1 o0) 0))
      (=> inc (> (count o2' o1' o0') (count o2 o1 o0)))
      (let ((n (count o2 o1 o0)))
        (=> (and inc (< n 7)) 
            (> (count o2' o1' o0') n)))
    )
  )

  (define-system DelayedCounter
    :input ( (inc Bool) (start Bool) )
    :output ( (n Int) )
    :state ( (next int) )
    :init (and 
      (= n 0) 
      (= next (ite (and int (not start)) 0 1)) 
    )
    :trans (and 
      (= n next) 
      (= next' (ite start 0
                 (ite int (ite (= n 7) 0 (+ next 1))
                   next)))
    )
  )

  (define-system CountObserver
    :input ( (inc Bool) (start Bool) )
    :output ( (n1 Int) (n2 Int) )
    :state ( (o0 Bool) (o1 Bool) (o2 Bool) )
    :subs ( (ThreeBitCounter (int start) (o0 o1 o2))
            (DelayedCounter (int start) (n2))
    )
    :init (= n1 (count o2 o1 o0))
    :trans (= n1 (count o2 o1 o0))
  )

  (verify-system CountObserver
    :input ( (inc Bool) (start Bool) )
    :output ( (n1 Int) (n2 Int) )
    :state ( (o0 Bool) (o1 Bool) (o2 Bool) )
    :properties (and
      (= n1 n2)
      (since start (= n1 n2)
      (=> (once start) (since start (= n1 n2)))
    )
  )



