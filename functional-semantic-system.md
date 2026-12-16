# A 120-entry functional-semantic system

This is a designed mathematical core, not a uniquely determined continuation of two sentences. It preserves x000 and x001 and generates x002–x119 systematically. Its architecture is:

\[
\boxed{10\text{ functional relations}\times12\text{ quantified forms}=120\text{ schemas}.}
\]

The later entries deliberately include both universal and existential statements. This makes the system able to represent witnesses, shared targets, exceptions, and coverage, rather than only universal assertions. These are proposition schemas available for use, not a claim that all 120 are simultaneously true.

## 1. Objects, sets, and the meaning of “in”

Choose a finite, nonempty state space \(\Omega\). A functional structure is a deterministic partial state transformation \(f:\Omega\rightharpoonup\Omega\). A state can encode inputs, outputs, resources, and any context needed by the application. Undefined means the transformation is not applicable at that state. This is the chosen model of functional structure; other models require an explicit reinterpretation.

Let \(\mathcal F\) be a chosen collection of these functions. For each index \(i\), all three symbols are sets of the same kind of object:

\[
A_i,B_i,C_i\subseteq\mathcal F,\qquad S_i=A_i\cap B_i.
\]

Thus “a in b” means a structure belonging to both sets. \(B_i\) filters membership; it does not silently change how a function executes. The elements of \(S_i\) are sources, and the elements of \(C_i\) are targets. Lowercase a, b, c in the original prose correspond to the sets A, B, C here.

For an individual source, “relevant to a target set” means relevant to at least one member of that set. “Not relevant to that set” means relevant to none of its members. This resolves an ambiguity in the original wording.

Let \(D_f=\operatorname{dom}(f)\), \(I_f=\operatorname{im}(f)\), and \(\Gamma_f=\{(x,f(x)):x\in D_f\}\). Write \(\widehat g(x)=g(x)\) when defined and \(\widehat g(x)=\bot\) otherwise, where \(\bot\notin\Omega\). Composition \(g\circ f\) means execute f first, then g. Equality of partial functions includes equality of domains.

## 2. Ten formally defined relations

All relations below have type \(R_k\subseteq\mathcal F\times\mathcal F\). They describe the effect or relationship of source f to target g. “Relevance” is operational influence on applicability or outcome, not an undefined judgment of importance.

| k | Relation: f … g | Exact definition |
|---:|---|---|
| 0 | is relevant to | \(\exists x\in D_f:\widehat g(f(x))\ne\widehat g(x)\) |
| 1 | enables | \(\exists x\in D_f:x\notin D_g\land f(x)\in D_g\) |
| 2 | disables | \(\exists x\in D_f:x\in D_g\land f(x)\notin D_g\) |
| 3 | alters an outcome of | \(\exists x\in D_f:x,f(x)\in D_g\land g(f(x))\ne g(x)\) |
| 4 | is input-covered by | \(D_f\subseteq D_g\) |
| 5 | is a restriction of | \(\Gamma_f\subseteq\Gamma_g\) |
| 6 | conflicts with | \(\exists x\in D_f\cap D_g:f(x)\ne g(x)\) |
| 7 | can feed into | \(I_f\cap D_g\ne\varnothing\) |
| 8 | safely feeds into | \(I_f\subseteq D_g\) |
| 9 | commutes with | \(g\circ f=f\circ g\) |

“Safely feeds” means every output of f is an admissible input to g; it makes no broader safety claim. “Conflict” means differing outputs for a shared input, not a physical collision. Input coverage is a domain condition, not a causal dependency.

Enabling, disabling, and altering can coexist for the same pair at different states. They are not mutually exclusive relations.

## 3. Twelve quantifier forms

For a fixed relation R and fixed sets S, C, use the following forms. Quantifiers have their usual nested scope from left to right.

| q | Formula | Meaning |
|---:|---|---|
| 0 | \(\forall f\in S\;\exists g\in C:R(f,g)\) | Each source has a related target. |
| 1 | \(\forall f\in S\;\forall g\in C:\neg R(f,g)\) | No source-target pair is related. |
| 2 | \(\forall f\in S\;\forall g\in C:R(f,g)\) | Every source relates to every target. |
| 3 | \(\exists f\in S\;\exists g\in C:R(f,g)\) | At least one related pair exists. |
| 4 | \(\exists f\in S\;\forall g\in C:R(f,g)\) | One source relates to every target. |
| 5 | \(\forall g\in C\;\exists f\in S:R(f,g)\) | Each target has a related source. |
| 6 | \(\exists g\in C\;\forall f\in S:R(f,g)\) | One target is related to by every source. |
| 7 | \(\forall f\in S\;\exists g\in C:\neg R(f,g)\) | Each source has an unrelated target. |
| 8 | \(\exists f\in S\;\exists g\in C:\neg R(f,g)\) | At least one unrelated pair exists. |
| 9 | \(\exists f\in S\;\forall g\in C:\neg R(f,g)\) | One source relates to no target. |
| 10 | \(\forall g\in C\;\exists f\in S:\neg R(f,g)\) | Each target has an unrelated source. |
| 11 | \(\exists g\in C\;\forall f\in S:\neg R(f,g)\) | One target has no related source. |

