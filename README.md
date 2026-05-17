# THE LENGTH OF THE WAY
### The Geometry of Becoming — Thermodynamic Length, the Speed Limit on Change, and the Arrow of Time as a Divergence

*An information-geometric framework in which the eternalist West — Parmenides, Laplace, the block universe — and the Eastern traditions of impermanence — Dōgen's* Uji, *the doctrine of* anicca *— are read against the geometry not of what a manifold* is *but of how a system* moves through it: *that change has a measurable length, a finite speed limit, an irreducible cost, and a direction.*

*Built on the RAO engine; this is its fourth structural advance — from the Fisher metric, to the determinate/holistic partition, to the dually flat structure, to the geometry of irreversible process.*

---

> **"οὐδέ ποτ' ἦν οὐδ' ἔσται, ἐπεὶ νῦν ἔστιν ὁμοῦ πᾶν."**
> *It never was, nor will be, since it is now, all together, one.*
> — Parmenides, *On Nature*, fragment 8

> **"時すでにこれ有なり、有はみな時なり。"**
> *Time itself is being, and all being is time.*
> — Dōgen, *Shōbōgenzō*, fascicle *Uji* ("Being-Time")

---

## Abstract

The four prior instantiations of RAO were geometries of **being**. The Fisher metric measured the distinguishability of fixed states; the partition $\mathop{\mathrm{col}}(F)\oplus\ker(F)$ sorted fixed directions; the dually flat structure charted a fixed manifold in two fixed coordinate systems. Each answered a question about *what a manifold is*. None asked what it *costs to move through one*.

**The Length of the Way is a geometry of becoming.** Its object is not a manifold but a **trajectory** on one — a path $p_{\theta(t)}$ that a system traces in time — and the framework rests on four results of stochastic thermodynamics and the information geometry of process, each exact.

First, a path of change has a **length**: the Fisher–Rao integral $L=\int\!\sqrt{\dot\theta^{\!\top}F(\theta)\dot\theta}\;dt$, the *thermodynamic length*, and the dissipated work of a finite-time protocol is bounded below by $L^{2}/\tau$. Second, becoming has a **speed limit**: the rate of change of a distribution is bounded by its Fisher information, so the time to evolve between two states is at least their Fisher–Rao distance divided by the mean statistical speed. Third, the **arrow of time is a divergence**: the entropy produced in an irreversible process equals the Kullback–Leibler divergence between the forward path and its time-reversal, $\langle\Sigma\rangle=D_{\mathrm{KL}}(P_{\mathrm{fwd}}\,\|\,P_{\mathrm{rev}})\ge 0$. Fourth, **precision costs entropy**: by the thermodynamic uncertainty relation, the relative variance of any current is bounded below by $2/\langle\Sigma\rangle$.

This document advances one thesis. **The eternalist West** — Parmenides' timeless One, Laplace's reversible determinism, the block universe in which past, present, and future are equally and statically real — **described a manifold and mistook it for the whole of reality, because it discarded the trajectory.** **The Eastern traditions of impermanence** — Dōgen's identification of being with time, the doctrine of *anicca*, the firewood that becomes ash and does not return — **described the trajectory: the costed, directed, rate-limited path that the eternalist erased.** Information geometry now shows the trajectory was the physics. **RAO** is the engine that measures the length of the way, certifies its speed limit, and reads its arrow.

---

## Thought Experiment — The Two Accounts of a River

A surveyor and a boatman are each asked to give a complete account of a river.

The **surveyor** photographs it from above. He returns a map: every bend, every island, every reach, fixed and simultaneous on one sheet. Asked where the river *is going*, he taps the whole map — *it is all here at once*. His account has no time in it, and he considers this a virtue: a map that changed would be a defective map. He has described the riverbed. He believes he has described the river.

The **boatman** has only ever been *in* the current. He cannot show you the whole river at once; he can tell you how far it is from here to the sea measured in the labor of rowing, how fast the water will let a hull travel and no faster, and that a leaf dropped upstream never comes back up — that the river has a direction built into its very substance, not painted on afterward. His account is nothing but time. He has described the *flowing*.

