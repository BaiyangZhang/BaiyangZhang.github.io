
Publication Research and Writing Plan for a CPC Article on Passive Linearized Soliton Perturbation Theory
Recommended paper identity and scope
A realistic paper for Chinese Physics C should be built around one narrow claim rather than around the full conceptual program presently contained in the draft. CPC publishes original research in theoretical particle and nuclear physics and accepts regular articles in English; its manuscript guidance asks for the conventional sequence of title, abstract, keywords, main text, acknowledgements, appendices, and references, with the main text divided into at least three numbered sections. 

The strongest publishable core is:

Proposed title:
A Passive Formulation of Linearized Soliton Perturbation Theory for the (1+1)-Dimensional (\phi^4) Kink

A slightly more conservative alternative is:

The Passive Kink-Field Representation in Linearized Soliton Perturbation Theory

The central message should be formulated as follows. The paper is not a new perturbation theory independent of Guo and Evslin. Rather, it develops an operator interpretation of their LSPT framework in which the already-used displacement transformation is recast explicitly as a passive change of field variables inside a single quantum theory. Guo and Evslin's program already uses a nonperturbative displacement/coherent-state operator, treats the soliton and vacuum using a single Hamiltonian, expands in kink normal modes, and imposes translation invariance perturbatively. 
 The paper's potentially new contribution should therefore be stated more narrowly: the systematic introduction and interpretation of the kink-field operator [ \boxed{\varphi(x)\equiv D_f,\phi(x),D_f^\dagger=\phi(x)-f(x)} ] as the perturbative field coordinate appropriate to the kink frame, together with a consistent passive operator language and, if successfully completed, a diagrammatic bookkeeping scheme expressed directly in that representation.

That distinction matters because the present draft already contains the core passive construction, the definition of (\varphi), the shifted Hamiltonian, the normal-mode expansion, Bogoliubov transformation, one-loop diagonalization, zero-mode discussion, higher-order state recursion, and preliminary diagrammatic machinery. It also contains much broader material on resurgence, sheaves, superselection sectors, Haag's theorem, domain walls, and tentative higher-loop claims. 
 The author clarification now fixes the intended emphasis: the paper should be an LSPT paper built explicitly on Guo–Evslin, with (\varphi) and the passive formulation as the candidate contribution, and with (g^2), not (\lambda), as the coupling convention.

The target should be a compact regular article of roughly 12–16 journal pages before appendices, not an encyclopedic treatment. This length is an editorial recommendation rather than a CPC rule; CPC does not impose such a limit in the cited guidance. 

Novelty framing that can survive peer review
The kink-field operator requires careful framing. The algebraic identity [ D_f\phi D_f^\dagger=\phi-f ] is not itself new. Evslin's 2019–2021 papers already use the displacement operator (D_f), transform the Hamiltonian by (D_f^\dagger H D_f), and formulate kink perturbation theory using normal modes of the shifted quadratic Hamiltonian. 
 The 2020 work also explicitly emphasizes constructing the regulated one-soliton Hamiltonian from the vacuum-sector Hamiltonian, precisely to avoid independent regulator-matching prescriptions. 

What may legitimately be presented as new, provided the final paper carries it through consistently, is the status assigned to (\varphi). The paper can define (\varphi) not merely as shorthand for a shifted field appearing after transforming (H), but as the canonical perturbative field variable associated with a passive representation of the same quantum theory: [ \varphi=D_f\phi D_f^\dagger,\qquad \Pi_\varphi=D_f\pi D_f^\dagger=\pi, ] so that [ [\varphi(x),\Pi_\varphi(y)]=i\delta(x-y), ] while the physical field remains [ \phi=\varphi+f. ] The conceptual distinction to demonstrate is therefore between actively creating/translating a state and passively re-expressing operators and the Hamiltonian in a kink-adapted field coordinate. The draft already attempts precisely this distinction. 
 The paper should avoid claiming that the displacement transformation itself, the shifted Hamiltonian, or the normal-mode Fock construction was invented here.

