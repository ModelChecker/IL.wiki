# Model Checking Intermediate Language (Draft)

The Model Checking Intermediate Language (MoChIL, for short) is an intermediate language meant to be a common input and output standard for model checker for finite- *and* infinite-state systems.


## General Design Philosophy

MoChIL is an extension the SMT-LIB language with new commands to define and verify systems.
It allows the definition of (finite or infinite-state) multi-component synchronous reactive systems.
It also allows the specification and checking of state invariants and transition invariants, possibly under fairness conditions on input values. 

It assumes a linear notion of time and hence has a standard trace-based semantics.

Each system definition:
* is parametrized by a state signature, a sequence of sorted variables;
* is hierarchical: may include (λ applications) instances of previously defined systems as subsystems;
* may be associated to (proved) state invariants (one-state properties) and transition invariants (two-properties);
* may be abstracted by its associated properties.

If _F_ is a formula and _**x**_ a tuple of distinct variables, let _F[**x**]_ express the fact that every variable in _**x**_ is free in _F_.

Formally, a transition system _S_ is a pair of predicates of the form

_S = ( λ **i**:**δ** λ **o**:**τ** I<sub>S</sub> [**i**, **o**, **s**], λ **i**:**δ** λ **o**:**τ** T<sub>S</sub> [**i**,**o**,**s**,**s'**] )_

where

* _**i** = (i<sub>1</sub>, ..., i<sub>m</sub>)_ is a tuple of _input variables_ of type _**δ** = (δ<sub>1</sub>, ..., δ<sub>m</sub>)_

* _**s** = (s<sub>1</sub>, ..., s<sub>p</sub>)_ and _**s'** = (s<sub>1</sub>', ..., s<sub>p</sub>')_ are two tuples of _state variables_, both of type _**σ** = (σ<sub>1</sub>, ..., σ<sub>p</sub>)_

* _**o** = (o<sub>1</sub>, ..., o<sub>n</sub>)_ is a tuple of _output variables_ of type _**τ** = (τ<sub>1</sub>, ..., τ<sub>n</sub>)_

* _I<sub>S</sub> [**i**, **o**, **s**]_ is the system's _initial state condition_, expressed as an SMT-LIB formula over the the input variables **i**, output variables **o** and current-state variables **s**.

* _T<sub>S</sub> [**i**, **o**, **s**, **s'**]_ is the system's _transition relation_, expressed as an SMT-LIB formula over the input variables **i**, output variables **o**, current-state variables **s**, and next-state variables **s'**.

**Note:** Similarly to Mealy machines, the initial state condition is also meant to specify the initial system's output based on the initial state and input. Correspondingly, the transition relation is also meant to specify the system's output in every later state of the computation. This means in particular, that in _T<sub>S</sub>_, inputs and outputs variables carry values for the next state, not the current one.

**Note:** In this formulation, for simplicity, output variables are not stateful: if a previous output value needs to be carried over to the next state it must be stored in a state variable. 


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
<tt>&nbsp; :input ((_i<sub>1</sub> δ<sub>1</sub>_)  ⋅⋅⋅ (_i<sub>m</sub> δ<sub>m</sub>_))</tt><br>
<tt>&nbsp; :output ((_o<sub>1</sub> τ<sub>1</sub>_) ⋅⋅⋅ (_o<sub>n</sub> τ<sub>n</sub>_))</tt><br>
<tt>&nbsp; :state ((_s<sub>1</sub> σ<sub>1</sub>_) ⋅⋅⋅ (_s<sub>p</sub> σ<sub>p</sub>_))</tt><br>
<!-- <tt>&nbsp; :sub (_sub<sub>1</sub> ⋅⋅⋅ sub<sub>k</sub>_) ; subsystems</tt><br> -->
<tt>&nbsp; :init (_I<sub>1</sub> ⋅⋅⋅ I<sub>q</sub>_)</tt><br>
<tt>&nbsp; :trans (_T<sub>1</sub> ⋅⋅⋅ T<sub>r</sub>_)</tt><br>
<tt>)</tt>


where

* _S_ is the system's identifier;
* each _i<sub>i</sub>_ is an _input_ variable of sort _δ<sub>i</sub>_;
* each _o<sub>i</sub>_ is an _output_ variable of sort _τ<sub>i</sub>_;
* each _s<sub>i</sub>_ is a _current-state_ variable of sort _σ<sub>i</sub>_;
* the system's _next-state variables_ are not provided explicitly but are denoted by convention appending ' to the names of the _current-state_ variables _s<sub>i</sub>_;
* each _I<sub>i</sub>_ is an SMT-LIB formula over the input, output and current-state variables or a _system application_;
* each _T<sub>i</sub>_ is an SMT-LIB formula over all of the system's variables or a _system application_;
* a system application has the form (_S<sub>i</sub>_ _x<sub>i<sub>1</sub></sub> ⋅⋅⋅ x<sub>i<sub>m</sub></sub> y<sub>i<sub>1</sub></sub> ⋅⋅⋅ y<sub>i<sub>n</sub></sub>_) where _S<sub>i<sub>_ is a system other than _S_ with <sub>i<sub>m</sub></sub> inputs and <sub>i<sub>n</sub></sub> outputs, and each _x_ is a variable of _S_ and each _y_ is a state or output variable of _S_.


The various aspects of the system are provided as SMT-LIB attribute-value pairs. The order of the attributes can be arbitrary but each attribute can occur at most once.  A missing attribute stands for a default value: the empty list <tt>()</tt>. 

#### Semantics

Formally, the system _S_ specified with a `define-system` is the pair

_S = ( λ**i**:**δ** λ**o**:**τ** I<sub>S</sub>[**i**,**o**,**s**], λ**i**:**δ** λ**o'**:**τ** T<sub>S</sub>[**i**,**o**,**s**,**s'**] )_

defining a transitions system with initial state condition _I<sub>S</sub>_ and transition relation _T<sub>S</sub>_ where

* _I<sub>S</sub> = I<sub>1</sub> ∧ ⋅⋅⋅ ∧ I<sub>q</sub>_;

* _T<sub>S</sub> = T<sub>1</sub> ∧ ⋅⋅⋅ ∧ T<sub>r</sub>_;

* If _I<sub>i</sub>_ is the application (S<sub>i</sub> **x**<sub>i</sub> **y**<sub>i</sub>), it is interpreted as the formula _fresh(fst(S<sub>i</sub>) **x**<sub>i</sub> **y**<sub>i</sub>)_;

* If _T<sub>i</sub>_ is the application (S<sub>i</sub> **x**<sub>i</sub> **y**<sub>i</sub>), it is interpreted as the formula _fresh(snd(S<sub>i</sub>) **x**<sub>i</sub> **y**<sub>i</sub>)_;

* _fst_ in the first projection over pairs and _snd_ is the second;

* for any formula _F_,  the expression _fresh(F)_ denotes the formula obtained from _F_ by replacing each free variable of _F_ by a fresh variable.

**Note:** The full set _**s**_ of state variables of _S_ is the disjoint union of the state variables declared in the <tt>:state</tt> attribute together with the state variables of all the systems applied in <tt>:init</tt> or <tt>:trans</tt>.

**Note:** The order of the formulas in <tt>:init</tt> does not matter. The same applies to <tt>:trans</tt>.

##### Trace Semantics 

The set of traces defined by the transition system _(I<sub>S</sub>, T<sub>S</sub>)_ is the set of traces that satisfy the LTL formula: _I<sub>S</sub>[**i**,**o**,**s**] ∧ **always** T<sub>S</sub>[**i'**,**o'**,**s**,**s'**]_.


**Note:** Inputs and outputs are primed in the LTL formula because their values are effectively provided in the next state, not the current one.


##### Sanity requirements on _I<sub>S</sub>_ and _T<sub>S</sub>_

1. _I<sub>S</sub>_ should be satisfied by a non-empty set of states for all possible inputs.

2. _T<sub>S</sub>_ should denote a right-total relation over states that also imposes no constraints on the value of the input variables.

The totality restriction ensures that there are no _stuck_ states: from any state and for any possible input there is a possible output and next state. 
(As usual, this is with no loss of generality as a system with a final state can be modeled as one with a self-loop.)

* A sufficient condition for (1) is that the following formula is valid in the (previously specified) background theory [to be double checked]: 

  _∀ **i** ∃ **o** ∃ **s** I<sub>S</sub>_

* A sufficient condition for (2) is that the following formula is valid in the background theory  [to be double checked]: 

  _∀ **i** ∀ **s** ∃ **o** ∃ **s'** T<sub>S</sub>_

**Note:** _T<sub>S</sub>_ is not required to be functional over inputs and current state, thus allowing the modeling of non-deterministic systems.


#### Examples, non-composite systems

(Adapted from "Principles of Cyber-Physical Systems" by R. Alur, 2015)

```scheme
; The output of Delay is initially 0 and then is the previous input.
(define-system Delay
  :input ( (in Int) )
  :output ( (out Int) )
  :state ( (x Int) )
  :init ( 
    (= out 0)
    (= x in)
  )
  :trans ( 
    (= out x)
    (= x' in)
  )
)

; The output of Delay2 is initially any number in [0,10] and then is the previous input.
(define-system Delay2
  :input ( (in Int) )
  :output ( (out Int) )
  :state ( (x Int) )
  :init (
    (<= 0 out 10) ; more than one possible initial output
    (= x in)
  )
  :trans ( 
    (= out x)
    (= x' in)
  )
)


(define-enum-sort LightStatus (on off))

; TimedSwitch models a timed light switch where the light stays
; on for at most 10 steps unless it is switched off before.
; The input Boolean is interpreted as an on or off command 
; depending on whether the light was respectively off or on.

; set-of-transitions-style definition
(define-system TimedSwitch1
  :input ( (press Bool) )
  :output ( (sig Bool) )
  :state ( (status LightStatus) (n Int) )
  :init ( 
    (= n 0)
    (ite press (= status on) (status off))
    (= sig (= status on))
  )
  :trans (
    (= sig (= status' on))
    (let ((stay-off (and (= status off) (not press) (= status' off) (= n' n)))
          (turn-on  (and (= status off) press (= status' on) (= n' n)))
          (stay-on  (and (= status on) (not press) (< n 10) (= status' on) (= n' (+ n 1))))
          (turn-off (and (= status on) (or press (>= n 10)) (= status' off) (= n' 0))) 
         )
     (or stay-off turn-on turn-off stay-on) 
    )
  )
)

; guarded-transitions-style definition
(define-system TimedSwitch2
  :input ( (press Bool) )
  :output ( (sig Bool) )
  :state ( (status LightStatus) (n Int) )
  :init ( 
    (= n 0)
    (ite press (= status on) (status off))
    (= sig (= status on))
  )
  :trans (
    (= sig (= status' on))
    (=> (and (= status off) (not press)) 
        (and (= status' off) (= n' n)))
    (=> (and (= status off) press) 
        (and (= status' on) (= n' n)))
    (=> (and (= status on) (not press) (< 10 n))
        (and (= status' on) (= n' (+ n 1))))
    (=> (and (= status on) (or press (>= n 10))) 
        (and (= status' off) (= n' 0)))
  )
)

(define-fun flip ((s LightStatus)) LightStatus
  (ite (= s off) on off) 
)

; equational-style definition
(define-system TimedSwitch3
  :input ( (press Bool) )
  :output ( (sig Bool) )
  :state ( (status LightStatus) (n Int) )
  :init ( 
    (= n 0)
    (= status (ite press on off))
    (= sig (= status on))
  )
  :trans (
    (= sig (= status' on))
    (= status' (ite press (flip status)
                 (ite (= status off) off
                   (ite (< n 10) on off))))
    (= n' (ite (or (= status off) (status' off)) 0 
            (+ n 1)))
  )
)  


; NonDetArbiter grants input requests expressed by the (Boolean) event 'req1' and 'req2'.
; initial requests are ignored. After that, a request on the first input is always granted
; (expressed by issuing the event 'gran1'), if it is the only request. The policy for 
; second input is analogous. When both inputs contain a request, one of the two is granted,
; with a non-deterministic choice.

(define-system NonDetArbiter
  :input ( (req1 Bool) (req2 Bool) )
  :output ( (gran1 Bool) (gran2 Bool) )
  :state ( (s Bool) )
  :init ( (not gran1) (not gran2))  ; initial requests are ignored
  :trans (
    (=> (and (not req1) (not req2))
        (and (not gran1) (not gran2)))
    (=> (and req1 (not req2))
        (and gran1 (not gran2)))
    (=> (and (not req1) req2)
        (and (not gran1) gran2))
    (=> (and req1 req2)
        (ite s
          (and gran1 (not gran2)
          (and (not gran1) gran2))))
  ) 
)

; Events carrying data can be modeled as instances of the polymorphic algebraic datatype
; (Event X) where X is the type of the data carried by the event.

(declare-datatype Event (par (X)
  (none)
  (some (val X))
))

; Same Arbiter as before but now defined for requests expressed as integer events.
(define-system NonDetArbiter
  :input ( (req1 (Event Int)) (req2 (Event Int)) )
  :output ( (gran1 (Event Int)) (gran2 (Event Int)) )
  :state ( (s Bool) )
  :init (= gran1 gran2 none)
  :trans (
    (=> (= req1 req2 none) 
        (= gran1 gran2 none))
    (=> (and (distinct req1 none) (= req2 none))
        (and (= gran1 req1) (= gran2 none)))
    (=> (and (= req1 none) (distinct req2 none))
        (and (= gran1 none) (= gran2 req2)))
    (=> (and (distinct req1 none) (distinct req2 none))
        (ite s
          (and (= gran1 req1) (= gran2 none))
          (and (= gran1 none) (= gran2 req2))))
  ) 
)

; An event-triggered channel that arbitrarily loses its input data
(define-system LossyIntChannel 
  :input ( (in (Event Int)) )
  :output ( (out (Event Int)) )
  :state ( (s Bool) )
  :init (= out (ite s in none))  ; whether the input event is transmitted depends on s
  :trans (= out (ite s in none)) ; s is unconstrained so can take any value during execution
)

; A system that simply passes along the current input 'in' when the 'clock' input is true.
; When 'clock' is false it outputs the value output the last time 'clock' was true.
; Until clock is true for the first time it outputs the initial value of 'init'.
(define-system StutteringClockedCopy 
  :input ( (clock Bool) (init Int) (in Int) )
  :output ( (out (Event Int)) )
  :state ( (s int) )
  :init (ite clock (= out s in) (= out s init))
  :trans (ite clock (= out s' in) (= out s' s))
)
```

#### Examples, composite systems

Parallel composition is achieved by applying systems in initial state or transition conditions.

```scheme
;     +------------------------------------+
;     |   DoubleDelay                      |
;     |  +-----------+      +-----------+  |
;  in |  |           | temp |           |  | out
; ----+->|   Delay   |----->|   Delay   |--+---->
;     |  |           |      |           |  |
;     |  +-----------+      +-----------+  |
;     +------------------------------------+

; One-step delay
(define-system Delay
  :input ( (i Int) )
  :output ( (o Int) )
  :state ( (s Int) )
  :init  (and (= s i)  (= o 0))
  :trans ( (= s' i) (= o s))
)

; Two-step delay
(define-system DoubleDelay
  :input ( (in Int) )
  :output ( (out Int) )
  :state ( (temp Int) )
  :init  ( (Delay in temp)  ; can be understood as a macro call that also adds state
           (Delay temp out) )
  :trans ( (Delay in temp) 
           (Delay temp out) )
)
;; DoubleDelay expanded
(define-system DoubleDelay
  :input ( (in Int) )
  :output ( (out Int) )
  :state ( (temp Int) (s1 Int) (s2 Int) ) ; s1, s2 are fresh renamings of state var s of Delay
  :init ( (and (= s1 in) (= temp 0))      ; expansion of application (Delay in temp)
          (and (= s2 temp) (= out 0)      ; expansion of application (Delay temp out)
        )  
  )
  :trans ( (and (= s1' in) (= temp s1)) 
           (and (= s2' temp) (= out s2)) )
)


; 'Latch' has a Boolean state represented by state variable 's' with arbitrary initial value.
; A set request (represented by input 'set' being true) sets 's' to true unless there is
; a concurrent reset request (represented by input 'reset' being true) . In that case, the choice 
; between the two requests is resolved arbitrarily. 
; The initial value of output 'out' is arbitrary. Afterwards, it is the previous value of 's'.
;
(define-system Latch
  :input ( (set Bool) (reset Bool) )
  :output ( (out Bool) )
  :state ( (s Bool) )
  :init (
    (=> (and set (not reset)) (= s true))
    (=> (and (not set) reset) (= s false))
    ; when set and reset are equal the value of s is arbitrary
    ; initial value of out is arbitrary 
  )
  :trans (
    (= out s)
    (=> (and (not set) (not reset)) (= s' s))
    (=> (and set (not reset)) (= s' true))
    (=> (and (not set) reset) (= s' false))
    ; when both set and reset are both true the value of s' is arbitrary
  )
)

; 'OneBitCounter' is a stateful 1-bit counter implemented using 
; the latch component modeled by 'Latch'.
; The counter goes from 0 (represented as 'false') to 1 ('true')
; with a carry value of 0, or from 1 to 0 with a carry value of 1 when
; the increment signal 'inc' is true.
; It is reset to 0 ('false') when the start signal is true.
; The initial value of the counter is arbitrary.

;        +------------------------------------------------------------+
;        |                                                            |
;        | +--------------------------------------------------------+ |
;        | |                                              +-------+ | |
;        +-|-----------------------------------|``-.  set |       | | |
;        | |                          |`-._    |    :---->|       | | |
;        | +->|``-.                +--|   _]o--|..-`      | Latch | | |
;        |    |    :--+----\``-.   |  |.-`          reset |       |-+-+--> out
;   inc -+----|..-`   |     )   :--+--------------------->|       |   |
;        |            | +--/..-`                          +-------+   |
;        |            | |                                             |
; start ----------------+                OneBitCounter                |
;        |            |                                               |
;        +------------+-----------------------------------------------+
;                     |     
;                     v carry

(define-system OneBitCounter
  :input ( (inc Bool) (start Bool) )
  :output ( (out Bool) (carry Bool) )
  :state ( (set Bool) (reset Bool) )
  :init (
    (= set (and inc (not reset)))
    (= reset (or carry start))
    (Latch set reset out)
    (= carry (and inc out))
  )
  :trans (
    (= set (and inc (not reset)))
    (= reset (or carry start))
    (Latch set reset out)
    (= carry (and inc out))
  )
)

; a more concise version
(define-system OneBitCounter
  :input ( (inc Bool) (start Bool) )
  :output ( (out Bool) (carry Bool) )
  :state ( (set Bool) (reset Bool) )
  :defs ( 
    ; local variable 'more' defined as the given formula
    (more (and (= set (and inc (not reset)))
               (= reset (or carry start))
               (= carry (and inc out))))
  )
  :init (
    (Latch set reset out)
    more
  )
  :trans (
    (Latch set reset out)
    more
  )
)

; 'ThreeBitCounter' implements a 3-bit resettable counter
; by cascading three 1-bit counters. 
; The output is three Boolean values standing for the three bits, 
; with out0 being the least significant one.
;
(define-system ThreeBitCounter
  :input ( (inc Bool) (start Bool) )
  :output ( (out0 Bool) (out1 Bool) (out2 Bool) )
  :state ( (car0 Bool) (car1 Bool) (car2 Bool) )
  :init (
      (OneBitCounter inc start out0 car0) 
      (OneBitCounter car0 start out1 car1)
      (OneBitCounter car1 start out2 car2) 
  )
  :trans (
      (OneBitCounter inc start out0 car0) 
      (OneBitCounter car0 start out1 car1)
      (OneBitCounter car1 start out2 car2) 
  )
)
 ```