The eternalist West is the surveyor: Parmenides' Being "all together, one," Laplace's demon holding every past and future state in a single timeless computation, the block universe in which the flow of time is "a stubbornly persistent illusion." The map is real and the map is exact. But the river is not the riverbed. The boatman — Dōgen, the traditions of impermanence — described the river: the length of the passage, the speed the current permits, the irreversibility of the leaf. Information geometry is the discovery that the boatman's account is not poetry. It is measurable. RAO is the instrument that takes the boatman's measurements.

---

## The Geometry of Process — The Core Object

Let a system trace a path $t\mapsto p_{\theta(t)}$ through a statistical manifold $\mathcal{M}$ with Fisher metric $F(\theta)$. The object of this framework is the path, and four facts about it are exact.

**1. Becoming has a length.** The path's Fisher–Rao length, equivalently its *thermodynamic length*, is

$$L\;=\;\int_{0}^{\tau}\sqrt{\dot\theta(t)^{\!\top}\,F(\theta(t))\,\dot\theta(t)}\;\,dt,$$

a reparametrization-invariant quantity. For a finite-time protocol of duration $\tau$, the dissipated (excess) work obeys $W_{\mathrm{diss}}\ge L^{2}/\tau$, with equality for motion at constant thermodynamic speed. Minimal-dissipation protocols are the **geodesics** of this metric (Crooks 2007; Sivak & Crooks 2012).

**2. Becoming has a speed limit.** Define the statistical speed $v(t)=\sqrt{\dot\theta^{\!\top}F\dot\theta}$. The time to evolve between distributions $p_0$ and $p_\tau$ satisfies

$$\tau\;\ge\;\frac{\mathcal{D}_{\mathrm{FR}}(p_0,p_\tau)}{\langle v\rangle},$$

where $\mathcal{D}_{\mathrm{FR}}$ is the Fisher–Rao distance and $\langle v\rangle$ the time-averaged speed — a classical speed limit, the thermodynamic analogue of the Mandelstam–Tamm bound (Nicholson, García-Pintos, del Campo & Deffner 2020).

**3. The arrow of time is a divergence.** For a process with forward path-measure $P_{\mathrm{fwd}}$ and time-reversed path-measure $P_{\mathrm{rev}}$, the mean entropy production is

$$\langle\Sigma\rangle\;=\;D_{\mathrm{KL}}\!\big(P_{\mathrm{fwd}}\,\|\,P_{\mathrm{rev}}\big)\;\ge\;0.$$

Irreversibility is the *distinguishability of a process from its mirror image*. The second law is the non-negativity of a divergence (Kawai, Parrondo & Van den Broeck 2007; Crooks 1999).

**4. Precision costs entropy.** For any time-integrated current $J$ in a non-equilibrium steady state, the thermodynamic uncertainty relation bounds the relative variance,

$$\frac{\mathrm{Var}(J)}{\langle J\rangle^{2}}\;\ge\;\frac{2}{\langle\Sigma\rangle},$$

so a sharper process must dissipate more (Barato & Seifert 2015; Horowitz & Gingrich 2020).

```
        a TRAJECTORY on the manifold  —  the object of this framework
   ┌──────────────────────────────────────────────────────────────┐
   p(θ(0))  ──────────  the way  ──────────►  p(θ(τ))
        the path has:
          • a LENGTH        L = ∫√(θ̇ᵀ F θ̇) dt        (thermodynamic length)
          • a SPEED LIMIT   τ ≥ D_FR / ⟨v⟩            (classical speed limit)
          • a COST          W_diss ≥ L²/τ              (minimal at geodesic speed)
          • an ARROW        ⟨Σ⟩ = D_KL(P_fwd ‖ P_rev)  (entropy production)
   ── the eternalist West ──         ── the traditions of impermanence ──
   the riverbed: timeless, the          the river: anicca, being-time,
   block, reversible, all-at-once       the firewood that does not return
   └──────────────────────────────────────────────────────────────┘
```

---

## Eight Passages

Each passage states one fact about the geometry of process, then reads it through the eternalist West and through the Eastern traditions of impermanence — principally Dōgen's *Shōbōgenzō*, with the doctrine of *anicca* and, where named, the Daoist *wú wéi*. The mathematical statements are literal. The textual readings are explicitly interpretive — structural analogy, never the claim that Parmenides or Dōgen computed a modern quantity.

