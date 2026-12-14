Revised Research and CPC Paper Plan: Jarah Diagrams as a State-Oriented Calculus for LSPT
Publication thesis and recommended title
The paper should be reorganized around a substantially different thesis from the one I recommended previously. After studying the two MathLimbo posts, comparing them with Guo–Evslin's LSPT papers and with older diagrammatic perturbation theories, and inspecting all seventeen supplied diagram files, the strongest publication strategy is to make Jarah diagrams themselves the principal scientific contribution. The passive field operator

[ \varphi(x)=D_f\phi(x)D_f^\dagger=\phi(x)-f(x) ]

should remain in the paper because it gives a clean operator language for the kink-sector perturbative variables, but it should serve as the framework in which the diagrammatic calculus is defined rather than as the main novelty claim. The current draft already contains the passive formulation, normal-mode expansion, translation constraint, higher-order state recursion, and related perturbative machinery, so much of that material can be repurposed rather than discarded. 

The most suitable title, in my view, is:

Jarah Diagrams for Perturbative Kink States in Linearized Soliton Perturbation Theory

This title makes the new object immediately visible while remaining technically descriptive. A somewhat more conservative title, useful if you prefer not to put a newly coined name in the title, is Diagrammatic Construction of Perturbative Kink States in Linearized Soliton Perturbation Theory. Two other defensible variants are A State-Oriented Diagrammatic Calculus for Linearized Soliton Perturbation Theory and Jarah Diagrams: A Diagrammatic Calculus for Quantum Kink States.

This direction is compatible with Chinese Physics C provided that the article is presented as a concrete theoretical-physics method with demonstrable calculations rather than primarily as a conceptual essay. CPC's stated scope includes particle physics, its manuscripts must be in English, and its regular papers are expected to contain original research organized into at least three numbered main sections. The journal also prefers LaTeX and requires figures to remain legible at publication size, which matters here because the diagrams are central scientific content rather than decoration. 

The central claim should be formulated approximately as follows:

We develop a systematic graphical calculus, called Jarah diagrams, for constructing perturbative quantum kink states in Hamiltonian linearized soliton perturbation theory. A Jarah diagram represents an operator acting on a lower-order Fock-space component of a state and records the resulting Fock sector, momentum constraints, contractions, vertex factors, combinatorial multiplicities, perturbative order and, after the perturbative resolvent is included, the energy denominators required for the state coefficient. The resulting algebraic contribution can therefore be reconstructed directly from the graph.

The last sentence must be demonstrated rather than asserted. That demonstration should be the main technical achievement of the paper.

The coupling convention should be fixed from the first page onward as

[ \boxed{\lambda\equiv g^2}. ]

With the usual kink scaling (f\sim g^{-1}), the interaction hierarchy should consequently be organized as

[ H=Q_0+H_2+gH_3+g^2H_4+\cdots, ]

and a perturbative state may be written schematically as

[ |\Psi\rangle
|\Psi\rangle_0 +g|\Psi\rangle_1 +g^2|\Psi\rangle_2+\cdots. ]

This is consistent with the convention used in the Guo–Evslin LSPT literature, where the Hamiltonian is naturally written with (g^{-2}V(g\phi)). It should not be implemented by a blind replacement (\lambda\mapsto g^2); the field scaling, background scaling, vertex normalization and counterterm order must all be audited simultaneously. 

What is genuinely new, and what is inherited
The literature comparison changes the novelty statement in an important way. It would not be defensible to claim that Jarah diagrams are the first diagrams ever used for kink perturbation theory, the first diagrams for Hamiltonian perturbation theory, or the first diagrams representing perturbative wavefunctions. However, the comparison does support a narrower and, in my judgment, stronger claim.

Established LSPT. Guo and Evslin already developed the Hamiltonian framework in which kink states are constructed perturbatively using a displacement operator, kink normal modes, a perturbative translation constraint and ordinary time-independent perturbation theory. Their 2021 paper An Alternative to Collective Coordinates explicitly describes a possible passive transformation (\eta=\phi-f), although they choose an active transformation of the Hamiltonian and momentum instead. Their subsequent work constructs excited kink states and higher-order corrections in the Schrödinger picture. Thus the displacement operator, kink-sector Hamiltonian, normal-mode Fock space, primary/descendant state structure and perturbative translation constraint must be credited to that line of work rather than presented as new here. See Evslin and Guo, arXiv:2101.08028, DOI 10.1103/PhysRevD.103.L041701, and arXiv:2104.03612, DOI 10.1140/epjc/s10052-021-09739-9. 