The relation to the usual background-field decomposition should be made explicit: [ \phi_{\rm cl}+\eta \quad\longleftrightarrow\quad f+\varphi. ] Classically these look algebraically identical. The proposed distinction is that (\eta) is often introduced by shifting the classical configuration before quantization, whereas here (\varphi) is defined by an adjoint action after the quantum operator algebra and its renormalization prescription have been fixed. This is the precise place where a meaningful contribution can lie. It is an interpretive/operator reformulation, not a new classical expansion.

The proposed diagrammatic method requires still greater caution. Diagrammatic perturbation theory about soliton backgrounds is old, and Feynman diagrams for kink corrections appeared long before LSPT. For example, older semiclassical treatments explicitly represent two-loop kink/domain-wall contributions by background propagator diagrams. 
 More importantly, Evslin and Guo themselves state in their work on excited kink states that they “sketch a diagrammatic method,” and Evslin's two-loop (\phi^4) paper explicitly displays diagrams representing the separate two-loop LSPT terms. 
 Therefore the manuscript must not say “we introduce the first diagrammatic method for LSPT” on present evidence.

A defensible formulation would be: “We develop a diagrammatic bookkeeping representation adapted to the passive kink-field formulation of LSPT.” If, during writing, the rules turn out to provide a genuinely new mapping between (\varphi)-space vertices, zero-mode insertions, normal-ordering contractions (I(x)), and perturbative state coefficients, then the novelty claim can later be sharpened. Until a systematic literature comparison establishes that distinction, priority language should remain cautious.

The coupling convention should be changed globally before drafting equations. From this point onward, [ \boxed{\lambda\equiv g^2}. ] Thus every occurrence of (\lambda^a) becomes (g^{2a}). In particular, [ Q_0=\frac{m^3}{3g^2}, \qquad f(x)\sim g^{-1}, \qquad H_3\sim g, \qquad H_4\sim g^2, ] and the state expansion is naturally [ |\Psi\rangle=|\Psi\rangle_0+g|\Psi\rangle_1+g^2|\Psi\rangle_2+\cdots. ] This convention is actually especially convenient for LSPT because the (n)-field interaction scales as (g^{,n-2}). The draft currently mixes (\lambda), (g), and even passages where the classical scaling is written using incompatible definitions; those equations must be normalized before they are reused. 

Recommended section-by-section article structure
I recommend a six-section main paper plus technical appendices. The structure below deliberately leaves out most of the draft's broad foundational discussion and the speculative domain-wall material.

Section 1 — Introduction. About 1.5–2 pages. Begin with the quantum kink problem and the practical difficulty caused by the translational zero mode and by comparing fluctuations in vacuum and kink sectors. Introduce LSPT explicitly as the framework developed by Evslin and Guo, not as the authors' invention. Their papers already formulate scalar kink states with a displacement/coherent-state operator, use a single Hamiltonian, avoid a separate collective-coordinate canonical transformation, and perturbatively enforce translation invariance. 

The introduction should then state the paper's specific contribution: a passive operator formulation centered on (\varphi), an explicit separation between the physical field and the kink perturbation field, and a diagrammatic organization of the perturbative bookkeeping if that part survives verification. State that the (\phi^4) kink is used as the concrete test case and that the known one-loop DHN mass is reproduced as a consistency test rather than claimed as a new numerical result. The original one-loop result dates to DHN, and Evslin already gave a manifestly finite operator derivation using the kink operator. 

The introduction should contain a short paragraph called, in substance, “Relation to previous LSPT.” It should say that the displacement operator, normal-mode quantization, and perturbative zero-mode treatment originate in the Guo–Evslin framework; the present work reorganizes them in a passive field-variable language.

Section 2 — Passive kink-field formulation. About 2.5–3 pages. This should be the conceptual heart of the paper.