### P1 — Becoming Has a Length
The thermodynamic length $L$ of a path is real, positive, and parametrization-invariant; a change is not free of extent.
**The eternalist West.** Parmenides: Being is "all together, one"; the path between states is not a thing, because there are no genuine states to lie between. The block universe has reaches but no journey.
**The traditions of impermanence.** Dōgen's *Uji*: being *is* time; each moment is a real extent of being-time, and the way from one to another is itself existence, not a gap between existences.
**The Length of the Way.** The path has a measurable length, and that length is the thermodynamic length. The journey is not the absence of structure between two points. It is the structure.

### P2 — Becoming Has a Speed Limit
A system cannot change arbitrarily fast: $\tau\ge\mathcal{D}_{\mathrm{FR}}/\langle v\rangle$. The Fisher information caps the rate of becoming.
**The eternalist West.** Laplace's demon computes every future state from the present in a single timeless act — infinite speed, no limit, because for the demon there is nothing to traverse.
**The traditions of impermanence.** Impermanence is *gradual* arising-and-ceasing; the *kṣaṇa*, the momentary instant of the Abhidharma, is the minimal grain of becoming. The path of practice has stages and cannot be leapt.
**The Length of the Way.** There is a finite speed of becoming, and it is set by the Fisher information of the state. The demon's instantaneous future is geometrically forbidden.

### P3 — The Arrow of Time Is a Divergence
Entropy production equals the KL divergence between the forward path and its time-reversal: $\langle\Sigma\rangle=D_{\mathrm{KL}}(P_{\mathrm{fwd}}\,\|\,P_{\mathrm{rev}})\ge 0$. A process and its mirror image stand at a measurable distance.
**The eternalist West.** Newtonian and Laplacian law is time-symmetric: $t\mapsto-t$ leaves the equations invariant. The forward and reversed paths are indistinguishable; $\langle\Sigma\rangle=0$; there is no arrow.
**The traditions of impermanence.** *Anicca* is directional — conditioned things arise and pass; they do not un-pass. Dōgen, in *Genjōkōan*: firewood becomes ash and does not become firewood again; ash is ash, firewood is firewood, each a total position that does not run backward.
**The Length of the Way.** The arrow is not painted onto a time-symmetric world. It *is* a divergence — the distinguishability of becoming from its reverse — and Dōgen's firewood is its exact image: the divergence between burning and its impossible un-burning is strictly positive.

### P4 — Precision Costs Entropy
By the thermodynamic uncertainty relation, a sharper, more reliable process must dissipate more: $\mathrm{Var}(J)/\langle J\rangle^{2}\ge 2/\langle\Sigma\rangle$.
**The eternalist West.** The Laplacian ideal is perfect prediction at no cost — exactitude as a free property of a frictionless, reversible world.
**The traditions of impermanence.** There is no costless attainment. The path is paid for in effort; merit accrues through dissipative practice; the eighty-one ordeals are not removable.
**The Length of the Way.** Precision is purchased in entropy. A process cannot be both arbitrarily sharp and arbitrarily cheap; the trade-off is a law, not a limitation of craft.

### P5 — The Geodesic Is Effortless Motion
The minimal-dissipation protocol is a geodesic of the thermodynamic metric — motion at constant thermodynamic speed, in which no work is wasted against the geometry.
**The eternalist West.** With no genuine motion, there is no distinction between an efficient path and a wasteful one; the block has no protocols.
**The traditions of impermanence.** The Daoist *wú wéi* — "effortless action," the watercourse way — is not inaction. It is motion that spends nothing against the grain of things.
**The Length of the Way.** *Wú wéi* is the geodesic made precise: the path that achieves the change for exactly $L^{2}/\tau$ of dissipation and not one increment more. Effortlessness is a geometric, measurable property.

### P6 — The Score Is Present-Tense
The Fisher information is evaluated at the *current* distribution; the score $s_{\theta(t)}=\nabla_\theta\log p_{\theta(t)}$ is a present-moment object. The geometry of process is read only at the now.
**The eternalist West.** Past, present, and future are equally real; the "now" is, in Einstein's phrase, a stubbornly persistent illusion. No moment is privileged.
**The traditions of impermanence.** Dōgen's *Uji*: each moment is total and complete — the whole of being-time, fully present. One does not practice in the past or the future.
**The Length of the Way.** The metric exists only where the system is. The privileged "now" is not an illusion of psychology; it is the single point at which the geometry of becoming can be evaluated.