Why twelve? There are two literal signs, four assignments of ∀/∃ to the two variables, and two variable orders. Swapping adjacent quantifiers of the same kind gives the same formula. This leaves six distinct prefix forms per sign. This is completeness only for this specified grammar: two variables, each bound once, followed by one signed relation atom. It is not completeness for all possible semantic statements.

The indexing rule is

\[
\boxed{x_{12k+q}=Q_q(R_k;S_{12k+q},C_{12k+q})},
\quad 0\le k<10,\quad0\le q<12.
\]

Different row indices have independent sets unless an application explicitly identifies them. A rule comparing two forms requires the same sets, or a stated subset relation between their scopes.

## 4. Complete list: x000–x119

In every row below, \(S_i=A_i\cap B_i\). “At least one” is existential, not “exactly one.” In negative readings, the negative relation is evaluated separately for each quantified source-target pair; the formula determines the scope.

### R0: relevant — x000–x011

| Entry | Formal statement | Reading |
|---|---|---|
| x000 | \(\forall f\in S_{0}\; \exists g\in C_{0}:\; R_{0}(f,g)\) | All 'a0' in 'b0' are relevant to 'c0': each source is relevant to at least one target. |
| x001 | \(\forall f\in S_{1}\; \forall g\in C_{1}:\; \neg R_{0}(f,g)\) | All 'a1' in 'b1' are not relevant to 'c1': no source is relevant to any target. |
| x002 | \(\forall f\in S_{2}\; \forall g\in C_{2}:\; R_{0}(f,g)\) | Every member of S_2 is relevant to every member of C_2. |
| x003 | \(\exists f\in S_{3}\; \exists g\in C_{3}:\; R_{0}(f,g)\) | At least one member of S_3 is relevant to at least one member of C_3. |
| x004 | \(\exists f\in S_{4}\; \forall g\in C_{4}:\; R_{0}(f,g)\) | At least one member of S_4 is relevant to every member of C_4. |
| x005 | \(\forall g\in C_{5}\; \exists f\in S_{5}:\; R_{0}(f,g)\) | For every member of C_5, at least one member of S_5 is relevant to it. |
| x006 | \(\exists g\in C_{6}\; \forall f\in S_{6}:\; R_{0}(f,g)\) | There is a member of C_6 such that every member of S_6 is relevant to it. |
| x007 | \(\forall f\in S_{7}\; \exists g\in C_{7}:\; \neg R_{0}(f,g)\) | For every f in S_7, there is a g in C_7 for which f is not relevant to g. |
| x008 | \(\exists f\in S_{8}\; \exists g\in C_{8}:\; \neg R_{0}(f,g)\) | There are f in S_8 and g in C_8 for which f is not relevant to g. |
| x009 | \(\exists f\in S_{9}\; \forall g\in C_{9}:\; \neg R_{0}(f,g)\) | There is an f in S_9 with no g in C_9 for which f is relevant to g. |
| x010 | \(\forall g\in C_{10}\; \exists f\in S_{10}:\; \neg R_{0}(f,g)\) | For every g in C_10, there is an f in S_10 for which f is not relevant to g. |
| x011 | \(\exists g\in C_{11}\; \forall f\in S_{11}:\; \neg R_{0}(f,g)\) | There is a g in C_11 with no f in S_11 for which f is relevant to g. |

### R1: enables — x012–x023