Guo and Evslin also already sketched a diagrammatic method. In Sec. 5 of Excited Kinks as Quantum States, they assign an (n)-point interaction vertex, normal-mode factors to attached lines, (1/(2\omega_k)) factors to internal normal-mode lines, energy denominators to all but the final vertex and ordinary Feynman-like symmetry factors. They explicitly note, however, that zero-mode contributions create an ambiguity over whether a vertex should represent (H') or (P'), and they leave the development of (P')-based diagrammatics to future work. Therefore the new paper must not say “we introduce diagrammatics into LSPT”; it should say that it develops a systematic state-oriented graphical grammar beyond the earlier sketch. 

Nor is the idea of representing perturbative eigenvectors graphically new in general quantum mechanics. Diagrammatic Rayleigh–Schrödinger perturbation theory goes back at least to Bloch's work in the 1950s; modern work explicitly constructs normalized eigenvectors with Bloch-type diagrams. Goldstone and linked-cluster methods likewise organize perturbative wavefunctions, energies and matrix elements graphically in many-body theory. Pommerening and DiVincenzo, for example, describe diagrammatic expressions for eigenenergies and eigenvectors and trace them to Bloch; Brandow derives linked expansions for total wavefunctions and transition amplitudes; Kelly applies Brueckner–Goldstone perturbation theory to wavefunction corrections. Relevant identifiers are arXiv:2105.05009, DOI 10.1007/s00023-021-01150-0; DOI 10.1103/RevModPhys.39.771; and DOI 10.1103/PhysRev.136.B896. 

What appears distinctive in the author material is more specific. A Jarah diagram is explicitly organized as an operator-on-state map. The central vertex separates the lower-order input Fock component on the right from the higher-order output component on the left; vertical cuts count the mesons in the corresponding Fock sector; the arrows do not represent fermion flow or physical time, but the direction in which perturbative order increases. This interpretation is already visible in the author's earlier explanation of the Jarah symbol and is borne out by the supplied jarahDiagram.webp. 

The October 2025 rules add a further graphical algorithm that is not present in the Guo–Evslin sketch: only independent momenta are labeled; red circles are attachment sites that must be paired to state legs; equivalent pairings define a multiplicity; fully and half-labeled circles are distinguished; removable circles are converted into regular propagator arrows after imposing momentum conservation; unremovable circles represent an excess delta function and hence a factor such as ((2\pi)^3\delta^3(0)); and the output state is read from the leftmost external legs. The author explicitly states that each independent momentum then contributes its integration measure and that the remaining vertex and propagator factors can be read off sequentially. 

Accordingly, the narrowest strong novelty statement I would recommend is:

To our knowledge, the present work gives the first systematic formulation within LSPT of this particular compositional Jarah-diagram calculus: a graphical map from a lower-order Fock-state component and a Hamiltonian operator component directly to a higher-order state contribution, including a prescribed momentum-label reduction, attachment multiplicity, singular-volume factors and perturbative resolvent denominators.

“To our knowledge” is important. The literature clearly contains state diagrams, energy-denominator diagrams and earlier LSPT diagrammatics separately. What seems new is their specific synthesis into the Jarah grammar and direct diagram-to-state dictionary. That is a defensible priority claim; “the first Feynman-like method for soliton perturbation theory” is not. 

A concise comparison in the paper would help a referee see the distinction:

Framework	What its diagrams primarily encode	Relation to Jarah diagrams
Feynman diagrams	Time-ordered/covariant perturbative contributions to correlation functions or amplitudes	Shares vertices, lines and combinatorics, but Jarah diagrams directly encode Schrödinger-picture state components
Bloch/Rayleigh–Schrödinger diagrams	Perturbative eigenvalue/eigenvector recursions	Establishes precedent for state diagrams and energy denominators
Goldstone/linked-cluster diagrams	Many-body wavefunctions, energies and linked contributions	Establishes precedent for Fock-space state diagrammatics
Guo–Evslin LSPT diagrams	Kink Hamiltonian contributions, normal-mode internal lines and energy denominators	Direct predecessor inside LSPT; leaves parts of zero-mode/(P') diagrammatics undeveloped
Jarah diagrams	Explicit operator-on-state composition with input/output Fock sectors, attachment circles, momentum-label reduction, order arrows and final state read-off	Candidate new contribution of this paper

The paper should therefore be written as an extension and formalization of a known Hamiltonian LSPT programme, not as a replacement for it.

The Jarah calculus that must be formalized
The two author posts contain enough material for a genuine method paper, but they do not yet contain a publication-grade mathematical definition. The paper's core section should transform the current working rules into an unambiguous calculus.

A generic Jarah diagram should first be defined as representing an equation of the form

[ |\Psi_i^{(n)}\rangle
\mathcal O^{(k)} |\Phi_j^{(m)}\rangle, \qquad j<i, ]

with the right side of the central vertex representing the (m)-meson input state and the left side representing the (n)-meson output component. This agrees with jarahDiagram.webp: the graphical orientation is explicitly state-theoretic rather than spacetime-theoretic. The arrows point from right to left because increasing perturbative order runs in that direction; a vertical cut counts the number of Fock-space lines crossing it. The earlier author explanation states this interpretation directly. 

The graphical dictionary should then be stated in a fixed order. The current rules say that numerical labels (1,2,\ldots) denote independent momenta (\vec p_1,\vec p_2,\ldots), while all other momenta are fixed by vertex conservation. The Hamiltonian vertex is placed to the left of the known state; every red circle must attach to another leg or the contribution vanishes; equivalent attachments contribute a combinatorial multiplicity. A circle joining two independently labeled momenta is “fully labeled,” whereas one touching only one independently labeled momentum is “half-labeled.” Labels are rearranged to maximize fully labeled circles; a fully labeled circle then removes one redundant momentum label, and the corresponding circle becomes an arrow. An unremovable circle is classified as a “singular propagator” and represents the residual volume factor ((2\pi)^3\delta^3(0)\equiv\int d^3x). Finally, the left external legs give the output momentum eigenstate, while every surviving independent label generates an integration measure. 

The supplied figures are consistent with that architecture. H3Rules.webp, H4Rules.webp and H5Rules.webp exhibit operator components with different numbers of incoming/outgoing legs and red attachment circles; example.webp illustrates momentum-label elimination and the replacement of a circle by an oriented line; p2Fundamental.webp and p2FundamentalDiagrams.webp organize second-order contributions as compositions of Hamiltonian blocks with lower-order state diagrams; H3Minus1OnP23.webp, H3Minus3On2.webp, H3Minus3On4.webp, H3Minus3OnP25.webp, H4Minus2OnP14.webp and H40OnP12.webp provide concrete operator-on-state compositions. 3rdOrderReducible.webp and the later diagrams show that the method is also being used to recognize reducible structures. All seventeen supplied image files were accessible and inspected. Several, however, are rasterized with very low contrast and some symbols are difficult to distinguish at normal size; for a CPC submission they should be redrawn as vector figures with a common legend. CPC explicitly requires figure details and lettering to remain clearly legible and prefers EPS or PDF for figures. 

There are several points that must be made precise before the paper can claim that the algebraic expression is uniquely readable from a graph:

The meanings of the red open circle, ordinary line, arrow, black (X), red-circled (X), central vertex, state blob and any dashed separator need one authoritative legend. At present, a reader must infer some of these from examples.

The word propagator is presently overloaded. Guo–Evslin use an internal normal-mode line for (1/(2\omega_k)), while the Jarah posts also use graphical connections and post-inversion denominators in a propagator-like role. The article should distinguish, for example, an equal-time contraction line from a resolvent denominator. 

The present author post explicitly says that its first-stage diagrams calculate quantities such as (H_3|\vec p\rangle_1) and (H_4|\Omega\rangle_2), and that a further inversion is needed to obtain the final state. The second post then absorbs this inversion into state-diagram rules. A paper claiming “read the state directly from the graph” therefore needs either a formal two-stage semantics—operator-action graph followed by resolvent graph—or a single unified notation in which the resolvent denominator is graphically explicit. 

The superscripts on objects such as (H_3^{(3)},H_3^{(1)},H_3^{(-1)},H_3^{(-3)}) and (H_4^{(4)},H_4^{(2)},H_4^{(0)}) must be formally defined as changes in meson number. This is intuitive from the examples, but it must not be left to inference.

The symmetry convention should be normalized. The rules post acknowledges that some numerical factors are absorbed into the vertex definitions even though they could instead be regarded as symmetry factors. A referee will reasonably ask whether the same graph can acquire a different coefficient under another decomposition. One canonical convention should be chosen and checked by explicit bosonic operator counting. 

The “maximize the number of fully labeled circles” prescription needs a small proof of label-choice invariance. If two equally maximal labelings exist, both must yield the same set of independent integrals and the same Jacobian/delta-function factors.

The ((2\pi)^3\delta^3(0)) rule should be formulated with a finite-volume or wave-packet regulator. The author's post calls one such factor an infrared divergence, but an extensive spatial-volume factor is not automatically the same physical phenomenon as an infrared singularity. That distinction should be explicit. 

“Reducible” should receive a graph-theoretic definition. At present the supplied reducible diagrams make the intended factorization visually plausible, but the paper should state exactly which cut or subdiagram criterion defines reducibility and what algebraic factorization follows.

These are not reasons to abandon the method. They are precisely the tasks that can turn an inventive private notation into a publishable calculational formalism.

Recommended CPC article structure
I recommend a six-section main paper, with the diagrammatic formalism occupying roughly half of the article. The article need not reproduce every third-order example from the posts; a compact but rigorous presentation is more persuasive.

Main section	Purpose and indispensable content
Introduction	Motivate the need to calculate quantum kink states, not merely energies. Briefly review LSPT and cite Guo–Evslin. Explain that their 2021 work already contains a sketch of diagrammatic LSPT. State the remaining problem: higher-order operator actions and Fock-state recursions rapidly become algebraically cumbersome. Introduce Jarah diagrams and state the precise novelty claim above. End with a short roadmap.
Hamiltonian LSPT and kink-state recursion	Give only the framework required by the diagrams. Define the single Schrödinger-picture Hamiltonian, (D_f), the passive field (\varphi=D_f\phi D_f^\dagger), kink normal modes and the perturbative hierarchy (H=Q_0+H_2+gH_3+g^2H_4+\cdots). Define Fock components and the state expansion. Explain primary versus descendant components only if both enter the diagrammatics. Make a clear “inherited versus present work” paragraph.
Jarah diagrams and the read-off dictionary	This is the centerpiece. Define the graph syntax, direction of perturbative order, input/output Fock sectors, Hamiltonian vertices, red-circle attachment rule, momentum labels, conservation rules, fully/half-labeled circles, regular and singular connections, multiplicities, coupling degree and output state. Then define the transition from the operator-action graph to the final-state graph by the reduced resolvent. State an algorithm that converts every admissible graph into an algebraic term.
Perturbative kink states from diagrams	Work through at least two examples. First use a simple example taken directly from the supplied material so the graphical grammar is transparent. Then give a genuinely kink-specific LSPT example in the normal-mode basis—preferably one component of the first nontrivial ground-state or excited-state correction—and derive the same result independently by explicit operator algebra. If descendants are diagrammed, include one (P')/translation example here; otherwise state clearly that this paper's calculus is restricted to the Hamiltonian-determined primary sector.
Checks and relation to other diagrammatic methods	Demonstrate equality with direct perturbation theory for a complete order rather than isolated terms. Compare explicitly with Guo–Evslin's Sec. 5 rules and with Bloch/Goldstone diagrams. Check symmetry factors, independent momentum counts, coupling order, volume factors and translation invariance. A familiar one-loop kink mass may appear as a consistency check, but not as the headline result.
Conclusions and outlook	State what has actually been established: a state-oriented LSPT graphical calculus and its tested domain of validity. Discuss extension to (P')-vertices/descendants, automation and higher-order kink states. Leave the (3+1)D domain-wall UV problem and any unverified two-loop result outside the claims of this paper.

This arrangement is much stronger than putting the one-loop mass before the diagrams. It brings the reader to the new method by Section 3 and spends the remainder of the paper demonstrating that the method works.

The passive formulation should occupy perhaps one to one-and-a-half pages, not an independent foundational essay. It is useful because it allows the paper to say exactly what field the Jarah vertices act upon:

[ \phi(x)=f(x)+\varphi(x), \qquad \varphi(x)=D_f\phi(x)D_f^\dagger. ]

Then, after the classical equation removes the linear term,

[ H
Q_0+H_2+gH_3+g^2H_4+\cdots. ]

This makes the perturbative grading behind the arrows in the Jarah diagrams mathematically transparent. But the introduction should explicitly acknowledge that Guo and Evslin had already noted the passive interpretation (\eta=\phi-f), even though they implemented their formalism through an active unitary transformation. The contribution here is the explicit (\varphi)-operator language plus, more importantly, the graphical state calculus built on top of LSPT. 

Worked read-off example and validation programme
A very good pedagogical example already exists in the second author post and in the supplied second-order diagrams. Consider the quartic component acting on a one-meson state. The author gives

[ H_4^{(4)} |\vec p\rangle_0^{(1)}
\frac{g^2}{4} \int \frac{d^3p_1,d^3p_2,d^3p_3}{(2\pi)^9} , \left| \vec p, \vec p_1, \vec p_2, \vec p_3, -\vec p_1-\vec p_2-\vec p_3 \right\rangle_0 . ]

This is exactly the sort of formula the paper should derive from the graph rather than by expanding the operator first. The graph has a quartic state-creating vertex with factor (g^2/4); three independent momentum labels survive, producing three momentum integrals; conservation fixes the fourth newly created momentum to (-\vec p_1-\vec p_2-\vec p_3); the incoming momentum (\vec p) passes into the output state; and the five left external legs identify the final Fock component. These are all features explicitly encoded by the author's rules. 

The final perturbative state requires inversion of the free operator. The author's state rule assigns the same contribution the coefficient

[ -\frac{g^2} {4\left( \omega_1+\omega_2+\omega_3+\omega_{1+2+3} \right)} . ]

Restoring the state and integration measure, the corresponding contribution has the schematic form

[ |\vec p\rangle_2^{(5)} \supset -\frac{g^2}{4} \int \frac{d^3p_1,d^3p_2,d^3p_3}{(2\pi)^9} , \frac{ \left| \vec p, \vec p_1, \vec p_2, \vec p_3, -\vec p_1-\vec p_2-\vec p_3 \right\rangle_0 }{ \omega_1+\omega_2+\omega_3+\omega_{1+2+3} }. ]

That pair of equations is an excellent worked example because it cleanly separates the two semantic layers that the present posts contain: operator action and resolvent inversion. The article should display the Jarah diagram between the two equations and point at every graphical feature that produces a factor. 

For the CPC paper, however, this (3+1)-dimensional plane-wave example should be pedagogical rather than the main physical application. The principal calculation should translate the same grammar into the (1+1)-dimensional kink normal-mode basis. That means replacing plane-wave momentum integrals by the appropriate continuum-plus-bound-state sums and replacing homogeneous vertex factors with localized kink overlaps such as

[ V_{k_1\cdots k_n}
\int dx, V^{(n)}!\big(gf(x)\big) g_{k_1}(x)\cdots g_{k_n}(x), ]

together with zero-mode and shape-mode labels where required. This is a proposed synthesis of the author's graphical rules with the established Guo–Evslin normal-mode formalism, not something already fully demonstrated in the MathLimbo posts. Guo and Evslin's own diagrams already assign normal-mode lines and energy denominators in this kink basis, so the new paper has a natural bridge from their notation to the richer Jarah state grammar. 

The most convincing first kink-specific benchmark would be the complete (O(g)) correction to the kink ground state or to a one-normal-mode excited kink. Guo and Evslin have already derived such state corrections algebraically, which gives you a primary-source answer key. A Jarah derivation that produces exactly the same Fock components, localized vertex factors and energy denominators would be much more relevant to the paper's novelty than merely reproducing the DHN mass. Their method determines the state by first imposing momentum/translation invariance and then using old-fashioned perturbation theory in the kink Hamiltonian. 

Before submission, I would regard the following validation programme as indispensable:

Completeness at fixed order. Prove, preferably by induction on perturbative order, that the attachment algorithm generates every term in (H_r|\Psi_s\rangle) with (r+s=N), and no term twice except where the stated multiplicity accounts for equivalent contractions.
Combinatorial check. For every primitive (H_3) and (H_4) vertex, reproduce the Jarah multiplicity by explicit creation/annihilation-operator commutators. This is especially important because the present post sometimes absorbs factors into the vertex definition. 
Momentum-counting check. Verify that the number of remaining momentum integrals equals the number of independent labels after all delta functions are used. Demonstrate explicitly when a residual delta becomes a volume factor.
Resolvent check. Derive the energy denominator associated with every state vertex from the reduced inverse of (E_0-H_2). This is what turns the method from a picture of operator action into a direct state-calculation calculus.
Coupling grading. Show that each graph's order equals the sum of the orders of its constituent vertices, using (H_3\sim g), (H_4\sim g^2), etc., after the (\lambda=g^2) convention has been consistently fixed.
Kink translation check. If descendants are included diagrammatically, verify (P'|\Psi\rangle=0) to the same perturbative order. If they are not included, say explicitly that Jarah diagrams construct the Hamiltonian-determined primary components and retain the Guo–Evslin algebraic recursion for descendants.
Direct algebra benchmark. Choose one complete order—rather than a few favorable graphs—and compare the sum of all Jarah terms against a separate normal-ordered operator calculation.
Numerical benchmark. Evaluate at least one nontrivial (\phi^4) kink coefficient numerically from both representations. The DHN one-loop mass may then be cited as an additional consistency test, not as the central result.
The unresolved zero-mode question is particularly important. Guo and Evslin explicitly said that their own diagrammatic sketch becomes ambiguous when zero-mode lines can be regarded as arising from either (H') or (P'), and they left (P')-vertex diagrammatics for future development. If the Jarah formalism can give a clean graphical rule for the translation-recursion/descendant sector, that may be the most compelling technical advance over the 2021 sketch. If that rule is not yet mature, do not force it into this article: make the first paper rigorous for primary/Hamiltonian state construction and identify diagrammatic descendants as the next paper. 

One issue visible in the author calculations should also be resolved rather than silently omitted. The later state examples contain a zero-momentum state contribution of the form (|\vec p,0\rangle). Before publication, determine whether it is a genuine zero-momentum meson, a disconnected/vacuum contribution, a finite-volume artifact, a manifestation of a zero mode or a term canceled by another graph. A diagrammatic method is most convincing when apparent anomalies become easier to diagnose, not harder.

Scope, appendices and staged writing order
The paper should be intentionally narrower than the current draft. The material on Borel–Écalle resurgence, sheaves, broad Haag-theorem foundations and category-theoretic quantization should be removed from the CPC article. They do not contribute to establishing the diagrammatic calculus. The speculative (3+1)-dimensional domain-wall logarithm should also be deferred. The supplied posts use a (3+1)D domain wall as a convenient arena for illustrating Jarah rules, but the CPC paper will be cleaner if the physical application is the well-controlled (1+1)D kink LSPT problem. The unverified two-loop kink-mass calculation should not be a claimed result; existing literature already treats two-loop kink masses, and a competing number would trigger a renormalization-scheme comparison that distracts from the diagrammatic contribution. 

Likewise, do not include all the (H_5) and third-order diagrams merely because they have already been drawn. One or two compact higher-order examples are useful to show scalability, but a long catalogue will make the paper look like a calculation notebook rather than a formal method. The full library can instead become supplementary material or a future computational implementation. CPC encourages reproducibility and software/data archiving, so if you later automate diagram generation, sharing the graph catalogue or code would strengthen the paper. 

I would use four appendices. Appendix A: Notation, coupling convention and normal modes should collect the (g^2=\lambda) convention, normalization of bound/continuum modes and Fock-state conventions. Appendix B: Primitive Jarah vertices should give a complete graphical dictionary for the (H_3) and (H_4) components actually used in the paper, including counterterm symbols if needed. Appendix C: Derivation of the read-off theorem should prove momentum-label invariance, multiplicities and resolvent denominators. Appendix D: Algebraic checks and diagram catalogue should place the longer second-order enumeration and direct operator calculations outside the main narrative. If (P') descendants are successfully included, a fifth appendix can contain the translation-vertex dictionary.

The staged writing order should now also change. First, write the mathematical definition of a Jarah diagram and its read-off algorithm without discussing the kink at all beyond the notation required. If that section cannot uniquely turn every chosen graph into one expression, the core contribution is not yet ready. Second, write two explicit operator checks of the primitive rules and settle the symmetry-factor convention. Third, translate the rules into the (1+1)D kink normal-mode basis and calculate one complete nontrivial state correction. Fourth, decide whether the translation/(P') descendant sector can be diagrammed rigorously; include it only if it works cleanly. Fifth, write the compact LSPT/passive-(\varphi) background section around the notation actually used by the diagrams. Sixth, write the literature-comparison section and introduction only after the exact scope of the demonstrated calculus is known. Finally, add the appendices, numerical checks and conclusion.

This ordering is important because the central publishable result is no longer “a passive way to think about LSPT.” It is a claim that the diagrams constitute a calculational language. A calculational language becomes an academic contribution when its syntax is complete, its semantics are unambiguous, its mapping to algebra is proved or exhaustively checked at the claimed order, and it demonstrably reduces a calculation that would otherwise be cumbersome.

Recommended novelty statement and reference backbone
A suitable abstract-level novelty statement would be:

We formulate Jarah diagrams, a state-oriented diagrammatic calculus for Hamiltonian linearized soliton perturbation theory. The diagrams represent the action of perturbative Hamiltonian components on lower-order Fock-space components and encode the output meson sector, momentum constraints, contraction multiplicities and perturbative resolvent denominators. We give an explicit diagram-to-expression dictionary and verify it against direct operator perturbation theory for the (\phi^4) kink. The construction systematizes and extends the diagrammatic sketch of Guo and Evslin while retaining their LSPT treatment of the soliton sector. A passive kink-field operator provides the operator framework in which the diagrammatic rules are stated.

That wording protects the genuine contribution. “Systematizes and extends” is stronger scientifically than an indefensible “first diagrammatic treatment,” because it identifies exactly what has been added.

The minimum literature backbone for the final paper should include Guo and Evslin, An Alternative to Collective Coordinates, arXiv:2101.08028, DOI 10.1103/PhysRevD.103.L041701; Evslin and Guo, Two-Loop Scalar Kinks, arXiv:2012.04912, DOI 10.1103/PhysRevD.103.125011; Evslin and Guo, Excited Kinks as Quantum States, arXiv:2104.03612, DOI 10.1140/epjc/s10052-021-09739-9; and the relevant Evslin papers on the finite quantum kink mass. These establish the LSPT lineage and, especially, the pre-existing diagrammatic sketch that the new method must explicitly distinguish itself from. 

For the broader priority discussion, cite Pommerening and DiVincenzo, Explicit Diagrammatic Solution of Normalised, Nondegenerate Rayleigh–Schrödinger Perturbation Theory, arXiv:2105.05009, DOI 10.1007/s00023-021-01150-0; Brandow, Linked-Cluster Expansions for the Nuclear Many-Body Problem, DOI 10.1103/RevModPhys.39.771; and Kelly, Many-Body Perturbation Theory Applied to Atoms, DOI 10.1103/PhysRev.136.B896. These references prevent an overbroad priority claim while simultaneously making the Jarah distinction sharper: the novelty is not “using graphs to obtain wavefunctions,” but the particular LSPT operator-on-state graphical grammar and its direct read-off construction. 

The two MathLimbo posts should themselves be treated as the primary provenance for the present Jarah rules during drafting: Diagrammatic Rules for Jarah Diagrams of October 12, 2025 defines the momentum, attachment, labeling, singular-factor and read-off rules, while Calculating States Using Diagrams of October 15, 2025 develops the operator-action and state-level examples through higher orders. The former explicitly says that the rules were not standard or widely accepted at the time, which is useful historical evidence of the method's development but is not, by itself, proof of priority. Publication-quality priority must rest on the literature comparison above. 

The resulting CPC paper would therefore have a much sharper identity than the previous plan: Guo–Evslin LSPT supplies the quantum-soliton framework; the passive (\varphi) field supplies a precise operator coordinate; Jarah diagrams supply the new calculational machinery; and direct operator calculations supply the validation. That is the research programme I would use as the basis for writing the paper section by section.