### System verification command

<tt>(verify-system _S_</tt><br>
<tt>&nbsp; :input ((_i<sub>1</sub> δ<sub>1</sub>_)  ⋅⋅⋅ (_i<sub>m</sub> δ<sub>m</sub>_))</tt><br>
<tt>&nbsp; :output ((_o<sub>1</sub> τ<sub>1</sub>_) ⋅⋅⋅ (_o<sub>n</sub> τ<sub>n</sub>_))</tt><br>
<tt>&nbsp; :state ((_s<sub>1</sub> σ<sub>1</sub>_) ⋅⋅⋅ (_s<sub>p</sub> σ<sub>p</sub>_))</tt><br>
<tt>&nbsp; :assumptions (_a<sub>1</sub> ⋅⋅⋅ a<sub>h</sub>_)</tt><br>
<tt>&nbsp; :conjectures (_c<sub>1</sub> ⋅⋅⋅ c<sub>j</sub>_)</tt><br>
<tt>&nbsp; :invariants (_p<sub>1</sub> ⋅⋅⋅ p<sub>k</sub>_)</tt><br>
<tt>)</tt>


where

* _S_ is the identifier of a previously defined system ;
* each _i<sub>i</sub>_ is a renaming of the corresponding input variable of _S_ of sort _δ<sub>i</sub>_;
* each _o<sub>i</sub>_ is a renaming of the corresponding output variable of _S_ of sort _τ<sub>i</sub>_;
* each _s<sub>i</sub>_ is a renaming of the corresponding state variable of _S_ of sort _σ<sub>i</sub>_;
* each _a<sub>i</sub>_ is pLTL formula over input and state variables;
* each _c<sub>i</sub>_ is pLTL formula over input, output and state variables;
* each _p<sub>i</sub>_ is pLTL formula over input, output and state variables;