| Entry | Formal statement | Reading |
|---|---|---|
| x012 | \(\forall f\in S_{12}\; \exists g\in C_{12}:\; R_{1}(f,g)\) | Every member of S_12 enables at least one member of C_12. |
| x013 | \(\forall f\in S_{13}\; \forall g\in C_{13}:\; \neg R_{1}(f,g)\) | No member of S_13 enables any member of C_13. |
| x014 | \(\forall f\in S_{14}\; \forall g\in C_{14}:\; R_{1}(f,g)\) | Every member of S_14 enables every member of C_14. |
| x015 | \(\exists f\in S_{15}\; \exists g\in C_{15}:\; R_{1}(f,g)\) | At least one member of S_15 enables at least one member of C_15. |
| x016 | \(\exists f\in S_{16}\; \forall g\in C_{16}:\; R_{1}(f,g)\) | At least one member of S_16 enables every member of C_16. |
| x017 | \(\forall g\in C_{17}\; \exists f\in S_{17}:\; R_{1}(f,g)\) | For every member of C_17, at least one member of S_17 enables it. |
| x018 | \(\exists g\in C_{18}\; \forall f\in S_{18}:\; R_{1}(f,g)\) | There is a member of C_18 such that every member of S_18 enables it. |
| x019 | \(\forall f\in S_{19}\; \exists g\in C_{19}:\; \neg R_{1}(f,g)\) | For every f in S_19, there is a g in C_19 for which f does not enable g. |
| x020 | \(\exists f\in S_{20}\; \exists g\in C_{20}:\; \neg R_{1}(f,g)\) | There are f in S_20 and g in C_20 for which f does not enable g. |
| x021 | \(\exists f\in S_{21}\; \forall g\in C_{21}:\; \neg R_{1}(f,g)\) | There is an f in S_21 with no g in C_21 for which f enables g. |
| x022 | \(\forall g\in C_{22}\; \exists f\in S_{22}:\; \neg R_{1}(f,g)\) | For every g in C_22, there is an f in S_22 for which f does not enable g. |
| x023 | \(\exists g\in C_{23}\; \forall f\in S_{23}:\; \neg R_{1}(f,g)\) | There is a g in C_23 with no f in S_23 for which f enables g. |

### R2: disables — x024–x035

| Entry | Formal statement | Reading |
|---|---|---|
| x024 | \(\forall f\in S_{24}\; \exists g\in C_{24}:\; R_{2}(f,g)\) | Every member of S_24 disables at least one member of C_24. |
| x025 | \(\forall f\in S_{25}\; \forall g\in C_{25}:\; \neg R_{2}(f,g)\) | No member of S_25 disables any member of C_25. |
| x026 | \(\forall f\in S_{26}\; \forall g\in C_{26}:\; R_{2}(f,g)\) | Every member of S_26 disables every member of C_26. |
| x027 | \(\exists f\in S_{27}\; \exists g\in C_{27}:\; R_{2}(f,g)\) | At least one member of S_27 disables at least one member of C_27. |
| x028 | \(\exists f\in S_{28}\; \forall g\in C_{28}:\; R_{2}(f,g)\) | At least one member of S_28 disables every member of C_28. |
| x029 | \(\forall g\in C_{29}\; \exists f\in S_{29}:\; R_{2}(f,g)\) | For every member of C_29, at least one member of S_29 disables it. |
| x030 | \(\exists g\in C_{30}\; \forall f\in S_{30}:\; R_{2}(f,g)\) | There is a member of C_30 such that every member of S_30 disables it. |
| x031 | \(\forall f\in S_{31}\; \exists g\in C_{31}:\; \neg R_{2}(f,g)\) | For every f in S_31, there is a g in C_31 for which f does not disable g. |
| x032 | \(\exists f\in S_{32}\; \exists g\in C_{32}:\; \neg R_{2}(f,g)\) | There are f in S_32 and g in C_32 for which f does not disable g. |
| x033 | \(\exists f\in S_{33}\; \forall g\in C_{33}:\; \neg R_{2}(f,g)\) | There is an f in S_33 with no g in C_33 for which f disables g. |
| x034 | \(\forall g\in C_{34}\; \exists f\in S_{34}:\; \neg R_{2}(f,g)\) | For every g in C_34, there is an f in S_34 for which f does not disable g. |
| x035 | \(\exists g\in C_{35}\; \forall f\in S_{35}:\; \neg R_{2}(f,g)\) | There is a g in C_35 with no f in S_35 for which f disables g. |

### R3: alters — x036–x047