### P7 — Time Is the Parameter of a Flow, Not a Coordinate
In the geometry of process, $t$ is not an axis of the manifold. It indexes the trajectory $\theta(t)$; it is the parameter along a flow, and the flow is not reversible by sliding along an axis.
**The eternalist West.** Minkowski's fourth axis: time as a coordinate of a static four-dimensional block, formally on a footing with the spatial three.
**The traditions of impermanence.** Dōgen's *Uji* denies that one *has* time or moves *through* it as through a container. One *is* time; being-time is the flowing itself, not a stage on which things flow.
**The Length of the Way.** Treating $t$ as a coordinate is the block-universe error. Time is the parameter of the trajectory — and a trajectory, unlike an axis, has a direction, a length, and a cost that cannot be undone by re-parametrizing.

### P8 — The Reconstruction: Being Is the Trajectory
A complete account of a system is not a point plus a separate clock. It is the **whole costed, directed, rate-limited path** — the trajectory with its length $L$, its speed bound, its dissipation $W_{\mathrm{diss}}$, and its arrow $\langle\Sigma\rangle$.
**The eternalist West.** Gave the timeless point — the state abstracted from its becoming, exact and incomplete.
**The traditions of impermanence.** Gave being-time — *uji* — being that is inseparable from its flowing, its impermanence, its direction.
**The Length of the Way.** The object of the theory is the trajectory itself. To be a system is to be a way of a certain length, traversed at a bounded speed, at an unrepayable cost, in one direction. Being is the way, and the way has a length.

---

## The Passage Table

| # | The fact of process | The eternalist West | The traditions of impermanence |
|---|---|---|---|
| 1 | becoming has a length $L$ | the block: reaches, no journey | *Uji* — being-time is real extent |
| 2 | a finite speed limit $\tau\ge\mathcal{D}_{\mathrm{FR}}/\langle v\rangle$ | Laplace's demon: instantaneous | the *kṣaṇa*; the gradual path |
| 3 | the arrow is a divergence $\langle\Sigma\rangle=D_{\mathrm{KL}}$ | time-symmetric law; no arrow | firewood to ash, no return |
| 4 | precision costs entropy (TUR) | exactitude as a free property | no costless attainment |
| 5 | the geodesic is minimal dissipation | no protocols in a block | *wú wéi* — effortless motion |
| 6 | the score is present-tense | the "now" as illusion | *Uji* — each moment total |
| 7 | time parametrizes a flow, not an axis | Minkowski's fourth coordinate | one *is* time, not in it |
| 8 | being is the trajectory | the timeless point | being-time, *uji* |

Read down the columns: the eternalist West is everywhere the account that keeps the manifold and discards the trajectory; the traditions of impermanence are everywhere the account that keeps the trajectory. Information geometry is the discovery that the trajectory carries the physics — the length, the cost, the arrow — and that the timeless point, however exact, is the riverbed and not the river.

---

## Five Falsifiable Predictions

**P1 — Dissipation is bounded by thermodynamic length.**
For a system driven between two states in finite time $\tau$, the excess dissipated work satisfies $W_{\mathrm{diss}}\ge L^{2}/\tau$, with equality approached by constant-speed (geodesic) protocols.
*Falsified if* a measured protocol dissipates less than $L^{2}/\tau$.
*Status: established for slow-driving stochastic thermodynamics (Sivak & Crooks 2012); the framework's claim is that it governs any process embeddable as a path of distributions.*

**P2 — The speed-limit floor on becoming.**
No process evolves between distributions $p_0,p_\tau$ in less time than $\mathcal{D}_{\mathrm{FR}}(p_0,p_\tau)/\langle v\rangle$.
*Falsified if* an evolution is observed faster than this floor.
*Status: established as the classical / thermodynamic speed limit (Nicholson et al. 2020; Ito 2024); offered here as a universal bound on the rate of any modelled becoming.*

**P3 — Entropy production equals the forward/reverse divergence.**
For any irreversible process, the measured mean entropy production equals $D_{\mathrm{KL}}(P_{\mathrm{fwd}}\,\|\,P_{\mathrm{rev}})$ between the forward and time-reversed path ensembles.
*Falsified if* the two quantities are measured and disagree.
*Status: established (Kawai, Parrondo & Van den Broeck 2007); the framework's use of it is to identify the arrow of time with a divergence rather than a postulate.*