Let _I<sub>S</sub>_ and _T<sub>S</sub>_ be respectively the initial state condition and transition predicate of _S_.

The command succeeds if every _p<sub>i</sub>_ is invariant for _S_ under the assumptions a<sub>i</sub>_ ∧ ⋅⋅⋅ ∧ _a<sub>n</sub>_, that is, if 

_(I<sub>S</sub> ∧ **always** T<sub>S</sub>) ∧ a<sub>1</sub> ∧ ⋅⋅⋅ ∧ a<sub>n</sub> ⇒ **always** (p<sub>1</sub> ∧ ⋅⋅⋅ ∧ p<sub>n</sub>)_

is a valid LTL formula (over the chosen background theory).

Each conjecture _c<sub>i</sub>_ is a _possible_ auxiliary invariant of _S_ (that is, _(I<sub>S</sub> ∧ **always** T<sub>S</sub>) ∧ a<sub>i</sub> ∧ ⋅⋅⋅ ∧ a<sub>n</sub> ⇒ **always** c<sub>i</sub>_ is valid). If it is indeed invariant, it may be used to help prove the properties _p<sub>i</sub>_.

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

  (define-fun toBit ((b Bool)) Int (ite b 1 0))

  (define-fun toInt ( (b2 Bool) (b1 Bool) (b0 Bool) ) Bool
    (+ (* 4 (toBit b2)) (* 2 (toBit b1)) (toBit b0))
  )

  (verify-system ThreeBitCounter
    :input ( (inc Bool) (start Bool) )
    :output ( (o0 Bool) (o1 Bool) (o2 Bool) )
    :state ( (c0 Bool) (c1 Bool) (c2 Bool) )
    :invariants (
      (<= 0 (toInt o2 o1 o0) 7)
      (=> start 
          (= 0 (toInt o2 o1 o0)))
      (=> (historically (not inc)) 
          (= (toInt o2 o1 o0) 0))
      (let ((n (toInt o2 o1 o0)))
        (=> (and inc (< n 7)) 
            (next (> (toInt o2 o1 o0) n))))
    )
  )

  (define-system DelayedCounter
    :input ( (inc Bool) (start Bool) )
    :output ( (n Int) )
    :state ( (next int) )
    :init ( 
      (= n 0) 
      (= next (ite (and int (not start)) 0 1)) 
    )
    :trans ( 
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
    :init ( 
      (= n1 (count o2 o1 o0))
      (ThreeBitCounter int start o0 o1 o2)
      (DelayedCounter int start n2)
    )
    :trans ( 
      (= n1 (count o2 o1 o0))
      (ThreeBitCounter int start o0 o1 o2)
      (DelayedCounter int start n2)
    )
  )

  (verify-system CountObserver
    :input ( (inc Bool) (start Bool) )
    :output ( (n1 Int) (n2 Int) )
    :state ( (o0 Bool) (o1 Bool) (o2 Bool) )
    :invariants (
      (= n1 n2)                                 ; invalid
      (since start (= n1 n2))                   ; invalid
      (=> (once start) (since start (= n1 n2))) ; valid
    )
  )
```

## Extensions

[To do:

* Add parameters (as rigid variables) to systems.
* Add local var definitions to system definitions.
* Add contracts in system definitions.

]