| Entry | Formal statement | Reading |
|---|---|---|
| x036 | \(\forall f\in S_{36}\; \exists g\in C_{36}:\; R_{3}(f,g)\) | Every member of S_36 alters an outcome of at least one member of C_36. |
| x037 | \(\forall f\in S_{37}\; \forall g\in C_{37}:\; \neg R_{3}(f,g)\) | No member of S_37 alters an outcome of any member of C_37. |
| x038 | \(\forall f\in S_{38}\; \forall g\in C_{38}:\; R_{3}(f,g)\) | Every member of S_38 alters an outcome of every member of C_38. |
| x039 | \(\exists f\in S_{39}\; \exists g\in C_{39}:\; R_{3}(f,g)\) | At least one member of S_39 alters an outcome of at least one member of C_39. |
| x040 | \(\exists f\in S_{40}\; \forall g\in C_{40}:\; R_{3}(f,g)\) | At least one member of S_40 alters an outcome of every member of C_40. |
| x041 | \(\forall g\in C_{41}\; \exists f\in S_{41}:\; R_{3}(f,g)\) | For every member of C_41, at least one member of S_41 alters an outcome of it. |
| x042 | \(\exists g\in C_{42}\; \forall f\in S_{42}:\; R_{3}(f,g)\) | There is a member of C_42 such that every member of S_42 alters an outcome of it. |
| x043 | \(\forall f\in S_{43}\; \exists g\in C_{43}:\; \neg R_{3}(f,g)\) | For every f in S_43, there is a g in C_43 for which f does not alter any outcome of g. |
| x044 | \(\exists f\in S_{44}\; \exists g\in C_{44}:\; \neg R_{3}(f,g)\) | There are f in S_44 and g in C_44 for which f does not alter any outcome of g. |
| x045 | \(\exists f\in S_{45}\; \forall g\in C_{45}:\; \neg R_{3}(f,g)\) | There is an f in S_45 with no g in C_45 for which f alters an outcome of g. |
| x046 | \(\forall g\in C_{46}\; \exists f\in S_{46}:\; \neg R_{3}(f,g)\) | For every g in C_46, there is an f in S_46 for which f does not alter any outcome of g. |
| x047 | \(\exists g\in C_{47}\; \forall f\in S_{47}:\; \neg R_{3}(f,g)\) | There is a g in C_47 with no f in S_47 for which f alters an outcome of g. |

### R4: input covered — x048–x059

| Entry | Formal statement | Reading |
|---|---|---|
| x048 | \(\forall f\in S_{48}\; \exists g\in C_{48}:\; R_{4}(f,g)\) | Every member of S_48 is input-covered by at least one member of C_48. |
| x049 | \(\forall f\in S_{49}\; \forall g\in C_{49}:\; \neg R_{4}(f,g)\) | No member of S_49 is input-covered by any member of C_49. |
| x050 | \(\forall f\in S_{50}\; \forall g\in C_{50}:\; R_{4}(f,g)\) | Every member of S_50 is input-covered by every member of C_50. |
| x051 | \(\exists f\in S_{51}\; \exists g\in C_{51}:\; R_{4}(f,g)\) | At least one member of S_51 is input-covered by at least one member of C_51. |
| x052 | \(\exists f\in S_{52}\; \forall g\in C_{52}:\; R_{4}(f,g)\) | At least one member of S_52 is input-covered by every member of C_52. |
| x053 | \(\forall g\in C_{53}\; \exists f\in S_{53}:\; R_{4}(f,g)\) | For every member of C_53, at least one member of S_53 is input-covered by it. |
| x054 | \(\exists g\in C_{54}\; \forall f\in S_{54}:\; R_{4}(f,g)\) | There is a member of C_54 such that every member of S_54 is input-covered by it. |
| x055 | \(\forall f\in S_{55}\; \exists g\in C_{55}:\; \neg R_{4}(f,g)\) | For every f in S_55, there is a g in C_55 for which f is not input-covered by g. |
| x056 | \(\exists f\in S_{56}\; \exists g\in C_{56}:\; \neg R_{4}(f,g)\) | There are f in S_56 and g in C_56 for which f is not input-covered by g. |
| x057 | \(\exists f\in S_{57}\; \forall g\in C_{57}:\; \neg R_{4}(f,g)\) | There is an f in S_57 with no g in C_57 for which f is input-covered by g. |
| x058 | \(\forall g\in C_{58}\; \exists f\in S_{58}:\; \neg R_{4}(f,g)\) | For every g in C_58, there is an f in S_58 for which f is not input-covered by g. |
| x059 | \(\exists g\in C_{59}\; \forall f\in S_{59}:\; \neg R_{4}(f,g)\) | There is a g in C_59 with no f in S_59 for which f is input-covered by g. |

### R5: restriction — x060–x071