Start from one Schrödinger-picture Hamiltonian, [ \mathbb H=H[\phi,\pi], \qquad [\phi(x),\pi(y)]=i\delta(x-y), ] with whatever normal-ordering/renormalization convention will actually be used throughout. Introduce [ D_f=\exp!\left[-i\int dx,f(x)\pi(x)\right], ] and then define [ \boxed{\varphi(x)=D_f\phi(x)D_f^\dagger=\phi(x)-f(x)}. ] Immediately establish [ D_f\pi D_f^\dagger=\pi,\qquad [\varphi(x),\pi(y)]=i\delta(x-y). ]

The key explanatory equation should be [ \mathbb H =H[\phi,\pi] =H[\varphi+f,\pi], ] or the corresponding adjoint-transformed form with a completely fixed convention for where (D_f) and (D_f^\dagger) sit. The present draft alternates between “same physical Hamiltonian expressed differently” and a transformed (H'); this notation must be made mathematically consistent before submission. 

A short subsection should compare the passive formulation with [ \phi=f+\eta. ] The claim should not be that the algebraic shift is new. Instead, explain that (\varphi) is defined as an operator by an inner automorphism of an already specified quantum theory, whereas the standard background expansion is often introduced as a classical decomposition before quantization. This is where the paper must demonstrate, rather than merely assert, the conceptual gain.

Conclude with the perturbative hierarchy [ H=Q_0+H_2+gH_3+g^2H_4 ] for (\phi^4), after imposing the classical equation so that (H_1=0).

Section 3 — The (\phi^4) kink and quadratic LSPT. About 3 pages. Fix all conventions here once and for all. A convenient shifted double-well convention consistent with the draft is [ V(\phi)=\frac{g^2}{4}\phi^2 \left(\phi-\frac{\sqrt2,m}{g}\right)^2, ] followed by the classical kink and classical mass. Every factor of (g), (m), and (\sqrt2) must be independently recalculated rather than copied mechanically from the current draft because several draft formulas mix (g) and (\lambda). 

Then give only the spectral information needed later: [ \mathcal O_K=-\partial_x^2+V''(f), \qquad \mathcal O_K g_\alpha=\omega_\alpha^2g_\alpha, ] with the translation mode, shape mode, and continuum. The Pöschl–Teller spectrum is standard and should be presented as input rather than as a new result.

Introduce the normal-mode expansion of (\varphi) and (\pi), separating the zero mode: [ \varphi=\varphi_0g_B+\text{nonzero modes}, \qquad [\varphi_0,\pi_0]=i. ] Only those explicit mode functions actually needed to evaluate the one-loop result should remain in the main text; Fourier transforms and normalization proofs should go to an appendix.

Section 4 — Zero mode, squeezing, and the kink ground state. About 2.5–3 pages. This section should connect directly to Guo–Evslin rather than presenting the zero-mode construction as independent. Their alternative-to-collective-coordinate method was specifically designed to impose translation invariance perturbatively without the full nonlinear collective-coordinate canonical transformation. 

First explain that the zero mode gives a linearized kink-position degree of freedom, [ x_0\simeq \frac{\varphi_0}{\sqrt{Q_0}}, ] but do not overstate this as an exact nonlinear collective coordinate. Then define the translation constraint on physical states. The essential result should be that the quadratic Hamiltonian takes the form [ H_2
Q_1+\frac12\pi_0^2 +\omega_SB_S^\dagger B_S +\int\frac{dk}{2\pi},\omega_kB_k^\dagger B_k, ] up to the paper's chosen ladder-operator normalization.

Next explain the Bogoliubov relation between plane-wave and kink normal-mode operators and identify the leading kink state as displaced and squeezed: [ |K\rangle_{\rm LO}
D_f,\mathcal S,|\Omega\rangle_0. ] A squeezed-coherent description of the leading kink state is already part of the modern LSPT literature, so again this must be cited as inherited structure rather than claimed as novel. Evslin's current pedagogical account describes LSPT soliton states precisely as squeezed coherent states plus perturbative corrections. 

The new angle here is that the roles of (D_f) and (\mathcal S) are explained in the passive (\varphi)-representation: (D_f) changes the one-point background/field coordinate, whereas the Bogoliubov transformation changes the Gaussian fluctuation structure.

Section 5 — One-loop kink mass and diagrammatic organization. About 3–3.5 pages. This section supplies the main nontrivial validation of the formulation.

Derive the one-loop c-number generated when the plane-wave-normal-ordered quadratic Hamiltonian is rewritten in the kink normal-mode basis. The draft currently proposes an explicitly negative integral representation for (Q_1). 
 That formula should only appear in the submitted paper after it has been independently rederived and checked for normalization factors, zero-mode treatment, continuum normalization, and agreement with a standard phase-shift or operator result.

The endpoint must reproduce the established (\phi^4) one-loop mass correction in exactly the same mass/coupling convention used by the paper. DHN established the leading correction historically, while Evslin's later operator derivation reproduces it without the periodic-box matching used in the original treatment. 
 The manuscript should say “we reproduce” or “we recover,” not “we obtain for the first time.”

A short second subsection can introduce the diagrammatic rules, but only to the level actually demonstrated in the paper. For example, identify a normal-mode line, a localized vertex [ V_{k_1\cdots k_n}
\int dx,V^{(n)}(gf), g_{k_1}\cdots g_{k_n}, ] a zero-mode insertion, and—if retained—the local difference between the two normal-ordering prescriptions (I(x)). Then give one or two explicit examples that reproduce algebra already derived in the preceding sections.

Do not claim that diagrams for kink perturbation theory are new: traditional soliton perturbation theory and Evslin's own two-loop work already contain diagrammatic representations. 
 The novelty test for this section should instead be: does the proposed notation encode the passive (\varphi)-formalism or state-recursion rules in a way absent from those papers? If yes, describe that specific feature. If not, call it a “diagrammatic representation” rather than a new method.

Section 6 — Discussion and outlook. About 1–1.5 pages. Summarize only three points: the (\varphi) operator gives an explicit kink-adapted perturbative field within a single quantum theory; the passive formulation reproduces standard LSPT quadratic physics and the known one-loop kink mass; and the resulting organization may provide a useful basis for higher-order calculations.

Future work may then mention higher-order state corrections, a fully developed diagrammatic calculus, scattering, higher-dimensional walls, and renormalized domain-wall tension. The current draft's (3+1)-dimensional logarithmic domain-wall analysis explicitly contains coefficients described as “to be established” or conditional on a complete calculation, so it should not enter the core CPC article. 

The appendices should contain mode normalizations and Fourier transforms, the detailed Bogoliubov algebra, the one-loop integral evaluation, and—only if needed—the translation-generator algebra. These appendices keep the main paper readable without sacrificing reproducibility.

What should be removed from this paper
The cleanest way to make the paper publishable is to cut material that does not contribute directly to the passive-LSPT claim. The first three long conceptual chapters of the current draft—Dyson divergence, Borel–Écalle/resurgence, sheaf exact sequences, superselection sectors, Haag/Groenewold–van Hove arguments, and the categorical “quantization functor” presentation—should not be part of this CPC paper. They are not needed to derive the (\phi^4) kink result, they raise many additional claims requiring specialist justification, and they obscure the relation to the established LSPT literature. 

Likewise, the (3+1)-dimensional domain-wall logarithm should be deferred. The draft itself acknowledges that its proposed logarithmic coefficient is not established by the displayed asymptotics and requires a complete regulated computation. 
 The two-loop (\phi^4) kink claim should also be omitted unless the authors actually perform and independently verify the full calculation. Evslin has already published a two-loop (\phi^4) kink mass calculation, including a quoted numerical contribution, so a new two-loop result would require a careful comparison of schemes and conventions to establish what, if anything, differs. 

The immediate paper therefore needs only one loop as a quantitative benchmark. That is enough if the conceptual/operator reformulation is genuinely clear and the diagrammatic organization is useful.

Indispensable checks before CPC submission
The technical validation programme can be kept small. The following checks are the ones I would regard as mandatory before submission; everything else can be deferred.

Convention audit. Rewrite the entire retained calculation with (\lambda\equiv g^2). Verify the potential, kink profile, meson mass, classical mass (Q_0), orders (H_n\sim g^{n-2}), and dimensions of every vertex. The current draft contains incompatible uses of (g) and (\lambda), so this must precede prose polishing. 

Adjoint-action consistency. Fix one convention for [ \varphi=D_f\phi D_f^\dagger ] and for the transformed Hamiltonian, and check every occurrence of (D_f) versus (D_f^\dagger). Demonstrate the CCR explicitly and state whether the “passive” language refers to transforming operators, coordinates on operator space, or both.

Exact relation to Guo–Evslin. For each central step—displacement operator, one-Hamiltonian formulation, normal-mode expansion, perturbative translation constraint, squeezed kink state—cite the earliest relevant Guo/Evslin paper and say explicitly what is being reused. Their work already contains these ingredients. 

One-loop independent check. Recalculate (Q_1) from the proposed Bogoliubov/normal-ordering formula and verify analytically or numerically that it agrees with the established DHN result in exactly the chosen convention. 

Zero-mode consistency. Verify the normalization (g_B\propto f'), the relation between ((\varphi_0,\pi_0)) and infinitesimal translations, and the translation constraint. The paper should clearly distinguish the linearized zero-mode coordinate from an exact collective coordinate, consistent with the motivation of Guo and Evslin's alternative formalism. 

Diagrammatic novelty test. Compare the final proposed rules line by line against Evslin/Guo's diagrammatic sketches and earlier background-field soliton diagrams. Existing LSPT work already depicts two-loop contributions diagrammatically, while still earlier soliton calculations use background Green-function diagrams. 
 Only a demonstrably different rule set should be labelled new.

Scope and originality statement. The abstract and introduction must say that the work is a reformulation/development of LSPT, not a replacement invented independently. This will make the actual contribution easier, not harder, for referees to identify. CPC requires submissions to contain original work and appropriately cite relevant publications. 

Staged writing and research order
The most efficient order is not Introduction → Conclusion. It should follow the dependencies of the calculation.

First write Section 2, because that forces a precise definition of the proposed contribution: (D_f), (\varphi), its canonical algebra, what “passive” means, and how the same (\mathbb H) is represented in ((\phi,\pi)) and ((\varphi,\pi)). At this stage perform the literature comparison with Guo–Evslin and decide exactly which statements can carry novelty language.

Next write Section 3 and simultaneously perform the full (g^2)-conversion audit. Do not import formulas from the draft until each has been dimensionally and algebraically checked. Fix the potential and kink convention once; all subsequent sections depend on it.

Then write Section 4, checking the mode normalization, Bogoliubov transformation, zero mode, and leading squeezed-coherent kink state. This is where the paper should make its relationship to Guo–Evslin most explicit.

After those sections are stable, write Section 5, first reproducing the known one-loop mass without diagrams. Once that calculation is secure, translate it into the proposed diagrammatic notation. This order prevents the diagrammatics from becoming an independent formal layer whose algebra has never been verified.

Only then write Section 1, because at that point the authors will know what was actually demonstrated and can write an accurate novelty statement. Finish with Section 6, keeping all unverified higher-dimensional and two-loop material under “future work.” Appendices should be assembled last from calculations removed from the main line.

With that structure, the paper does not depend on proving a sweeping claim about quantum solitons. Its defensible thesis becomes much narrower: Guo–Evslin LSPT can be formulated consistently in a passive kink-field representation; the operator (\varphi=D_f\phi D_f^\dagger) makes the distinction between physical field, classical background, and kink perturbation field explicit; the formulation preserves the canonical algebra and standard LSPT zero-mode structure; and, in the (1+1)-dimensional (\phi^4) kink, it reproduces the established one-loop quantum mass while admitting a compact diagrammatic bookkeeping representation. That is a realistic CPC-sized article if the algebraic checks above are completed and the novelty claims remain this precise.