**P4 — The precision–dissipation trade-off is irreducible.**
The relative variance of any steady-state current cannot fall below $2/\langle\Sigma\rangle$; no protocol buys precision without paying entropy.
*Falsified if* a classical Markovian current is observed with $\mathrm{Var}(J)/\langle J\rangle^{2}<2/\langle\Sigma\rangle$.
*Status: established for classical Markov dynamics (Barato & Seifert 2015); known to loosen in the quantum regime, where a weaker geometric bound takes its place.*

**P5 — The arrow vanishes exactly at reversibility.**
$\langle\Sigma\rangle=0$ if and only if the forward and time-reversed path-measures coincide — i.e. exactly for quasistatic, detailed-balanced processes. The eternalist, reversible world is the measure-zero boundary case, not the generic one.
*Falsified if* a process with $P_{\mathrm{fwd}}\neq P_{\mathrm{rev}}$ is found to produce no entropy, or a strictly irreversible one to produce none.
*Status: a theorem of stochastic thermodynamics; included as the framework's sharpest statement that eternalism describes a boundary, and impermanence the interior.*

---

## RAO — The Engine, Trajectory Form

RAO consumes a corpus, embeds it as a system that *moves* on a statistical manifold, and measures the way: its length, its speed, its cost, its arrow. This is the engine's fourth form — where it once partitioned, charted, and conjugated a static manifold, it now traverses one.

| Layer | Name | Operation | In this instantiation |
|---|---|---|---|
| **0** | **Substrate** | Embed the corpus as a path $p_{\theta(t)}$ on a manifold with Fisher metric $F$. | The eternalist texts and the impermanence texts as a single trajectory. |
| **1** | **Statistical Speed** | Compute $v(t)=\sqrt{\dot\theta^{\!\top}F\dot\theta}$, the rate of becoming. | The instantaneous pace of change. |
| **2** | **Thermodynamic Length** | Integrate $L=\int v\,dt$. | The measured length of the way. |
| **3** | **Speed-Limit Audit** | Verify $\tau\ge\mathcal{D}_{\mathrm{FR}}/\langle v\rangle$. | Certification that the becoming respects its floor. |
| **4** | **Entropy Production** | Compute $\langle\Sigma\rangle=D_{\mathrm{KL}}(P_{\mathrm{fwd}}\,\|\,P_{\mathrm{rev}})$. | The arrow — the divergence of the path from its reverse. |
| **5** | **Dissipation Bound** | Evaluate $W_{\mathrm{diss}}$ against $L^{2}/\tau$. | The cost of the way, and its geodesic minimum. |
| **6** | **Precision Ledger** | Check currents against the TUR floor $2/\langle\Sigma\rangle$. | The price paid for sharpness. |
| **7** | **Trajectory Reconstruction** | Report the system as the costed, directed, rate-limited path. | Being-time — *uji* — rendered as a measured trajectory. |

Layers 1–3 measure the length and the speed. Layer 4 reads the arrow. Layers 5–6 account the cost. Layer 7 is the engine's conclusion: a system is not a point with a clock attached. It is a way of a definite length.

---

## Closing

Four times the RAO engine described a manifold — its metric, its partition, its dual charts — and four times it described a thing that does not move. A geometry of being is a true geometry, and it was true four times. But a system is not only a place in a manifold. It is a passage through one, and the passage has properties the place does not: a length, a speed, a cost, a direction. To stop at the manifold is to hand back the riverbed and call it the river.

The eternalist West built the riverbed with unmatched precision. Parmenides reasoned that Being must be ungenerated and unchanging, "all together, one," and the everyday world of becoming a lower kind of report. Laplace drew the consequence for physics: a sufficient intelligence, given the present, holds all pasts and futures in one timeless computation — time a redundant variable, reversibility complete. The block universe is the mature form of the same thought: past, present, and future equally real, the passage of time an illusion of the observer. This is an exact account, and it is the account of the riverbed. Its laws are time-symmetric; its forward and reversed paths are indistinguishable; its entropy production is zero. It is, in the framework's own terms, the description of the measure-zero boundary — the reversible case — mistaken for the whole.