| Entry | Formal statement | Reading |
|---|---|---|
| x060 | \(\forall f\in S_{60}\; \exists g\in C_{60}:\; R_{5}(f,g)\) | Every member of S_60 is a restriction of at least one member of C_60. |
| x061 | \(\forall f\in S_{61}\; \forall g\in C_{61}:\; \neg R_{5}(f,g)\) | No member of S_61 is a restriction of any member of C_61. |
| x062 | \(\forall f\in S_{62}\; \forall g\in C_{62}:\; R_{5}(f,g)\) | Every member of S_62 is a restriction of every member of C_62. |
| x063 | \(\exists f\in S_{63}\; \exists g\in C_{63}:\; R_{5}(f,g)\) | At least one member of S_63 is a restriction of at least one member of C_63. |
| x064 | \(\exists f\in S_{64}\; \forall g\in C_{64}:\; R_{5}(f,g)\) | At least one member of S_64 is a restriction of every member of C_64. |
| x065 | \(\forall g\in C_{65}\; \exists f\in S_{65}:\; R_{5}(f,g)\) | For every member of C_65, at least one member of S_65 is a restriction of it. |
| x066 | \(\exists g\in C_{66}\; \forall f\in S_{66}:\; R_{5}(f,g)\) | There is a member of C_66 such that every member of S_66 is a restriction of it. |
| x067 | \(\forall f\in S_{67}\; \exists g\in C_{67}:\; \neg R_{5}(f,g)\) | For every f in S_67, there is a g in C_67 for which f is not a restriction of g. |
| x068 | \(\exists f\in S_{68}\; \exists g\in C_{68}:\; \neg R_{5}(f,g)\) | There are f in S_68 and g in C_68 for which f is not a restriction of g. |
| x069 | \(\exists f\in S_{69}\; \forall g\in C_{69}:\; \neg R_{5}(f,g)\) | There is an f in S_69 with no g in C_69 for which f is a restriction of g. |
| x070 | \(\forall g\in C_{70}\; \exists f\in S_{70}:\; \neg R_{5}(f,g)\) | For every g in C_70, there is an f in S_70 for which f is not a restriction of g. |
| x071 | \(\exists g\in C_{71}\; \forall f\in S_{71}:\; \neg R_{5}(f,g)\) | There is a g in C_71 with no f in S_71 for which f is a restriction of g. |

### R6: conflicts — x072–x083

| Entry | Formal statement | Reading |
|---|---|---|
| x072 | \(\forall f\in S_{72}\; \exists g\in C_{72}:\; R_{6}(f,g)\) | Every member of S_72 conflicts with at least one member of C_72. |
| x073 | \(\forall f\in S_{73}\; \forall g\in C_{73}:\; \neg R_{6}(f,g)\) | No member of S_73 conflicts with any member of C_73. |
| x074 | \(\forall f\in S_{74}\; \forall g\in C_{74}:\; R_{6}(f,g)\) | Every member of S_74 conflicts with every member of C_74. |
| x075 | \(\exists f\in S_{75}\; \exists g\in C_{75}:\; R_{6}(f,g)\) | At least one member of S_75 conflicts with at least one member of C_75. |
| x076 | \(\exists f\in S_{76}\; \forall g\in C_{76}:\; R_{6}(f,g)\) | At least one member of S_76 conflicts with every member of C_76. |
| x077 | \(\forall g\in C_{77}\; \exists f\in S_{77}:\; R_{6}(f,g)\) | For every member of C_77, at least one member of S_77 conflicts with it. |
| x078 | \(\exists g\in C_{78}\; \forall f\in S_{78}:\; R_{6}(f,g)\) | There is a member of C_78 such that every member of S_78 conflicts with it. |
| x079 | \(\forall f\in S_{79}\; \exists g\in C_{79}:\; \neg R_{6}(f,g)\) | For every f in S_79, there is a g in C_79 for which f does not conflict with g. |
| x080 | \(\exists f\in S_{80}\; \exists g\in C_{80}:\; \neg R_{6}(f,g)\) | There are f in S_80 and g in C_80 for which f does not conflict with g. |
| x081 | \(\exists f\in S_{81}\; \forall g\in C_{81}:\; \neg R_{6}(f,g)\) | There is an f in S_81 with no g in C_81 for which f conflicts with g. |
| x082 | \(\forall g\in C_{82}\; \exists f\in S_{82}:\; \neg R_{6}(f,g)\) | For every g in C_82, there is an f in S_82 for which f does not conflict with g. |
| x083 | \(\exists g\in C_{83}\; \forall f\in S_{83}:\; \neg R_{6}(f,g)\) | There is a g in C_83 with no f in S_83 for which f conflicts with g. |

### R7: can feed — x084–x095

| Entry | Formal statement | Reading |
|---|---|---|
| x084 | \(\forall f\in S_{84}\; \exists g\in C_{84}:\; R_{7}(f,g)\) | Every member of S_84 can feed into at least one member of C_84. |
| x085 | \(\forall f\in S_{85}\; \forall g\in C_{85}:\; \neg R_{7}(f,g)\) | No member of S_85 can feed into any member of C_85. |
| x086 | \(\forall f\in S_{86}\; \forall g\in C_{86}:\; R_{7}(f,g)\) | Every member of S_86 can feed into every member of C_86. |
| x087 | \(\exists f\in S_{87}\; \exists g\in C_{87}:\; R_{7}(f,g)\) | At least one member of S_87 can feed into at least one member of C_87. |
| x088 | \(\exists f\in S_{88}\; \forall g\in C_{88}:\; R_{7}(f,g)\) | At least one member of S_88 can feed into every member of C_88. |
| x089 | \(\forall g\in C_{89}\; \exists f\in S_{89}:\; R_{7}(f,g)\) | For every member of C_89, at least one member of S_89 can feed into it. |
| x090 | \(\exists g\in C_{90}\; \forall f\in S_{90}:\; R_{7}(f,g)\) | There is a member of C_90 such that every member of S_90 can feed into it. |
| x091 | \(\forall f\in S_{91}\; \exists g\in C_{91}:\; \neg R_{7}(f,g)\) | For every f in S_91, there is a g in C_91 for which f cannot feed into g. |
| x092 | \(\exists f\in S_{92}\; \exists g\in C_{92}:\; \neg R_{7}(f,g)\) | There are f in S_92 and g in C_92 for which f cannot feed into g. |
| x093 | \(\exists f\in S_{93}\; \forall g\in C_{93}:\; \neg R_{7}(f,g)\) | There is an f in S_93 with no g in C_93 for which f can feed into g. |
| x094 | \(\forall g\in C_{94}\; \exists f\in S_{94}:\; \neg R_{7}(f,g)\) | For every g in C_94, there is an f in S_94 for which f cannot feed into g. |
| x095 | \(\exists g\in C_{95}\; \forall f\in S_{95}:\; \neg R_{7}(f,g)\) | There is a g in C_95 with no f in S_95 for which f can feed into g. |

### R8: safely feeds — x096–x107

| Entry | Formal statement | Reading |
|---|---|---|
| x096 | \(\forall f\in S_{96}\; \exists g\in C_{96}:\; R_{8}(f,g)\) | Every member of S_96 safely feeds into at least one member of C_96. |
| x097 | \(\forall f\in S_{97}\; \forall g\in C_{97}:\; \neg R_{8}(f,g)\) | No member of S_97 safely feeds into any member of C_97. |
| x098 | \(\forall f\in S_{98}\; \forall g\in C_{98}:\; R_{8}(f,g)\) | Every member of S_98 safely feeds into every member of C_98. |
| x099 | \(\exists f\in S_{99}\; \exists g\in C_{99}:\; R_{8}(f,g)\) | At least one member of S_99 safely feeds into at least one member of C_99. |
| x100 | \(\exists f\in S_{100}\; \forall g\in C_{100}:\; R_{8}(f,g)\) | At least one member of S_100 safely feeds into every member of C_100. |
| x101 | \(\forall g\in C_{101}\; \exists f\in S_{101}:\; R_{8}(f,g)\) | For every member of C_101, at least one member of S_101 safely feeds into it. |
| x102 | \(\exists g\in C_{102}\; \forall f\in S_{102}:\; R_{8}(f,g)\) | There is a member of C_102 such that every member of S_102 safely feeds into it. |
| x103 | \(\forall f\in S_{103}\; \exists g\in C_{103}:\; \neg R_{8}(f,g)\) | For every f in S_103, there is a g in C_103 for which f does not safely feed into g. |
| x104 | \(\exists f\in S_{104}\; \exists g\in C_{104}:\; \neg R_{8}(f,g)\) | There are f in S_104 and g in C_104 for which f does not safely feed into g. |
| x105 | \(\exists f\in S_{105}\; \forall g\in C_{105}:\; \neg R_{8}(f,g)\) | There is an f in S_105 with no g in C_105 for which f safely feeds into g. |
| x106 | \(\forall g\in C_{106}\; \exists f\in S_{106}:\; \neg R_{8}(f,g)\) | For every g in C_106, there is an f in S_106 for which f does not safely feed into g. |
| x107 | \(\exists g\in C_{107}\; \forall f\in S_{107}:\; \neg R_{8}(f,g)\) | There is a g in C_107 with no f in S_107 for which f safely feeds into g. |

### R9: commutes — x108–x119