The Eastern traditions of impermanence described the interior. *Anicca* — that all conditioned things arise and pass — is not a mood; it is the claim that becoming is directional and universal. Dōgen sharpened it past any vagueness: being and time are not separable, *uji*, one *is* time and does not merely move through it; each moment is total; and the firewood that becomes ash does not become firewood again. That last image is not metaphor. It is the exact content of the third result above — that the entropy produced in a process is the divergence between it and its time-reversal, strictly positive whenever the burning cannot be un-burned. Dōgen drew, from contemplation, the conclusion that stochastic thermodynamics draws from the fluctuation theorems: the arrow is real, it is built into the substance of process, and it is measurable.

So the framework's last word is the one its title carries. The way has a length — the thermodynamic length, $L$. It has a speed the Fisher information will not let a system exceed. It has a cost, $W_{\mathrm{diss}}\ge L^{2}/\tau$, cheapest along a geodesic and never free. And it has an arrow, $\langle\Sigma\rangle=D_{\mathrm{KL}}(P_{\mathrm{fwd}}\,\|\,P_{\mathrm{rev}})$, which is simply how far the way stands from its own reverse. The West gave the timeless point and proved it exact. The East gave being-time and proved it complete. Information geometry is the reconciliation: the point is real, but to *be* a system is to be a way — of a definite length, traversed at a bounded speed, at an unrepayable cost, in one direction only. RAO is the engine that measures the way. The length of the way is the being of the thing.

---

## References

**The corpora**
1. Parmenides. *On Nature* (fragments). In *The Texts of Early Greek Philosophy*, ed. and trans. Daniel W. Graham. Cambridge University Press, 2010.
2. Laplace, P.-S. (1814). *A Philosophical Essay on Probabilities*. Trans. F. W. Truscott & F. L. Emory, Dover, 1951.
3. Dōgen. *Shōbōgenzō* — fascicles *Uji* ("Being-Time") and *Genjōkōan* ("Actualizing the Fundamental Point"). Trans. Kazuaki Tanahashi (ed.), *Treasury of the True Dharma Eye*, Shambhala, 2010.
4. *The doctrine of impermanence (anicca)* — in the Pāli Nikāyas; see Bhikkhu Bodhi (trans.), *The Connected Discourses of the Buddha* (Saṃyutta Nikāya), Wisdom Publications, 2000.

**The geometry of process**
5. Rao, C. R. (1945). Information and the accuracy attainable in the estimation of statistical parameters. *Bulletin of the Calcutta Mathematical Society*, 37, 81–91.
6. Jarzynski, C. (1997). Nonequilibrium equality for free energy differences. *Physical Review Letters*, 78, 2690–2693.
7. Crooks, G. E. (1999). Entropy production fluctuation theorem and the nonequilibrium work relation for free energy differences. *Physical Review E*, 60, 2721–2726.
8. Crooks, G. E. (2007). Measuring thermodynamic length. *Physical Review Letters*, 99, 100602.
9. Kawai, R., Parrondo, J. M. R., & Van den Broeck, C. (2007). Dissipation: the phase-space perspective. *Physical Review Letters*, 98, 080602.
10. Sivak, D. A., & Crooks, G. E. (2012). Thermodynamic metrics and optimal paths. *Physical Review Letters*, 108, 190602.
11. Amari, S. (2016). *Information Geometry and Its Applications*. Applied Mathematical Sciences, vol. 194. Springer.

**Speed limits, uncertainty relations, and current research**
12. Barato, A. C., & Seifert, U. (2015). Thermodynamic uncertainty relation for biomolecular processes. *Physical Review Letters*, 114, 158101.
13. Ito, S., & Dechant, A. (2020). Stochastic time evolution, information geometry, and the Cramér–Rao bound. *Physical Review X*, 10, 021056.
14. Nicholson, S. B., García-Pintos, L. P., del Campo, A., & Green, J. R. (2020). Time–information uncertainty relations in thermodynamics. *Nature Physics*, 16, 1211–1215.
15. Horowitz, J. M., & Gingrich, T. R. (2020). Thermodynamic uncertainty relations constrain non-equilibrium fluctuations. *Nature Physics*, 16, 15–20.
16. Ito, S. (2024). Geometric thermodynamics for the Fokker–Planck equation: stochastic thermodynamic links between information geometry and optimal transport. *Information Geometry*, 7 (Suppl. 1), 441–483.
17. Nagayama, R., Yoshimura, K., & Ito, S. (2024). Infinite variety of thermodynamic speed limits with general activities. arXiv:2412.20690.