| Entry | Formal statement | Reading |
|---|---|---|
| x108 | \(\forall f\in S_{108}\; \exists g\in C_{108}:\; R_{9}(f,g)\) | Every member of S_108 commutes with at least one member of C_108. |
| x109 | \(\forall f\in S_{109}\; \forall g\in C_{109}:\; \neg R_{9}(f,g)\) | No member of S_109 commutes with any member of C_109. |
| x110 | \(\forall f\in S_{110}\; \forall g\in C_{110}:\; R_{9}(f,g)\) | Every member of S_110 commutes with every member of C_110. |
| x111 | \(\exists f\in S_{111}\; \exists g\in C_{111}:\; R_{9}(f,g)\) | At least one member of S_111 commutes with at least one member of C_111. |
| x112 | \(\exists f\in S_{112}\; \forall g\in C_{112}:\; R_{9}(f,g)\) | At least one member of S_112 commutes with every member of C_112. |
| x113 | \(\forall g\in C_{113}\; \exists f\in S_{113}:\; R_{9}(f,g)\) | For every member of C_113, at least one member of S_113 commutes with it. |
| x114 | \(\exists g\in C_{114}\; \forall f\in S_{114}:\; R_{9}(f,g)\) | There is a member of C_114 such that every member of S_114 commutes with it. |
| x115 | \(\forall f\in S_{115}\; \exists g\in C_{115}:\; \neg R_{9}(f,g)\) | For every f in S_115, there is a g in C_115 for which f does not commute with g. |
| x116 | \(\exists f\in S_{116}\; \exists g\in C_{116}:\; \neg R_{9}(f,g)\) | There are f in S_116 and g in C_116 for which f does not commute with g. |
| x117 | \(\exists f\in S_{117}\; \forall g\in C_{117}:\; \neg R_{9}(f,g)\) | There is an f in S_117 with no g in C_117 for which f commutes with g. |
| x118 | \(\forall g\in C_{118}\; \exists f\in S_{118}:\; \neg R_{9}(f,g)\) | For every g in C_118, there is an f in S_118 for which f does not commute with g. |
| x119 | \(\exists g\in C_{119}\; \forall f\in S_{119}:\; \neg R_{9}(f,g)\) | There is a g in C_119 with no f in S_119 for which f commutes with g. |


## 5. Formal propagation

### 5.1 Consequences of the relation definitions

For all f, g:

\[
\begin{aligned}
R_0(f,g)&\iff R_1(f,g)\lor R_2(f,g)\lor R_3(f,g),\\
R_1(f,g)&\Rightarrow R_7(f,g),\\
R_3(f,g)&\Rightarrow R_7(f,g),\\
R_5(f,g)&\iff R_4(f,g)\land\neg R_6(f,g),\\
R_4(f,g)&\Rightarrow\neg R_1(f,g),\\
R_8(f,g)&\Rightarrow\neg R_2(f,g),\\
R_8(f,g)\land D_f\ne\varnothing&\Rightarrow R_7(f,g).
\end{aligned}
\]

In particular, no relevance is equivalent to no enabling, no disabling, and no outcome alteration. A displayed biconditional may be used in either direction when its premises are known. Do not infer a specific kind of influence merely from knowing that some influence exists. The mechanism and the target witness can differ from source to source: a quantified relevance claim does not require a single mechanism or a single shared target.

Input coverage and restriction are reflexive and transitive:

\[
R_k(f,f),\qquad
R_k(f,g)\land R_k(g,h)\Rightarrow R_k(f,h),
\quad k\in\{4,5\}.
\]

Restriction is also antisymmetric: mutual restrictions are the same partial function. Mutual input coverage establishes only equal domains. Conflict is symmetric and irreflexive; commutation is symmetric and reflexive. Relevance, feeding, safe feeding, conflict, and commutation are not assumed transitive.

Two useful composition identities are

\[
R_7(f,g)\iff\operatorname{dom}(g\circ f)\ne\varnothing,
\qquad
R_8(f,g)\iff\operatorname{dom}(g\circ f)=D_f.
\]

Safe pipelines propagate through composition, rather than by falsely declaring safe feeding transitive:

\[
R_8(f,g)\land R_8(g,h)
\Rightarrow
\operatorname{dom}(h\circ g\circ f)=D_f.
\]

If composed functions are to be used as structures in further rows, explicitly add them to \(\mathcal F\), or choose \(\mathcal F\) closed under composition.

### 5.2 Propagation through quantifiers

These statements compare forms on the same S, C and R. The exact complement pairs are:

\[
\neg Q_0\iff Q_9,\quad
\neg Q_1\iff Q_3,\quad
\neg Q_2\iff Q_8,\quad
\neg Q_4\iff Q_7,\quad
\neg Q_5\iff Q_{11},\quad
\neg Q_6\iff Q_{10}.
\]

These equivalences remain valid when either set is empty. Notice that Q0 and Q1, corresponding to the original two sentence forms, are **not** complements. If S is nonempty they cannot both hold; if S is empty they both hold. If there are several sources, some may have a related target while others have none, making both forms false.

When **both S and C are nonempty**, the following implication chains hold:

\[
Q_2\Rightarrow Q_4\Rightarrow Q_5\Rightarrow Q_3,
\qquad Q_2\Rightarrow Q_6\Rightarrow Q_0\Rightarrow Q_3,
\]
\[
Q_1\Rightarrow Q_9\Rightarrow Q_{10}\Rightarrow Q_8,
\qquad Q_1\Rightarrow Q_{11}\Rightarrow Q_7\Rightarrow Q_8.
\]

The middle arrows Q4⇒Q5, Q6⇒Q0, Q9⇒Q10, and Q11⇒Q7 need no nonemptiness assumption. For the other arrows, retain the stated guards rather than inferring existence from a universal claim.

### 5.3 Lifting relation inclusions

If \(R\subseteq T\), every positive form of R implies the same positive form of T:

\[
Q_q(R;S,C)\Rightarrow Q_q(T;S,C),
\quad q\in\{0,2,3,4,5,6\}.
\]

For the negative forms, the direction reverses:

\[
Q_q(T;S,C)\Rightarrow Q_q(R;S,C),
\quad q\in\{1,7,8,9,10,11\}.
\]

For example, every enabling edge is a relevance edge. If A12=A0, B12=B0, and C12=C0, then x012⇒x000. If A13=A1, B13=B1, and C13=C1, then x001⇒x013. Without such bridges between the indexed sets, those cross-row implications do not follow.

### 5.4 Propagation across sets

For any fixed formula body, a universal quantifier can be restricted to a smaller set; an existential quantifier can be extended to a larger set. This applies independently at either nesting level, and applies to both positive and negative literals.

For example, if \(S'\subseteq S\) and \(C\subseteq C'\), then

\[
Q_0(R;S,C)\Rightarrow Q_0(R;S',C').
\]

An all-pairs assertion, positive or negative, restricts to smaller source and target sets. An existing witness remains valid when the set containing it expands. Reversing these directions generally requires additional evidence.

### 5.5 Propagation along relation paths

For relations R, T on functional structures, define

\[
(R;T)(f,h)\iff\exists g\in\mathcal F:R(f,g)\land T(g,h),
\]
\[
R^{-1}(g,f)\iff R(f,g),\qquad
R^+=\bigcup_{n\ge1}R^n,\qquad
R^*=I\cup R^+.
\]

Here I is identity on structures. Relational composition is associative. From R(f,g) and T(g,h), infer (R;T)(f,h). The general inference from an R;R edge to a direct R edge requires transitivity; a particular direct edge can also be established by separate evidence.

Define **propagated relevance** as \(R_0^+\), including both direct edges and longer paths. A relevance path then propagates formally, without claiming that the first structure directly changes the final structure. A cycle can make a structure indirectly relevant to itself. Because the intermediate relation witnesses may involve different states, a relation path alone does not establish an executable causal sequence at one state.

This algebra also supplies union, intersection, and complement relative to \(\mathcal F^2\). The 120 rows form the fixed core; composite and path relations provide an extensible vocabulary beyond it.

## 6. Worked inference

Take \(\Omega=\{0,1,2\}\) and define

\[
f=\{0\mapsto1\},\qquad
g=\{1\mapsto2\},\qquad
h=\{2\mapsto2\}.
\]

At state 0, f enables g, so R1(f,g), R0(f,g), and R7(f,g). At state 1, g enables h, so R1(g,h), R0(g,h), and R7(g,h). Thus \((R_0;R_0)(f,h)\) and \(R_0^+(f,h)\).

But direct relevance R0(f,h) is false: at f's only input, 0, h is undefined both before f executes and after f produces 1. The path is valid; direct transitivity would be an error.

Both safe-feed premises R8(f,g) and R8(g,h) hold, and the composed pipeline \(h\circ g\circ f\) is defined at 0. Yet R8(f,h) is false. This illustrates why composition is the correct propagation operation for pipelines.

If S={f}, C={g}, and the appropriate row scopes are identified with these sets, the “each source enables some target” schema x012 holds and implies the relevance schema x000.

## 7. A disciplined knowledge system

1. Declare \(\Omega\), the functional structures, and the A, B, C sets. Check types and required nonemptiness conditions.
2. Compute relation facts from complete function definitions, or record explicitly justified positive and negative facts.
3. Instantiate row schemas with their actual sets. Keep source and target witnesses for existential claims. Universal claims require a proof or an exhaustive check of the declared finite scope.
4. Apply relation inclusions, the guarded quantifier rules, set rules, and relational composition until the chosen finite fact vocabulary stops changing.
5. Flag a positive and negative fact about the same pair, or a proposition and its exact complement, as inconsistent. Resolve the conflict before treating the knowledge base as a consistent classical theory.

Under incomplete knowledge, an absent positive fact is **unknown**, not false. A negative fact requires a derivation, complete evaluation, or an explicit justified assertion. If sets later expand, recheck universal claims whose scopes expanded; do not blindly retain cached conclusions.

The model-theoretic meaning of entailment is \(K\models\varphi\): every interpretation satisfying the declared definitions and facts K satisfies \(\varphi\). The displayed propagation rules are sound consequences of the model; they are not claimed to be a complete theorem prover for every formula expressible in it.

For finite fully specified functions and sets, each of the 120 instances can be evaluated exactly. Relational reachability and monotone inference over a fixed finite fact vocabulary have terminating fixed-point computations. Generating unrestricted new composite expressions instead requires an explicit bound or normalization.
