---
title: "JAM: Join-Accumulate Machine"
subtitle: "A Mostly-Coherent Trustless Supercomputer"
author: "Dr. Gavin Wood"
version: "0.8.0"
date: "unknown"
hash: "dcdc1f2af617373f89882e7f635dd2bfc671779e"
---

We present a comprehensive and formal definition of JAM, a protocol combining elements of both *Polkadot* and *Ethereum*. In a single coherent model, JAM provides a global singleton permissionless object environment---much like the smart-contract environment pioneered by Ethereum---paired with secure sideband computation parallelized over a scalable node network, a proposition pioneered by Polkadot.

JAM introduces a decentralized hybrid system offering smart-contract functionality structured around a secure and scalable in-core/on-chain dualism. While the smart-contract functionality implies some similarities with Ethereum's paradigm, the overall model of the service offered is driven largely by underlying architecture of Polkadot.

JAM is permissionless in nature, allowing anyone to deploy code as a service on it for a fee commensurate with the resources this code utilizes and to induce execution of this code through the procurement and allocation of *core-time*, a metric of resilient and ubiquitous computation, somewhat similar to the purchasing of gas in Ethereum. We already envision a Polkadot-compatible *CoreChains* service.

::: center
![image](assets/jam-pen-back.png){width="10cm"}
:::

::: multicols
2

# 1 Introduction

## 1.1 Nomenclature

In this paper, we introduce a decentralized, crypto-economic protocol to which the Polkadot Network will transition itself in a major revision on the basis of approval by its governance apparatus.

An early, unrefined, version of this protocol was first proposed in Polkadot Fellowship [rfc]{.smallcaps}, known as *CoreJam*. CoreJam takes its name after the collect/refine/join/accumulate model of computation at the heart of its service proposition. While the CoreJam [rfc]{.smallcaps} suggested an incomplete, scope-limited alteration to the Polkadot protocol, JAM refers to a complete and coherent overall blockchain protocol.

## 1.2 Driving Factors

Within the realm of blockchain and the wider Web3, we are driven by the need first and foremost to deliver resilience. A proper Web3 digital system should honor a declared service profile---and ideally meet even perceived expectations---regardless of the desires, wealth or power of any economic actors including individuals, organizations and, indeed, other Web3 systems. Inevitably this is aspirational, and we must be pragmatic over how perfectly this may really be delivered. Nonetheless, a Web3 system should aim to provide such radically strong guarantees that, for practical purposes, the system may be described as *unstoppable*.

While Bitcoin is, perhaps, the first example of such a system within the economic domain, it was not general purpose in terms of the nature of the service it offered. A rules-based service is only as useful as the generality of the rules which may be conceived and placed within it. Bitcoin's rules allowed for an initial use-case, namely a fixed-issuance token, ownership of which is well-approximated and autonomously enforced through knowledge of a secret, as well as some further elaborations on this theme.

Later, Ethereum would provide a categorically more general-purpose rule set, one which was practically Turing complete.[^1] In the context of Web3 where we are aiming to deliver a massively multiuser application platform, generality is crucial, and thus we take this as a given.

Beyond resilience and generality, things get more interesting, and we must look a little deeper to understand what our driving factors are. For the present purposes, we identify three additional goals:

1.  []{#enum:resilience label="enum:resilience"} Resilience: highly resistant from being stopped, corrupted and censored.

2.  []{#enum:generality label="enum:generality"} Generality: able to perform Turing-complete computation.

3.  []{#enum:performance label="enum:performance"} Performance: able to perform computation quickly and at low cost.

4.  []{#enum:coherency label="enum:coherency"} Coherency: the causal relationship possible between different elements of state and thus how well individual applications may be composed.

5.  []{#enum:accessibility label="enum:accessibility"} Accessibility: negligible barriers to innovation; easy, fast, cheap and permissionless.

As a declared Web3 technology, we make an implicit assumption of the first two items. Interestingly, items [\[enum:performance\]](#enum:performance){reference-type="ref" reference="enum:performance"} and [\[enum:coherency\]](#enum:coherency){reference-type="ref" reference="enum:coherency"} are antagonistic according to an information theoretic principle which we are sure must already exist in some form but are nonetheless unaware of a name for it. For argument's sake we shall name it *size-coherency antagonism*.

## 1.3 Scaling under Size-Coherency Antagonism

Size-coherency antagonism is a simple principle implying that as the state-space of information systems grow, then the system necessarily becomes less coherent. It is a direct implication of principle that causality is limited by speed. The maximum speed allowed by physics is $C$ the speed of light in a vacuum, however other information systems may have lower bounds: In biological system this is largely determined by various chemical processes whereas in electronic systems is it determined by the speed of electrons in various substances. Distributed software systems will tend to have much lower bounds still, being dependent on a substrate of software, hardware and packet-switched networks of varying reliability.

The argument goes:

1.  The more state a system utilizes for its data-processing, the greater the amount of space this state must occupy.

2.  The more space used, then the greater the mean and variance of distances between state-components.

3.  As the mean and variance increase, then time for causal resolution (i.e. all correct implications of an event to be felt) becomes divergent across the system, causing incoherence.

Setting the question of overall security aside for a moment, we can manage incoherence by fragmenting the system into causally-independent subsystems, each of which is small enough to be coherent. In a resource-rich environment, a bacterium may split into two rather than growing to double its size. This pattern is rather a crude means of dealing with incoherency under growth: intra-system processing has low size and total coherence, inter-system processing supports higher overall sizes but without coherence. It is the principle behind meta-networks such as Polkadot, Cosmos and the predominant vision of a scaled Ethereum (all to be discussed in depth shortly). Such systems typically rely on asynchronous and simplistic communication with "settlement areas" which provide a small-scoped coherent state-space to manage specific interactions such as a token transfer.

The present work explores a middle-ground in the antagonism, avoiding the persistent fragmentation of state-space of the system as with existing approaches. We do this by introducing a new model of computation which pipelines a highly scalable, *mostly coherent* element to a synchronous, fully coherent element. Asynchrony is not avoided, but we bound it to the length of the pipeline and substitute the crude partitioning we see in scalable systems so far with a form of "cache affinity" as it typically seen in multi-[cpu]{.smallcaps} systems with a shared [ram]{.smallcaps}.

Unlike with [snark]{.smallcaps}-based L2-blockchain techniques for scaling, this model draws upon crypto-economic mechanisms and inherits their low-cost and high-performance profiles and averts a bias toward centralization.

## 1.4 Document Structure

We begin with a brief overview of present scaling approaches in blockchain technology in section [2](#sec:previouswork){reference-type="ref" reference="sec:previouswork"}. In section [3](#sec:notation){reference-type="ref" reference="sec:notation"} we define and clarify the notation from which we will draw for our formalisms.

We follow with a broad overview of the protocol in section [4](#sec:overview){reference-type="ref" reference="sec:overview"} outlining the major areas including the Polkadot Virtual Machine ([pvm]{.smallcaps}), the consensus protocols Safrole and [Grandpa]{.smallcaps}, the common clock and build the foundations of the formalism.

We then continue with the full protocol definition split into two parts: firstly the correct on-chain state-transition formula helpful for all nodes wishing to validate the chain state, and secondly, in sections [14](#sec:workpackagesandworkreports){reference-type="ref" reference="sec:workpackagesandworkreports"} and [19](#sec:bestchain){reference-type="ref" reference="sec:bestchain"} the honest strategy for the off-chain actions of any actors who wield a validator key.

The main body ends with a discussion over the performance characteristics of the protocol in section [20](#sec:discussion){reference-type="ref" reference="sec:discussion"} and finally conclude in section [21](#sec:conclusion){reference-type="ref" reference="sec:conclusion"}.

The appendix contains various additional material important for the protocol definition including the [pvm]{.smallcaps} in appendices [24](#sec:virtualmachine){reference-type="ref" reference="sec:virtualmachine"} & [25](#sec:virtualmachineinvocations){reference-type="ref" reference="sec:virtualmachineinvocations"}, serialization and Merklization in appendices [26](#sec:serialization){reference-type="ref" reference="sec:serialization"} & [27](#sec:statemerklization){reference-type="ref" reference="sec:statemerklization"} and cryptography in appendices [28](#sec:merklization){reference-type="ref" reference="sec:merklization"}, [30](#sec:bandersnatch){reference-type="ref" reference="sec:bandersnatch"} & [31](#sec:erasurecoding){reference-type="ref" reference="sec:erasurecoding"}. We finish with an index of terms which includes the values of all simple constant terms used in the work in appendix [32](#sec:definitions){reference-type="ref" reference="sec:definitions"}, and close with the bibliography.

# 2 Previous Work and Present Trends {#sec:previouswork}

In the years since the initial publication of the Ethereum *YP*, the field of blockchain development has grown immensely. Other than scalability, development has been done around underlying consensus algorithms, smart-contract languages and machines and overall state environments. While interesting, these latter subjects are mostly out scope of the present work since they generally do not impact underlying scalability.

## 2.1 Polkadot

In order to deliver its service, JAM co-opts much of the same game-theoretic and cryptographic machinery as Polkadot known as [Elves]{.smallcaps} and described by [@cryptoeprint:2024/961]. However, major differences exist in the actual service offered with JAM, providing an abstraction much closer to the actual computation model generated by the validator nodes its economy incentivizes.

It was a major point of the original Polkadot proposal, a scalable heterogeneous multichain, to deliver high-performance through partition and distribution of the workload over multiple host machines. In doing so it took an explicit position that composability would be lowered. Polkadot's constituent components, parachains are, practically speaking, highly isolated in their nature. Though a message passing system ([xcmp]{.smallcaps}) exists it is asynchronous, coarse-grained and practically limited by its reliance on a high-level slowly evolving interaction language [xcm]{.smallcaps}.

As such, the composability offered by Polkadot between its constituent chains is lower than that of Ethereum-like smart-contract systems offering a single and universal object environment and allowing for the kind of agile and innovative integration which underpins their success. Polkadot, as it stands, is a collection of independent ecosystems with only limited opportunity for collaboration, very similar in ergonomics to bridged blockchains though with a categorically different security profile. A technical proposal known as [spree]{.smallcaps} would utilize Polkadot's unique shared-security and improve composability, though blockchains would still remain isolated.

Implementing and launching a blockchain is hard, time-consuming and costly. By its original design, Polkadot limits the clients able to utilize its service to those who are both able to do this and raise a sufficient deposit to win an auction for a long-term slot, one of around 50 at the present time. While not permissioned per se, accessibility is categorically and substantially lower than for smart-contract systems similar to Ethereum.

Enabling as many innovators to participate and interact, both with each other and each other's user-base, appears to be an important component of success for a Web3 application platform. Accessibility is therefore crucial.

## 2.2 Ethereum

The Ethereum protocol was formally defined in this paper's spiritual predecessor, the *Yellow Paper*, by [@wood2014ethereum]. This was derived in large part from the initial concept paper by [@buterin2013ethereum]. In the decade since the *YP* was published, the *de facto* Ethereum protocol and public network instance have gone through a number of evolutions, primarily structured around introducing flexibility via the transaction format and the instruction set and "precompiles" (niche, sophisticated bonus instructions) of its scripting core, the Ethereum virtual machine ([evm]{.smallcaps}).

Almost one million crypto-economic actors take part in the validation for Ethereum.[^2] Block extension is done through a randomized leader-rotation method where the physical address of the leader is public in advance of their block production.[^3] Ethereum uses Casper-[ffg]{.smallcaps} introduced by [@buterin2019casper] to determine finality, which with the large validator base finalizes the chain extension around every 13 minutes.

Ethereum's direct computational performance remains broadly similar to that with which it launched in 2015, with a notable exception that an additional service now allows 1[mb]{.smallcaps} of *commitment data* to be hosted per block (all nodes to store it for a limited period). The data cannot be directly utilized by the main state-transition function, but special functions provide proof that the data (or some subsection thereof) is available. According to [@ethereum2024danksharding], the present design direction is to improve on this over the coming years by splitting responsibility for its storage amongst the validator base in a protocol known as *Dank-sharding*.

According to [@ethereum2024sigital], the scaling strategy of Ethereum would be to couple this data availability with a private market of *roll-ups*, sideband computation facilities of various design, with [zk-snark]{.smallcaps}-based roll-ups being a stated preference. Each vendor's roll-up design, execution and operation comes with its own implications.

One might reasonably assume that a diversified market-based approach for scaling via multivendor roll-ups will allow well-designed solutions to thrive. However, there are potential issues facing the strategy. A research report by [@sharma2024ethereums] on the level of decentralization in the various roll-ups found a broad pattern of centralization, but notes that work is underway to attempt to mitigate this. It remains to be seen how decentralized they can yet be made.

Heterogeneous communication properties (such as datagram latency and semantic range), security properties (such as the costs for reversion, corruption, stalling and censorship) and economic properties (the cost of accepting and processing some incoming message or transaction) may differ, potentially quite dramatically, between major areas of some grand patchwork of roll-ups by various competing vendors. While the overall Ethereum network may eventually provide some or even most of the underlying machinery needed to do the sideband computation it is far from clear that there would be a "grand consolidation" of the various properties should such a thing happen. We have not found any good discussion of the negative ramifications of such a fragmented approach.[^4]

### 2.2.1 [Snark]{.smallcaps} Roll-ups

While the protocol's foundation makes no great presuppositions on the nature of roll-ups, Ethereum's strategy for sideband computation does centre around [snark]{.smallcaps}-based rollups and as such the protocol is being evolved into a design that makes sense for this. [Snark]{.smallcaps}s are the product of an area of exotic cryptography which allow proofs to be constructed to demonstrate to a neutral observer that the purported result of performing some predefined computation is correct. The complexity of the verification of these proofs tends to be sub-linear in their size of computation to be proven and will not give away any of the internals of said computation, nor any dependent witness data on which it may rely.

[Zk-snark]{.smallcaps}s come with constraints. There is a trade-off between the proof's size, verification complexity and the computational complexity of generating it. Non-trivial computation, and especially the sort of general-purpose computation laden with binary manipulation which makes smart-contracts so appealing, is hard to fit into the model of [snark]{.smallcaps}s.

To give a practical example, [risc]{.smallcaps}-zero (as assessed by [@bogli2024assessing]) is a leading project and provides a platform for producing [snark]{.smallcaps}s of computation done by a [risc-v]{.smallcaps} virtual machine, an open-source and succinct [risc]{.smallcaps} machine architecture well-supported by tooling. A recent benchmarking report by [@koute2024risc0] showed that compared to [risc]{.smallcaps}-zero's own benchmark, proof generation alone takes over 61,000 times as long as simply recompiling and executing even when executing on 32 times as many cores, using 20,000 times as much [ram]{.smallcaps} and an additional state-of-the-art [gpu]{.smallcaps}. According to hardware rental agents <https://cloud-gpus.com/>, the cost multiplier of proving using [risc]{.smallcaps}-zero is 66,000,000x of the cost[^5] to execute using the Polka[vm]{.smallcaps} recompiler.

Many cryptographic primitives become too expensive to be practical to use and specialized algorithms and structures must be substituted. Often times they are otherwise suboptimal. In expectation of the use of [snark]{.smallcaps}s (such as [plonk]{.smallcaps} as proposed by [@cryptoeprint:2019/953]), the prevailing design of the Ethereum project's Dank-sharding availability system uses a form of erasure coding centered around polynomial commitments over a large prime field in order to allow [snark]{.smallcaps}s to get acceptably performant access to subsections of data. Compared to alternatives, such as a binary field and Merklization in the present work, it leads to a load on the validator nodes orders of magnitude higher in terms of [cpu]{.smallcaps} usage.

In addition to their basic cost, [snark]{.smallcaps}s present no great escape from decentralization and the need for redundancy, leading to further cost multiples. While the need for some benefits of staked decentralization is averted through their verifiable nature, the need to incentivize multiple parties to do much the same work is a requirement to ensure that a single party not form a monopoly (or several not form a cartel). Proving an incorrect state-transition should be impossible, however service integrity may be compromised in other ways; a temporary suspension of proof-generation, even if only for minutes, could amount to major economic ramifications for real-time financial applications.

Real-world examples exist of the pit of centralization giving rise to monopolies. One would be the aforementioned [snark]{.smallcaps}-based exchange framework; while notionally serving decentralized exchanges, it is in fact centralized with Starkware itself wielding a monopoly over enacting trades through the generation and submission of proofs, leading to a single point of failure---should Starkware's service become compromised, then the liveness of the system would suffer.

It has yet to be demonstrated that [snark]{.smallcaps}-based strategies for eliminating the trust from computation will ever be able to compete on a cost-basis with a multi-party crypto-economic platform. All as-yet proposed [snark]{.smallcaps}-based solutions are heavily reliant on crypto-economic systems to frame them and work around their issues. Data availability and sequencing are two areas well understood as requiring a crypto-economic solution.

We would note that [snark]{.smallcaps} technology is improving and the cryptographers and engineers behind them do expect improvements in the coming years. In a recent article by [@thaler2023technical] we see some credible speculation that with some recent advancements in cryptographic techniques, slowdowns for proof generation could be as little as 50,000x from regular native execution and much of this could be parallelized. This is substantially better than the present situation, but still several orders of magnitude greater than would be required to compete on a cost-basis with established crypto-economic techniques such as [Elves]{.smallcaps}.

## 2.3 Fragmented Meta-Networks

Directions for general-purpose computation scalability taken by other projects broadly centre around one of two approaches; either what might be termed a *fragmentation* approach or alternatively a *centralization* approach. We argue that neither approach offers a compelling solution.

The fragmentation approach is heralded by projects such as Cosmos (proposed by [@kwon2019cosmos]) and Avalanche (by [@tanana2019avalanche]). It involves a system fragmented by networks of a homogenous consensus mechanic, yet staffed by separately motivated sets of validators. This is in contrast to Polkadot's single validator set and Ethereum's declared strategy of heterogeneous roll-ups secured partially by the same validator set operating under a coherent incentive framework. The homogeneity of said fragmentation approach allows for reasonably consistent messaging mechanics, helping to present a fairly unified interface to the multitude of connected networks.

However, the apparent consistency is superficial. The networks are trustless only by assuming correct operation of their validators, who operate under a crypto-economic security framework ultimately conjured and enforced by economic incentives and punishments. To do twice as much work with the same levels of security and no special coordination between validator sets, then such systems essentially prescribe forming a new network with the same overall levels of incentivization.

Several problems arise. Firstly, there is a similar downside as with Polkadot's isolated parachains and Ethereum's isolated roll-up chains: a lack of coherency due to a persistently sharded state preventing synchronous composability.

More problematically, the scaling-by-fragmentation approach, proposed specifically by Cosmos, provides no homogenous security---and therefore trustlessness---guarantees. Validator sets between networks must be assumed to be independently selected and incentivized with no relationship, causal or probabilistic, between the Byzantine actions of a party on one network and potential for appropriate repercussions on another. Essentially, this means that should validators conspire to corrupt or revert the state of one network, the effects may be felt across other networks of the ecosystem.

That this is an issue is broadly accepted, and projects propose for it to be addressed in one of two ways. Firstly, to fix the expected cost-of-attack (and thus level of security) across networks by drawing from the same validator set. The massively redundant way of doing this, as proposed by [@cosmos2024interchain] under the name *replicated security*, would be to require each validator to validate on all networks and for the same incentives and punishments. This is economically inefficient in the cost of security provision as each network would need to independently provide the same level of incentives and punishment-requirements as the most secure with which it wanted to interoperate. This is to ensure the economic proposition remain unchanged for validators and the security proposition remained equivalent for all networks. At the present time, replicated security is not a readily available permissionless service. We might speculate that these punishing economics have something to do with it.

The more efficient approach, proposed by the OmniLedger team, [@cryptoeprint:2017/406], would be to make the validators non-redundant, partitioning them between different networks and periodically, securely and randomly repartitioning them. A reduction in the cost to attack over having them all validate on a single network is implied since there is a chance of having a single network accidentally have a compromising number of malicious validators even with less than this proportion overall. This aside it presents an effective means of scaling under a basis of weak-coherency.

Alternatively, as in [Elves]{.smallcaps} by [@cryptoeprint:2024/961], we may utilize non-redundant partitioning, combine this with a proposal-and-auditing game which validators play to weed out and punish invalid computations, and then require that the finality of one network be contingent on all causally-entangled networks. This is the most secure and economically efficient solution of the three, since there is a mechanism for being highly confident that invalid transitions will be recognized and corrected before their effect is finalized across the ecosystem of networks. However, it requires substantially more sophisticated logic and their causal-entanglement implies some upper limit on the number of networks which may be added.

## 2.4 High-Performance Fully Synchronous Networks

Another trend in the recent years of blockchain development has been to make "tactical" optimizations over data throughput by limiting the validator set size or diversity, focusing on software optimizations, requiring a higher degree of coherency between validators, onerous requirements on the hardware which validators must have, or limiting data availability.

The Solana blockchain is underpinned by technology introduced by [@yakovenko2018solana] and boasts theoretical figures of over 700,000 transactions per second, though according to [@ng2024is] the network is only seen processing a small fraction of this. The underlying throughput is still substantially more than most blockchain networks and is owed to various engineering optimizations in favor of maximizing synchronous performance. The result is a highly-coherent smart-contract environment with an [api]{.smallcaps} not unlike that of *YP* Ethereum (albeit using a different underlying [vm]{.smallcaps}), but with a near-instant time to inclusion and finality which is taken to be immediate upon inclusion.

Two issues arise with such an approach: firstly, defining the protocol as the outcome of a heavily optimized codebase creates structural centralization and can undermine resilience. [@jha2024solana] writes "since January 2022, 11 significant outages gave rise to 15 days in which major or partial outages were experienced". This is an outlier within the major blockchains as the vast majority of major chains have no downtime. There are various causes to this downtime, but they are generally due to bugs found in various subsystems.

Ethereum, at least until recently, provided the most contrasting alternative with its well-reviewed specification, clear research over its crypto-economic foundations and multiple clean-room implementations. It is perhaps no surprise that the network very notably continued largely unabated when a flaw in its most deployed implementation was found and maliciously exploited, as described by [@hertig2016so].

The second issue is concerning ultimate scalability of the protocol when it provides no means of distributing workload beyond the hardware of a single machine.

In major usage, both historical transaction data and state would grow impractically. Solana illustrates how much of a problem this can be. Unlike classical blockchains, the Solana protocol offers no solution for the archival and subsequent review of historical data, crucial if the present state is to be proven correct from first principle by a third party. There is little information on how Solana manages this in the literature, but according to [@solana2023solana], nodes simply place the data onto a centralized database hosted by Google.[^6]

Solana validators are encouraged to install large amounts of [ram]{.smallcaps} to help hold its large state in memory (512 [gb]{.smallcaps} is the current recommendation according to [@solana2024solana]). Without a divide-and-conquer approach, Solana shows that the level of hardware which validators can reasonably be expected to provide dictates the upper limit on the performance of a totally synchronous, coherent execution model. Hardware requirements represent barriers to entry for the validator set and cannot grow without sacrificing decentralization and, ultimately, transparency.

# 3 Notational Conventions {#sec:notation}

Much as in the Ethereum Yellow Paper, a number of notational conventions are used throughout the present work. We define them here for clarity. The Ethereum Yellow Paper itself may be referred to henceforth as the *YP*.

## 3.1 Typography {#sec:typography}

We use a number of different typefaces to denote different kinds of terms. Where a term is used to refer to a value only relevant within some localized section of the document, we use a lower-case roman letter e.g. $x$, $y$ (typically used for an item of a set or sequence) or e.g. $i$, $j$ (typically used for numerical indices). Where we refer to a Boolean term or a function in a local context, we tend to use a capitalized roman alphabet letter such as $A$, $F$. If particular emphasis is needed on the fact a term is sophisticated or multidimensional, then we may use a bold typeface, especially in the case of sequences and sets.

For items which retain their definition throughout the present work, we use other typographic conventions. Sets are usually referred to with a blackboard typeface, e.g. $\N$ refers to all natural numbers including zero. Sets which may be parameterized may be subscripted or be followed by parenthesized arguments. Imported functions, used by the present work but not specifically introduced by it, are written in calligraphic typeface, e.g. $\fnblake$ the Blake2 cryptographic hashing function. For other non-context dependent functions introduced in the present work, we use upper case Greek letters, e.g. $\transitionstate$ denotes the state transition function.

Values which are not fixed but nonetheless hold some consistent meaning throughout the present work are denoted with lower case Greek letters such as $\thestate$, the state identifier. These may be placed in bold typeface to denote that they refer to an abnormally complex value.

## 3.2 Functions and Operators {#sec:functions}

We define the precedes relation to indicate that one term is defined in terms of another. E.g. $y \prec x$ indicates that $y$ may be defined purely in terms of $x$: $$\begin{aligned}
\label{eq:precedes}
  y \prec x \Longleftrightarrow \exists f: y = f(x)\end{aligned}$$

The substitute-if-nothing function $\fnsubifnone$ is equivalent to the first argument which is not $\none$, or $\none$ if no such argument exists: $$\begin{aligned}
\label{eq:substituteifnothing}
  \subifnone{a_0, \dots a\sub{n}} \equiv a\sub{x} : (a\sub{x} \ne \none \vee x = n), \bigwedge_{i=0}^{x-1} a\sub{i} = \none\end{aligned}$$ Thus, e.g. $\subifnone{\none, 1, \none, 2} = 1$ and $\subifnone{\none, \none} = \none$.

## 3.3 Sets {#sec:sets}

Given some set $\mathbf{s}$, its power set and cardinality are denoted as $\protoset{s}$ and $\len{\mathbf{s}}$. When forming a power set, we may use a numeric subscript in order to restrict the resultant expansion to a particular cardinality. E.g. $\protoset{\set{1, 2, 3}}_2 = \set{ \set{1, 2}, \set{1, 3}, \set{2, 3} }$.

Sets may be operated on with scalars, in which case the result is a set with the operation applied to each element, e.g. $\set{1, 2, 3} + 3 = \set{4, 5, 6}$. Functions may also be applied to all members of a set to yield a new set, but for clarity we denote this with a $\#$ superscript, e.g. $f^{\#}(\set{1, 2}) \equiv \set{f(1), f(2)}$.

We denote set-disjointness with the relation $\disjoint$. Formally: $$A \cap B = \none \Longleftrightarrow A \disjoint B$$

We commonly use $\none$ to indicate that some term is validly left without a specific value. Its cardinality is defined as zero. We define the operation $\optional{}$ such that $\optional{A} \equiv A \cup \set{\none}$ indicating the same set but with the addition of the $\none$ element.

The term $\error$ is utilized to indicate the unexpected failure of an operation or that a value is invalid or unexpected. (We try to avoid the use of the more conventional $\bot$ here to avoid confusion with Boolean false, which may be interpreted as some successful result in some contexts.)

## 3.4 Numbers {#sec:numbers}

$\N$ denotes the set of naturals including zero whereas $\Nmax{n}$ implies a restriction on that set to values less than $n$. Formally, $\N = \set{0, 1, \dots}$ and $\Nmax{n} = \set{\build{x}{x \in \N, x < n}}$.

$\Z$ denotes the set of integers. We denote $\Z\interval{a}{b}$ to be the set of integers within the interval $[a, b)$. Formally, $\Z\interval{a}{b} = \set{\build{x}{x \in \Z, a \le x < b}}$. E.g. $\Z\interval{2}{5} = \set{2, 3, 4}$. We denote the offset/length form of this set as $\Z\subrange{a}{b}$, a short form of $\Z\interval{a}{a+b}$.

It can sometimes be useful to represent lengths of sequences and yet limit their size, especially when dealing with sequences of octets which must be stored practically. Typically, these lengths can be defined as the set $\Nbits{32}$. To improve clarity, we denote $\bloblength$ as the set of lengths of octet sequences and is equivalent to $\Nbits{32}$.

We denote the $\rem$ operator as the modulo operator, e.g. $5 \rem 3 = 2$. Furthermore, we may occasionally express a division result as a quotient and remainder with the separator $\remainder$, e.g. $5 \div 3 = 1 \remainder 2$.

## 3.5 Dictionaries {#sec:dictionaries}

A *dictionary* is a possibly partial mapping from some domain into some co-domain in much the same manner as a regular function. Unlike functions however, with dictionaries the total set of pairings are necessarily enumerable, and we represent them in some data structure as the set of all $\kv{key}{value}$ pairs. (In such data-defined mappings, it is common to name the values within the domain a *key* and the values within the co-domain a *value*, hence the naming.)

Thus, we define the formalism $\dictionary{\mathrm{K}}{\mathrm{V}}$ to denote a dictionary which maps from the domain $\mathrm{K}$ to the range $\mathrm{V}$. It is a subset of the power set of pairs $\tuple{K, V}$: $$\dictionary{\mathrm{K}}{\mathrm{V}} \subset \protoset{\tuple{\mathrm{K}, \mathrm{V}}}$$

The subset is caused by a constraint that a dictionary's members must associate at most one unique value for any given key $k$: $$\forall \mathrm{K}, \mathrm{V}, \mathbf{d} \in \dictionary{\mathrm{K}}{\mathrm{V}} : \forall \tup{k, v} \in \mathbf{d} : \exists! v' : \tup{k, v'} \in \mathbf{d}$$

In the context of a dictionary we denote the pairs with a mapping notation: $$\begin{aligned}
  &\dictionary{\mathrm{K}}{\mathrm{V}} \equiv \protoset{\keyvalue{\mathrm{K}}{\mathrm{V}}}\\
  &\mathbf{p} \in \keyvalue{\mathrm{K}}{\mathrm{V}} \Leftrightarrow \exists k \in \mathrm{K}, v \in \mathrm{V}, \mathbf{p} \equiv \kv{k}{v}\end{aligned}$$

This assertion allows us to unambiguously define the subscript and subtraction operator for a dictionary $d$: $$\begin{aligned}
  &\forall \mathrm{K}, \mathrm{V}, \mathbf{d} \in \dictionary{\mathrm{K}}{\mathrm{V}}: \mathbf{d}\subb{k} \equiv \begin{cases}
    v & \text{if}\ \exists k : \kv{k}{v} \in \mathbf{d} \\
    \none & \otherwise
  \end{cases}\\
  &\begin{aligned}
    &\forall \mathrm{K}, \mathrm{V}, \mathbf{d} \in \dictionary{\mathrm{K}}{\mathrm{V}}, \mathbf{s} \subseteq K:\\
    &\quad \mathbf{d} \setminus \mathbf{s} \equiv \set{ \kv{k}{v}: \kv{k}{v} \in \mathbf{d}, k \not\in \mathbf{s} }
  \end{aligned}\end{aligned}$$

To denote the active domain (i.e. set of keys) of a dictionary $\mathbf{d} \in \dictionary{K}{V}$, we use $\keys{\mathbf{d}} \subseteq K$ and for the range (i.e. set of values), $\values{\mathbf{d}} \subseteq V$. Formally: $$\begin{aligned}
  \forall \mathrm{K}, \mathrm{V}, \mathbf{d} \in \dictionary{\mathrm{K}}{\mathrm{V}} : \keys{\mathbf{d}} &\equiv \set{\build{k}{\exists v : \kv{k}{v} \in \mathbf{d}}} \\
  \forall \mathrm{K}, \mathrm{V}, \mathbf{d} \in \dictionary{\mathrm{K}}{\mathrm{V}} : \values{\mathbf{d}} &\equiv \set{\build{v}{\exists k : \kv{k}{v} \in \mathbf{d}}}\end{aligned}$$

Note that since the co-domain of $\values{}$ is a set, should different keys with equal values appear in the dictionary, the set will only contain one such value.

Dictionaries may be combined through the union operator $\cup$, which priorities the right-side operand in the case of a key-collision: $$\forall \mathbf{d} \in \mathrm{K}, \mathrm{V}, \tup{\mathbf{d}, \mathbf{e}} \in \dictionary{\mathrm{K}}{\mathrm{V}}^2 : \mathbf{d} \cup \mathbf{e} \equiv (\mathbf{d} \setminus \keys{\mathbf{e}}) \cup \mathbf{e}$$

## 3.6 Tuples {#sec:tuples}

Tuples are groups of values where each item may belong to a different set. They are denoted with parentheses, e.g. the tuple $t$ of the naturals $3$ and $5$ is denoted $t = \tup{3, 5}$, and it exists in the set of natural pairs sometimes denoted $\N \times \N$, but denoted in the present work as $\tuple{\N, \N}$.

We have frequent need to refer to a specific item within a tuple value and as such find it convenient to declare a name for each item. E.g. we may denote a tuple with two named natural components $a$ and $b$ as $T = \tuple{\isa{a}{\N},\,\isa{b}{\N}}$. We would denote an item $t \in T$ through subscripting its name, thus for some $t = \tup{\is{a}{3},\,\is{b}{5}}$, $t_{a} = 3$ and $t_{b} = 5$.

## 3.7 Sequences {#sec:sequences}

A sequence is a series of elements with particular ordering not dependent on their values. The set of sequences of elements all of which are drawn from some set $T$ is denoted $\sequence{T}$, and it defines a partial mapping $\N \to T$. The set of sequences containing exactly $n$ elements each a member of the set $T$ may be denoted $\sequence[n]{T}$ and accordingly defines a complete mapping $\Nmax{n} \to T$. Similarly, sets of sequences of at most $n$ elements and at least $n$ elements may be denoted $\sequence[:n]{T}$ and $\sequence[n:]{T}$ respectively. Finally, the set of sequences with length in set $N$ may be denoted $\sequence[N]{T}$.

Sequences are subscriptable, thus a specific item at index $i$ within a sequence $\mathbf{s}$ may be denoted $\mathbf{s}\subb{i}$, or where unambiguous, $\mathbf{s}\sub{i}$. A range may be denoted using an ellipsis for example: $\sq{0, 1, 2, 3}\sub{\dots2} = \sq{0, 1}$ and $\sq{0, 1, 2, 3}\sub{1\dots+2} = \sq{1, 2}$. The length of such a sequence may be denoted $\len{\mathbf{s}}$.

We denote modulo subscription as $\cyclic{\mathbf{s}\subb{i}} \equiv \mathbf{s}[\,i \rem \len{\mathbf{s}}\,]$. We denote the final element $x$ of a sequence $\mathbf{s} = \sq{..., x}$ through the function $\text{last}(\mathbf{s}) \equiv x$.

### 3.7.1 Construction

We may wish to define a sequence in terms of incremental subscripts of other values: $\sq{\mathbf{x}_0, \mathbf{x}_1, \dots }\sub{\dots n}$ denotes a sequence of $n$ values beginning $\mathbf{x}_0$ continuing up to $\mathbf{x}_{n-1}$. Furthermore, we may also wish to define a sequence as elements each of which are a function of their index $i$; in this case we denote $\sq{\build{f(i)}{i \orderedin \Nmax{n}}} \equiv \sq{f(0), f(1), \dots, f(n - 1)}$. Thus, when the ordering of elements matters we use $\orderedin$ rather than the unordered notation $\in$. The latter may also be written in short form $\sq{f(i \orderedin \Nmax{n})}$. This applies to any set which has an unambiguous ordering, particularly sequences, thus $\sq{\build{i^2}{i \orderedin \sq{1, 2, 3}}} = \sq{1, 4, 9}$. Multiple sequences may be combined, thus $\sq{\build{i \cdot j}{i \orderedin \sq{1, 2, 3}, j \orderedin \sq{2, 3, 4}}} = \sq{2, 6, 12}$.

As with sets, we use explicit notation $f^{\#}$ to denote a function mapping over all items of a sequence.

Sequences may be constructed from sets or other sequences whose order should be ignored through sequence ordering notation $\sqorderby{f(i)}{i \in X}$, which is defined to result in the set or sequence of its argument except that all elements $i$ are placed in ascending order of the corresponding value $f(i)$.

The key component may be elided in which case it is assumed to be ordered by the elements directly; i.e. $\order{i \in X} \equiv \sqorderby{i}{i \in X}$. $\sqorderuniqby{i}{i \in X}$ does the same, but excludes any duplicate values of $i$. E.g. assuming $\mathbf{s} = \sq{1, 3, 2, 3}$, then $\sqorderuniqby{i}{i \in \mathbf{s}} = \sq{1, 2, 3}$ and $\sqorderby{-i}{i \in \mathbf{s}} = \sq{3, 3, 2, 1}$.

Sets may be constructed from sequences with the regular set construction syntax, e.g. assuming $\mathbf{s} = \sq{1, 2, 3, 1}$, then $\set{\build{a}{a \in \mathbf{s}}}$ would be equivalent to $\set{1, 2, 3}$.

Sequences of values which themselves have a defined ordering have an implied ordering akin to a regular dictionary, thus $\sq{1, 2, 3} < \sq{1, 2, 4}$ and $\sq{1, 2, 3} < \sq{1, 2, 3, 1}$.

### 3.7.2 Editing

We define the sequence concatenation operator $\concat$ such that $\sq{\mathbf{x}_0, \mathbf{x}_1, \dots, \mathbf{y}_0, \mathbf{y}_1, \dots} \equiv \mathbf{x} \concat \mathbf{y}$. For sequences of sequences, we define a unary concatenate-all operator: $\concatall{\mathbf{x}}\equiv\mathbf{x}_0 \concat \mathbf{x}_1 \concat \dots$. Further, we denote element concatenation as $x \append i \equiv x \concat \sq{i}$. We denote the sequence made up of the first $n$ elements of sequence $\mathbf{s}$ to be ${\overrightarrow{\mathbf{s}}}^n \equiv \sq{\mathbf{s}_0, \mathbf{s}_1, \dots, \mathbf{s}_{n-1}}$, and only the final elements as ${\overleftarrow{\mathbf{s}}}^n$.

We define ${}^\text{T}\mathbf{x}$ as the transposition of the sequence-of-sequences $\mathbf{x}$, fully defined in equation [\[eq:transpose\]](#eq:transpose){reference-type="ref" reference="eq:transpose"}. We may also apply this to sequences-of-tuples to yield a tuple of sequences.

We denote sequence subtraction with a slight modification of the set subtraction operator; specifically, some sequence $\mathbf{s}$ excepting the left-most element equal to $v$ would be denoted $\mathbf{s}\seqminusl\set{v}$.

### 3.7.3 Summation

When summing over a sequence we indicate that duplicate items should be included (i.e. items should be implicitly distinguished by their location in the sequence) by using $\orderedin$ rather than $\in$. E.g. $\sum_{i \orderedin \sq{1, 1, 2}} i = 4$.

### 3.7.4 Boolean values

$\bitstring[s]$ denotes the set of Boolean strings of length $s$, thus $\bitstring[s] = \sequence[s]{\bool}$. When dealing with Boolean values we may assume an implicit equivalence mapping to a bit whereby $\top = 1$ and $\bot = 0$, thus $\bitstring[\Box] = \sequence[\Box]{\N_2}$. We use the function $\text{bits}(\blob) \in \bitstring$ to denote the sequence of bits, ordered with the most significant first, which represent the octet sequence $\blob$, thus $\text{bits}(\sq{160, 0}) = \sq{1, 0, 1, 0, 0, \dots}$.

The unary-not operator applies to both boolean values and sequences of boolean values, thus $\neg \top = \bot$ and $\neg \sq{\top, \bot} = \sq{\bot, \top}$.

### 3.7.5 Octets and Blobs

$\blob$ denotes the set of octet strings ("blobs") of arbitrary length. As might be expected, $\blob[x]$ denotes the set of such sequences of length $x$. $\blob[\$]$ denotes the subset of $\blob$ which are [ascii]{.smallcaps}-encoded strings. Note that while an octet has an implicit and obvious bijective relationship with natural numbers less than 256, and we may implicitly coerce between octet form and natural number form, we do not treat them as exactly equivalent entities. In particular for the purpose of serialization, an octet is always serialized to itself, whereas a natural number may be serialized as a sequence of potentially several octets, depending on its magnitude and the encoding variant.

### 3.7.6 Shuffling

We define the sequence-shuffle function $\fnfyshuffle$, originally introduced by [@fisheryates1938statistical], with an efficient in-place algorithm described by [@wikipedia2024fisheryates]. This accepts a sequence and some entropy and returns a sequence of the same length with the same elements but in an order determined by the entropy. The entropy may be provided as either an indefinite sequence of naturals or a hash. For a full definition see appendix [29](#sec:shuffle){reference-type="ref" reference="sec:shuffle"}.

## 3.8 Cryptography {#sec:cryptography}

### 3.8.1 Hashing

$\hash$ denotes the set of 256-bit values equivalent to $\blob[32]$. All hash functions in the present work output to this type and $\zerohash$ is the value equal to $\sq{0}_{32}$. We assume a function $\blake{m \in \blob} \in \hash$ denoting the Blake2b 256-bit hash introduced by [@rfc7693] and a function $\keccak{m \in \blob} \in \hash$ denoting the Keccak 256-bit hash as proposed by [@bertoni2013keccak] and utilized by [@wood2014ethereum].

The inputs of a hash function should be expected to be passed through our serialization codec $\mathcal{E}$ to yield an octet sequence to which the cryptography may be applied. (Note that an octet sequence conveniently yields an identity transform.) We may wish to interpret a sequence of octets as some other kind of value with the assumed decoder function $\decode{x \in \blob}$. In both cases, we may subscript the transformation function with the number of octets we expect the octet sequence term to have. Thus, $r = \mathcal{E}_4(x \in \N)$ would assert $x \in \Nbits{32}$ and $r \in \blob[4]$, whereas $s = \decode[8]{y \in \blob}$ would assert $y \in \blob[8]$ and $s \in \Nbits{64}$.

### 3.8.2 Signing Schemes {#sec:signing}

$\edsignature{k}{m \in \blob} \subset \blob[64]$ is the set of valid Ed25519 signatures, defined by [@rfc8032], made through knowledge of a secret key whose public key counterpart is $k \in \hash$ and whose message is $m$. To aid readability, we denote the set of valid public keys $\edkey$. Where [@rfc8032] admits alternative validation criteria, we adopt those of [@zip215].

We denote the set of valid Bandersnatch public keys as $\bskey$, defined in appendix [30](#sec:bandersnatch){reference-type="ref" reference="sec:bandersnatch"}. $\bssignature{k \in \bskey}{x \in \blob}{m \in \blob} \subset \blob[96]$ is the set of valid singly-contextualized [vrf]{.smallcaps} signatures utilizing the secret counterpart to the public key $k$, some context $x$ and message $m$.

$\bsringproof{r \in \ringroot}{x \in \blob}{m \in \blob} \subset \blob[784]$, meanwhile, is the set of valid Bandersnatch Ring[vrf]{.smallcaps} deterministic singly-contextualized proofs of knowledge of a secret within some sequence of public keys identified by a root in the set of valid *roots* $\ringroot \subset \blob[144]$. We denote $\getringroot{\mathbf{s} \in \sequence{\bskey}} \in \ringroot$ to be the root specific to the sequence of public key counterparts $\mathbf{s}$. A root implies a specific sequence of Bandersnatch key pairs, knowledge of one of the secrets would imply being capable of making a unique, valid---and anonymous---proof of knowledge of a unique secret within the sequence.

Both the Bandersnatch signature and Ring[vrf]{.smallcaps} proof strictly imply that a member utilized their secret key in combination with both the context $x$ and the message $m$; the difference is that the member is identified in the former and is anonymous in the latter. Furthermore, both define a [vrf]{.smallcaps} *output*, a high entropy hash influenced by $x$ but not by $m$, formally denoted $\banderout{\bsringproof{r}{x}{m}} \in \hash$ and $\banderout{\bssignature{k}{x}{m}} \in \hash$.

We use $\blskey \subset \blob[144]$ to denote the set of public keys for the [bls]{.smallcaps} signature scheme, described by [@jofc-2004-14130], on curve [bls]{.smallcaps}- defined by [@bls12-381], in the aggregatable form given by [@cryptoeprint:2022/1611]. We correspondingly use the notation $\blssignature{k}{m}$ to denote the set of valid [bls]{.smallcaps} signatures for public key $k \in \blskey$ and message $m \in \blob$.

We define the signature functions for creating valid signatures; $\edsigndata{k}{m} \in \edsignature{k}{m}$, $\blssigndata{k}{m} \in \blssignature{k}{m}$. We assert that the ability to compute a result for this function relies on knowledge of a secret key.

# 4 Overview {#sec:overview}

As in the Yellow Paper, we begin our formalisms by recalling that a blockchain may be defined as a pairing of some initial state together with a block-level state-transition function. The latter defines the posterior state given a pairing of some prior state and a block of data applied to it. Formally, we say: $$\begin{aligned}
\label{eq:statetransition}
\thestate' \equiv \transitionstate(\thestate, \block)\end{aligned}$$

Where $\thestate$ is the prior state, $\thestate'$ is the posterior state, $B$ is some valid block and $\transitionstate$ is our block-level state-transition function.

Broadly speaking, JAM (and indeed blockchains in general) may be defined simply by specifying $\transitionstate$ and some *genesis state* $\thestate^0$.[^7] We also make several additional assumptions of agreed knowledge: a universally known clock, and the practical means of sharing data with other systems operating under the same consensus rules. The latter two were both assumptions silently made in the *YP*.

## 4.1 The Block

To aid comprehension and definition of our protocol, we partition as many of our terms as possible into their functional components. We begin with the block $\block$ which may be restated as the header $\H$ and some input data external to the system and thus said to be *extrinsic*, $\extrinsic$: $$\begin{aligned}
  \label{eq:block}\block &\equiv \tup{\header, \extrinsic} \\
  \label{eq:extrinsic}\extrinsic &\equiv \tup{\xttickets, \xtpreimages, \xtguarantees, \xtassurances, \xtdisputes}\end{aligned}$$

The header is a collection of metadata primarily concerned with cryptographic references to the blockchain ancestors and the operands and result of the present transition. As an immutable known *a priori*, it is assumed to be available throughout the functional components of block transition. The extrinsic data is split into its several portions:

tickets

:   Tickets, used for the mechanism which manages the selection of validators for the permissioning of block authoring. This component is denoted $\xttickets$.

preimages

:   Static data which is presently being requested to be available for workloads to be able to fetch on demand. This is denoted $\xtpreimages$.

reports

:   Reports of newly completed workloads whose accuracy is guaranteed by specific validators. This is denoted $\xtguarantees$.

availability

:   Assurances by each validator concerning which of the input data of workloads they have correctly received and are storing locally. This is denoted $\xtassurances$.

disputes

:   Information relating to disputes between validators over the validity of reports. This is denoted $\xtdisputes$.

## 4.2 The State

Our state may be logically partitioned into several largely independent segments which can both help avoid visual clutter within our protocol description and provide formality over elements of computation which may be simultaneously calculated (i.e. parallelized). We therefore pronounce an equivalence between $\thestate$ (some complete state) and a tuple of partitioned segments of that state: $$\begin{aligned}
\label{eq:statecomposition}
  \thestate &\equiv \tup{\authpool, \recent, \lastaccout, \safrole, \accounts, \entropy, \stagingset, \activeset, \previousset, \availassignments, \thetime, \authqueue, \privileges, \disputes, \activity, \ready, \accumulated}\end{aligned}$$

In summary, $\accounts$ is the portion of state dealing with *services*, analogous in JAM to the Yellow Paper's (smart contract) *accounts*, the only state of the *YP*'s Ethereum. The identities of services which hold some privileged status are tracked in $\privileges$.

Validators, who are the set of economic actors uniquely privileged to help build and maintain the JAM chain, are identified within $\activeset$, archived in $\previousset$ and enqueued from $\stagingset$. All other state concerning the determination of these keys is held within $\safrole$. Note this is a departure from the *YP* proof-of-work definitions which were mostly stateless, and this set was not enumerated but rather limited to those with sufficient compute power to find a partial hash-collision in the [sha]{.smallcaps}- cryptographic hash function. An on-chain entropy pool is retained in $\entropy$.

Our state also tracks two aspects of each core: $\authpool$, the authorization requirement which work done on that core must satisfy at the time of being reported on-chain, together with the queue which fills this, $\authqueue$; and $\availassignments$, each of the cores' currently assigned *work-report guarantees*, the availability of whose *work-package* must yet be assured by a super-majority of validators.

Finally, details of the most recent blocks and timeslot index are tracked in $\recenthistory$ and $\thetime$ respectively, work-reports which are ready to be accumulated and work-packages which were recently accumulated are tracked in $\ready$ and $\accumulated$ respectively and, judgments are tracked in $\disputes$ and validator statistics are tracked in $\activity$.

### 4.2.1 State Transition Dependency Graph

Much as in the *YP*, we specify $\transitionstate$ as the implication of formulating all items of posterior state in terms of the prior state and block. To aid the architecting of implementations which parallelize this computation, we minimize the depth of the dependency graph where possible. The overall dependency graph is specified here: $$\begin{aligned}
\label{eq:transitionfunctioncomposition}
  \thetime' &\prec \theheader \\
  \recenthistorypostparentstaterootupdate &\prec \tup{\theheader, \recenthistory} \label{eq:betadagger} \\
  \safrole' &\prec \tup{\theheader, \thetime, \xttickets, \safrole, \stagingset, \entropy', \activeset', \disputes'} \\
  \entropy' &\prec \tup{\theheader, \thetime, \entropy} \\
  \activeset' &\prec \tup{\theheader, \thetime, \activeset, \safrole} \\
  \previousset' &\prec \tup{\theheader, \thetime, \previousset, \activeset} \\
  \disputes' &\prec \tup{\xtdisputes, \disputes} \\
  \availassignmentspostjudgment &\prec \tup{\xtdisputes, \availassignments} \label{eq:rhodagger} \\
  \availassignmentspostassurances &\prec \tup{\xtassurances, \availassignmentspostjudgment} \label{eq:rhoddagger} \\
  \availassignments' &\prec \tup{\xtguarantees, \availassignmentspostassurances, \activeset, \thetime'} \label{eq:rhoprime} \\
  \justbecameavailable^* &\prec \tup{\xtassurances, \availassignmentspostjudgment} \\
  \tup{\ready', \accumulated', \accountspostxfer, \privileges', \stagingset', \authqueue', \lastaccout', \accumulationstatistics} &\prec \tup{\justbecameavailable^*, \ready, \accumulated, \accountspre, \privileges, \stagingset, \authqueue, \thetime, \thetime'} \label{eq:accountspostxfer} \\
  \recenthistory' &\prec \tup{\theheader, \xtguarantees, \recenthistorypostparentstaterootupdate, \lastaccout'} \label{eq:betaprime} \\
  \accountspostpreimage &\prec \tup{\xtpreimages, \accountspostxfer, \thetime'} \label{eq:accountspostpreimage} \\
  \authpool' &\prec \tup{\theheader, \xtguarantees, \authqueue', \authpool} \\
  \activity' &\prec \tup{\xtguarantees, \xtpreimages, \xtassurances, \xttickets, \thetime, \activeset', \activity, \theheader, \accumulationstatistics}\!\!\!\!\!\!\!\!\end{aligned}$$

The only synchronous entanglements are visible through the intermediate components superscripted with a dagger and defined in equations [\[eq:betadagger\]](#eq:betadagger){reference-type="ref" reference="eq:betadagger"}, [\[eq:rhodagger\]](#eq:rhodagger){reference-type="ref" reference="eq:rhodagger"}, [\[eq:rhoddagger\]](#eq:rhoddagger){reference-type="ref" reference="eq:rhoddagger"}, [\[eq:rhoprime\]](#eq:rhoprime){reference-type="ref" reference="eq:rhoprime"}, [\[eq:accountspostxfer\]](#eq:accountspostxfer){reference-type="ref" reference="eq:accountspostxfer"}, [\[eq:betaprime\]](#eq:betaprime){reference-type="ref" reference="eq:betaprime"} and [\[eq:accountspostpreimage\]](#eq:accountspostpreimage){reference-type="ref" reference="eq:accountspostpreimage"}. The latter two mark a merge and join in the dependency graph and, concretely, imply that the availability extrinsic may be fully processed and accumulation of work happen before the preimage lookup extrinsic is folded into state.

## 4.3 Which History?

A blockchain is a sequence of blocks, each cryptographically referencing some prior block by including a hash of its header, all the way back to some first block which references the genesis header. We already presume consensus over this genesis header $\theheader^0$ and the state it represents already defined as $\thestate^0$.

By defining a deterministic function for deriving a single posterior state for any (valid) combination of prior state and block, we are able to define a unique *canonical* state for any given block. We generally call the block with the most ancestors the *head* and its state the *head state*.

It is generally possible for two blocks to be valid and yet reference the same prior block in what is known as a *fork*. This implies the possibility of two different heads, each with their own state. While we know of no way to strictly preclude this possibility, for the system to be useful we must nonetheless attempt to minimize it. We therefore strive to ensure that:

1.  []{#enum:wh:minimize label="enum:wh:minimize"} It be generally unlikely for two heads to form.

2.  []{#enum:wh:resolve label="enum:wh:resolve"} When two heads do form they be quickly resolved into a single head.

3.  []{#enum:wh:finalize label="enum:wh:finalize"} It be possible to identify a block not much older than the head which we can be extremely confident will form part of the blockchain's history in perpetuity. When a block becomes identified as such we call it *finalized* and this property naturally extends to all of its ancestor blocks.

These goals are achieved through a combination of two consensus mechanisms: *Safrole*, which governs the (not-necessarily forkless) extension of the blockchain; and *Grandpa*, which governs the finalization of some extension into canonical history. Thus, the former delivers point [\[enum:wh:minimize\]](#enum:wh:minimize){reference-type="ref" reference="enum:wh:minimize"}, the latter delivers point [\[enum:wh:finalize\]](#enum:wh:finalize){reference-type="ref" reference="enum:wh:finalize"} and both are important for delivering point [\[enum:wh:resolve\]](#enum:wh:resolve){reference-type="ref" reference="enum:wh:resolve"}. We describe these portions of the protocol in detail in sections [6](#sec:blockproduction){reference-type="ref" reference="sec:blockproduction"} and [\[sec:grandpa\]](#sec:grandpa){reference-type="ref" reference="sec:grandpa"} respectively.

While Safrole limits forks to a large extent (through cryptography, economics and common-time, below), there may be times when we wish to intentionally fork since we have come to know that a particular chain extension must be reverted. In regular operation this should never happen, however we cannot discount the possibility of malicious or malfunctioning nodes. We therefore define such an extension as any which contains a block in which data is reported which *any other* block's state has tagged as invalid (see section [10](#sec:disputes){reference-type="ref" reference="sec:disputes"} on how this is done). We further require that Grandpa not finalize any extension which contains such a block. See section [19](#sec:bestchain){reference-type="ref" reference="sec:bestchain"} for more information here.

## 4.4 Time {#sec:commonera}

We presume a pre-existing consensus over time specifically for block production and import. While this was not an assumption of Polkadot, pragmatic and resilient solutions exist including the [ntp]{.smallcaps} protocol and network. We utilize this assumption in only one way: we require that blocks be considered temporarily invalid if their timeslot is in the future. This is specified in detail in section [6](#sec:blockproduction){reference-type="ref" reference="sec:blockproduction"}.

Formally, we define the time in terms of seconds passed since the beginning of the JAM*Common Era*, 1200 [utc]{.smallcaps} on January 1, 2025.[^8] Midday [utc]{.smallcaps} is selected to ensure that all major timezones are on the same date at any exact 24-hour multiple from the beginning of the common era. Formally, this value is denoted $\wallclock$.

## 4.5 Best block

Given the recognition of a number of valid blocks, it is necessary to determine which should be treated as the "best" block, by which we mean the most recent block we believe will ultimately be within of all future JAM chains. The simplest and least risky means of doing this would be to inspect the Grandpa finality mechanism which is able to provide a block for which there is a very high degree of confidence it will remain an ancestor to any future chain head.

However, in reducing the risk of the resulting block ultimately not being within the canonical chain, Grandpa will typically return a block some small period older than the most recently authored block. (Existing deployments suggest around 1-2 blocks in the past under regular operation.) There are often circumstances when we may wish to have less latency at the risk of the returned block not ultimately forming a part of the future canonical chain. E.g. we may be in a position of being able to author a block, and we need to decide what its parent should be. Alternatively, we may care to speculate about the most recent state for the purpose of providing information to a downstream application reliant on the state of JAM.

In these cases, we define the best block as the head of the best chain, itself defined in section [19](#sec:bestchain){reference-type="ref" reference="sec:bestchain"}.

## 4.6 Economics

The present work describes a crypto-economic system, i.e. one combining elements of both cryptography and economics and game theory to deliver a self-sovereign digital service. In order to codify and manipulate economic incentives we define a token which is native to the system, which we will simply call *tokens* in the present work.

A value of tokens is generally referred to as a *balance*, and such a value is said to be a member of the set of balances, $\balance$, which is exactly equivalent to the set of naturals less than $2^{64}$ (i.e. 64-bit unsigned integers in coding parlance). Formally: $$\begin{aligned}
\label{eq:balance}
  \balance \equiv \Nbits{64}\end{aligned}$$

Though unimportant for the present work, we presume that there be a standard named denomination for $10^{9}$ tokens. This is different to both Ethereum (which uses a denomination of $10^{18}$), Polkadot (which uses a denomination of $10^{10}$) and Polkadot's experimental cousin Kusama (which uses $10^{12}$).

The fact that balances are constrained to being less than $2^{64}$ implies that there may never be more than around $18\times10^{9}$ tokens (each divisible into portions of $10^{-9}$) within JAM. We would expect that the total number of tokens ever issued will be a substantially smaller amount than this.

We further presume that a number of constant *prices* stated in terms of tokens are known. However we leave the specific values to be determined in following work:

::: description
[]{#eq:prices label="eq:prices"}

the additional minimum balance implied for a single item within a mapping.

the additional minimum balance implied for a single octet of data within a mapping.

the minimum balance implied for a service.
:::

## 4.7 The Virtual Machine and Gas {#sec:virtualmachineandgas}

In the present work, we presume the definition of a *Polkadot Virtual Machine* ([pvm]{.smallcaps}). This virtual machine is based around the [risc-v]{.smallcaps} instruction set architecture, specifically the [rv]{.smallcaps}[em]{.smallcaps} variant, and is the basis for introducing permissionless logic into our state-transition function.

The [pvm]{.smallcaps} is comparable to the [evm]{.smallcaps} defined in the Yellow Paper, but somewhat simpler: the complex instructions for cryptographic operations are missing as are those which deal with environmental interactions. Overall it is far less opinionated since it alters a pre-existing general purpose design, [risc-v]{.smallcaps}, and optimizes it for our needs. This gives us excellent pre-existing tooling, since [pvm]{.smallcaps} remains essentially compatible with [risc-v]{.smallcaps}, including support from the compiler toolkit [llvm]{.smallcaps} and languages such as Rust and C++. Furthermore, the instruction set simplicity which [risc-v]{.smallcaps} and [pvm]{.smallcaps} share, together with the register size (64-bit), active number (13) and endianness (little) make it especially well-suited for creating efficient recompilers on to common hardware architectures.

The [pvm]{.smallcaps} is fully defined in appendix [24](#sec:virtualmachine){reference-type="ref" reference="sec:virtualmachine"}, but for contextualization we will briefly summarize the basic invocation function $\Psi$ which computes the resultant state of a [pvm]{.smallcaps} instance initialized with some registers ($\sequence[13]{\pvmreg}$) and [ram]{.smallcaps} ($\ram$), within the limits of some amount of gas ($\gas$), a number of approximately time-proportional computational steps: $$\Psi\colon
  \tuple{\,
    \begin{alignedat}{2}
      &\blob,\,\ \ &&\pvmreg\\
      &\gas,\,\ \ &&\bool\\
      &\sequence[13]{\pvmreg},\,\ \ &&\ram\\
    \end{alignedat}
  \,}
  \to
  \tuple{\,
    \begin{aligned}
      &\set{\halt, \panic, \oog} \cup \set{\fault,\host} \times \pvmreg, \pvmreg,\\
      &\gas,\ \ \ \bool,\ \ \ \sequence[13]{\pvmreg},\ \ \ \ram
    \end{aligned}
  \,}$$

We refer to the time-proportional computational steps as *gas* (much like in the *YP*) and limit it to a 64-bit quantity. Within the context of the [pvm]{.smallcaps}, $\gascounter \in \gas$ is typically used to denote gas. $$\label{eq:gasregentry}
  \gas \equiv \Nbits{64}\ ,\quad
  \pvmreg \equiv \Nbits{64}$$

It is left as a rather important implementation detail to ensure that the amount of time taken while computing the function $\Psi(\dots, \gascounter, \dots)$ has a maximum computation time approximately proportional to the value of $\gascounter$ regardless of other operands.

The [pvm]{.smallcaps} is a very simple [risc]{.smallcaps} *register machine* and as such has 13 registers, each of which is a 64-bit quantity, denoted as $\pvmreg$, a natural less than $2^{64}$.[^9] Within the context of the [pvm]{.smallcaps}, $\registers \in \sequence[13]{\pvmreg}$ is typically used to denote the registers. $$\begin{aligned}
\label{eq:pvmmemory}
  \ram &\equiv \tuple{
    \isa{\ramNvalue}{\blob[2^{32}]},
    \isa{\ramNaccess}{\sequence[p]{\set{\text{W}, \text{R}, \none}}}
  }\,,\ p = \frac{2^{32}}{\Cpvmpagesize}\\
  \Cpvmpagesize &= 2^{12}\end{aligned}$$

The [pvm]{.smallcaps} assumes a simple pageable [ram]{.smallcaps} of 32-bit addressable octets situated in pages of $\Cpvmpagesize = 4096$ octets where each page may be either immutable, mutable or inaccessible. The [ram]{.smallcaps} definition $\ram$ includes two components: a value $\ramNvalue$ and access $\ramNaccess$. If the component is unspecified while being subscripted then the value component may be assumed. Within the context of the virtual machine, $\memory \in \ram$ is typically used to denote [ram]{.smallcaps}. $$\begin{aligned}
  \readable{\memory} &\equiv \set{\build{i}{\memory_\ramNaccess\subb{\floor{\nicefrac{i}{\Cpvmpagesize}}} \ne \none}} \\
  \writable{\memory} &\equiv \set{\build{i}{\memory_\ramNaccess\subb{\floor{\nicefrac{i}{\Cpvmpagesize}}} = \text{W} }}\end{aligned}$$

We define two sets of indices for the [ram]{.smallcaps} $\memory$: $\readable{\memory}$ is the set of indices which may be read from; and $\writable{\memory}$ is the set of indices which may be written to.

Invocation of the [pvm]{.smallcaps} has an exit-reason as the first item in the resultant tuple. It is either:

-   Regular program termination caused by an explicit halt instruction, $\halt$.

-   Irregular program termination caused by some exceptional circumstance, $\panic$.

-   Exhaustion of gas, $\oog$.

-   A page fault (attempt to access some address in [ram]{.smallcaps} which is not accessible), $\fault$. This includes the address of the page at fault.

-   An attempt at progressing a host-call, $\host$. This allows for the progression and integration of a context-dependent state-machine beyond the regular [pvm]{.smallcaps}.

The full definition follows in appendix [24](#sec:virtualmachine){reference-type="ref" reference="sec:virtualmachine"}.

## 4.8 Epochs and Slots {#sec:epochsandslots}

Unlike the *YP* Ethereum with its proof-of-work consensus system, JAM defines a proof-of-authority consensus mechanism, with the authorized validators presumed to be identified by a set of public keys and decided by a *staking* mechanism residing within some system hosted by JAM. The staking system is out of scope for the present work; instead there is an [api]{.smallcaps} which may be utilized to update these keys, and we presume that whatever logic is needed for the staking system will be introduced and utilize this [api]{.smallcaps} as needed.

The Safrole mechanism subdivides time following genesis into fixed length *epoch*s with each epoch divided into $\Cepochlen = 600$ time*slot*s each of uniform length $\Cslotseconds = 6$ seconds, given an epoch period of $\Cepochlen\cdot\Cslotseconds = 3600$ seconds or one hour.

This six-second slot period represents the minimum time between JAM blocks, and through Safrole we aim to strictly minimize forks arising both due to contention within a slot (where two valid blocks may be produced within the same six-second period) and due to contention over multiple slots (where two valid blocks are produced in different time slots but with the same parent).

Formally when identifying a timeslot index, we use a natural less than $2^{32}$ (in compute parlance, a 32-bit unsigned integer) indicating the number of six-second timeslots from the JAM Common Era. For use in this context we introduce the set $\timeslot$: $$\begin{aligned}
\label{eq:time}
  \timeslot \equiv \Nbits{32}\end{aligned}$$

This implies that the lifespan of the proposed protocol takes us to mid-August of the year 2840, which with the current course that humanity is on should be ample.

## 4.9 The Core Model and Services {#sec:coremodelandservices}

Whereas in the Ethereum Yellow Paper when defining the state machine which is held in consensus amongst all network participants, we presume that all machines maintaining the full network state and contributing to its enlargement---or, at least, hoping to---evaluate all computation. This "everybody does everything" approach might be called the *on-chain consensus model*. It is unfortunately not scalable, since the network can only process as much logic in consensus that it could hope any individual node is capable of doing itself within any given period of time.

### 4.9.1 In-core Consensus

In the present work, we achieve scalability of the work done through introducing a second model for such computation which we call the *in-core consensus model*. In this model, and under normal circumstances, only a subset of the network is responsible for actually executing any given computation and assuring the availability of any input data it relies upon to others. By doing this and assuming a certain amount of computational parallelism within the validator nodes of the network, we are able to scale the amount of computation done in consensus commensurate with the size of the network, and not with the computational power of any single machine. In the present work we expect the network to be able to do upwards of 300 times the amount of computation *in-core* as that which could be performed by a single machine running the virtual machine at full speed.

Since in-core consensus is not evaluated or verified by all nodes on the network, we must find other ways to become adequately confident that the results of the computation are correct, and any data used in determining this is available for a practical period of time. We do this through a crypto-economic game of three stages called *guaranteeing*, *assuring*, *auditing* and, potentially, *judging*. Respectively, these attach a substantial economic cost to the invalidity of some proposed computation; then a sufficient degree of confidence that the inputs of the computation will be available for some period of time; and finally, a sufficient degree of confidence that the validity of the computation (and thus enforcement of the first guarantee) will be checked by some party who we can expect to be honest.

All execution done in-core must be reproducible by any node synchronized to the portion of the chain which has been finalized. Execution done in-core is therefore designed to be as stateless as possible. The requirements for doing it include only the refinement code of the service, the code of the authorizer and any preimage lookups it carried out during its execution.

When a work-report is presented on-chain, a specific block known as the *lookup-anchor* is identified. Correct behavior requires that this must be in the finalized chain and reasonably recent, both properties which may be proven and thus are acceptable for use within a consensus protocol.

We describe this pipeline in detail in the relevant sections later.

### 4.9.2 On Services and Accounts

In *YP* Ethereum, we have two kinds of accounts: *contract accounts* (whose actions are defined deterministically based on the account's associated code and state) and *simple accounts* which act as gateways for data to arrive into the world state and are controlled by knowledge of some secret key. In JAM, all accounts are *service accounts*. Like Ethereum's contract accounts, they have an associated balance, some code and state. Since they are not controlled by a secret key, they do not need a nonce.

The question then arises: how can external data be fed into the world state of JAM? And, by extension, how does overall payment happen if not by deducting the account balances of those who sign transactions? The answer to the first lies in the fact that our service definition actually includes *multiple* code entry-points, one concerning *refinement* and the other concerning *accumulation*. The former acts as a sort of high-performance stateless processor, able to accept arbitrary input data and distill it into some much smaller amount of output data, which together with some metadata is known as a *digest*. The latter code is more stateful, providing access to certain on-chain functionality including the possibility of transferring balance and invoking the execution of code in other services. Being stateful this might be said to more closely correspond to the code of an Ethereum contract account.

To understand how JAM breaks up its service code is to understand JAM's fundamental proposition of generality and scalability. All data extrinsic to JAM is fed into the refinement code of some service. This code is not executed *on-chain* but rather is said to be executed *in-core*. Thus, whereas the accumulator code is subject to the same scalability constraints as Ethereum's contract accounts, refinement code is executed off-chain and subject to no such constraints, enabling JAM services to scale dramatically both in the size of their inputs and in the complexity of their computation.

While refinement and accumulation take place in consensus environments of a different nature, both are executed by the members of the same validator set. The JAM protocol through its rewards and penalties ensures that code executed *in-core* has a comparable level of crypto-economic security to that executed *on-chain*, leaving the primary difference between them one of scalability versus synchroneity.

As for managing payment, JAM introduces a new abstraction mechanism based around Polkadot's Agile Coretime. Within the Ethereum transactive model, the mechanism of account authorization is somewhat combined with the mechanism of purchasing blockspace, both relying on a cryptographic signature to identify a single "transactor" account. In JAM, these are separated and there is no such concept of a "transactor".

In place of Ethereum's gas model for purchasing and measuring blockspace, JAM has the concept of *coretime*, which is prepurchased and assigned to an authorization agent. Coretime is analogous to gas insofar as it is the underlying resource which is being consumed when utilizing JAM. Its procurement is out of scope in the present work and is expected to be managed by a system parachain operating within a parachains service itself blessed with a number of cores for running such system services. The authorization agent allows external actors to provide input to a service without necessarily needing to identify themselves as with Ethereum's transaction signatures. They are discussed in detail in section [8](#sec:authorization){reference-type="ref" reference="sec:authorization"}.

# 5 The Header {#sec:header}

We must first define the header in terms of its components. The header comprises a parent hash and prior state root ($\H_\Nparent$ and $\H_\Npriorstateroot$), an extrinsic hash $\H_\Nextrinsichash$, a time-slot index $\H_\Ntimeslot$, the epoch, winning-tickets and offenders markers $\H_\Nepochmark$, $\H_\Nwinnersmark$ and $\H_\Noffendersmark$, a block author index $\H_\Nauthorindex$ and two Bandersnatch signatures; the entropy-yielding [vrf]{.smallcaps} signature $\H_\Nvrfsig$ and a block seal $\H_\Nsealsig$. Headers may be serialized to an octet sequence with and without the latter seal component using $\fnencode$ and $\fnencodeunsignedheader$ respectively. Formally: $$\label{eq:header}
  \theheader \equiv \tup{\H_\Nparent, \H_\Npriorstateroot, \H_\Nextrinsichash, \H_\Ntimeslot, \H_\Nepochmark, \H_\Nwinnersmark, \H_\Noffendersmark, \H_\Nauthorindex, \H_\Nvrfsig, \H_\Nsealsig}$$

The blockchain is a sequence of blocks, each cryptographically referencing some prior block by including a hash derived from the parent's header, all the way back to some first block which references the genesis header. We already presume consensus over this genesis header $\genesisheader$ and the state it represents defined as $\genesisstate$.

Excepting the Genesis header, all block headers $\header$ have an associated parent header, whose hash is $\header_\Nparent$. We denote the parent header $\parentheader{\header} = P\left(\header\right)$: $$\header_\Nparent \in \hash \,,\quad \H_\Nparent \equiv \blake{\encode{P\left(\header\right)}}$$

$P$ is thus defined as being the mapping from one block header to its parent block header. With $P$, we are able to define the set of ancestor headers $\ancestors$: $$\begin{aligned}
\label{eq:ancestors}
  h \in \ancestors \Leftrightarrow h = \header \vee (\exists i \in \ancestors : h = P\left(i\right))\end{aligned}$$

We only require implementations to store headers of ancestors which were authored in the previous $\Cmaxlookupanchorage = 24$ hours of any block $\block$ they wish to validate.

The extrinsic hash is a Merkle commitment to the block's extrinsic data, taking care to allow for the possibility of reports and preimages to individually have their inclusion proven. Given any block $\block = \tup{\header, \extrinsic}$, then formally: $$\begin{aligned}
  \H_\Nextrinsichash &\in \hash \ ,\quad
  \H_\Nextrinsichash \equiv \blake{\encode{\blakemany{\mathbf{a}}}} \\
  \where \mathbf{a} &= \sq{
    \encodetickets{\xttickets},
    \mathbf{p},
    \mathbf{g},
    \encodeassurances{\xtassurances},
    \encodedisputes{\xtdisputes}
  } \\
  \also \mathbf{p} &= \encode{\var{\sq{\build{
    \tup{\encode[4]{\xpNserviceindex}, \blake{\xpNdata}}
  }{
    \tup{\xpNserviceindex, \xpNdata} \orderedin \xtpreimages
  }}}} \\
  \also \mathbf{g} &= \encode{\var{\sq{\build{
    \tup{\blake{\gNworkreport}, \encode[4]{\gNtimeslot}, \encodecredentials{\gNcredential}}
  }{
    \tup{\gNworkreport, \gNtimeslot, \gNcredential} \orderedin \xtguarantees
  }}}}\end{aligned}$$

A block may only be regarded as valid once the time-slot index $\H_\Ntimeslot$ is in the past. It is always strictly greater than that of its parent. Formally: $$\H_\Ntimeslot \in \timeslot \,,\quad
  P\left(\H\right)_\Ntimeslot < \H_\Ntimeslot\ \wedge\ \H_\Ntimeslot\cdot\Cslotseconds \leq \wallclock$$

Blocks considered invalid by this rule may become valid as $\wallclock$ advances.

The parent state root $\H_\Npriorstateroot$ is the root of a Merkle trie composed by the mapping of the *prior* state's Merkle root, which by definition is also the parent block's posterior state. This is a departure from both Polkadot and the Yellow Paper's Ethereum, in both of which a block's header contains the *posterior* state's Merkle root. We do this to facilitate the pipelining of block computation and in particular of Merklization. $$\H_\Npriorstateroot \in \hash \,,\quad \H_\Npriorstateroot \equiv \merklizestate{\thestate}$$

We assume the state-Merklization function $\fnmerklizestate$ is capable of transforming our state $\thestate$ into a 32-octet commitment. See appendix [27](#sec:statemerklization){reference-type="ref" reference="sec:statemerklization"} for a full definition of these two functions.

All blocks have an associated public key to identify the author of the block. We identify this as an index into the posterior current validator set $\activeset'$. We denote the Bandersnatch key of the author as $\H_\Nauthorbskey$ though note that this is merely an equivalence, and is not serialized as part of the header. $$\H_\Nauthorindex \in \Nmax{\len{\activeset'}} \,,\quad \H_\Nauthorbskey \equiv \activeset'[\H_\Nauthorindex]_\vkNbs$$

## 5.1 The Markers {#sec:markers}

If not $\none$, then the epoch marker specifies key and entropy relevant to the following epoch in case the ticket contest does not complete adequately (a very much unexpected eventuality). Similarly, the winning-tickets marker, if not $\none$, provides the series of 600 slot sealing "tickets" for the next epoch (see the next section). Finally, the offenders marker is the sequence of Ed25519 keys of newly misbehaving validators, to be fully explained in section [10](#sec:disputes){reference-type="ref" reference="sec:disputes"}. Formally: $$\H_\Nepochmark \in \optional{\tuple{\hash, \hash, \sequence[\valcount]{\tuple{\bskey, \edkey}}}}\,,\quad
  \H_\Nwinnersmark \in \optional{\sequence[\Cepochlen]{\safroleticket}}\,,\quad
  \H_\Noffendersmark \in \sequence{\edkey}$$

The terms are fully defined in sections [6.6](#sec:epochmarker){reference-type="ref" reference="sec:epochmarker"} and [10](#sec:disputes){reference-type="ref" reference="sec:disputes"}.

# 6 Block Production and Chain Growth {#sec:blockproduction}

As mentioned earlier, JAM is architected around a hybrid consensus mechanism, similar in nature to that of Polkadot's [Babe]{.smallcaps}/[Grandpa]{.smallcaps} hybrid. JAM's block production mechanism, termed Safrole after the novel Sassafras production mechanism of which it is a simplified variant, is a stateful system rather more complex than the Nakamoto consensus described in the *YP*.

The chief purpose of a block production consensus mechanism is to limit the rate at which new blocks may be authored and, ideally, preclude the possibility of "forks": multiple blocks with equal numbers of ancestors.

To achieve this, Safrole limits the possible author of any block within any given six-second timeslot to a single key-holder from within a prespecified sequence of *validators*. Furthermore, under normal operation, the identity of the key-holder of any future timeslot will have a very high degree of anonymity. As a side effect of its operation, we can generate a high-quality pool of entropy which may be used by other parts of the protocol and is accessible to services running on it.

Because of its tightly scoped role, the core of Safrole's state, $\safrole$, is independent of the rest of the protocol. It interacts with other portions of the protocol through $\stagingset$ and $\activeset$, the prospective and active sequences of validator keys respectively; $\thetime$, the most recent block's timeslot; and $\entropy$, the entropy accumulator.

The Safrole protocol determines, once per epoch, a *slot-sealer sequence* $\sealtickets$ of $\Cepochlen$ entries, one for each potential block within the epoch. Under normal operation, each entry is a *ticket*: an anonymous claim to a timeslot. Each block header includes its timeslot index $\H_\Ntimeslot$ (the number of six-second periods since the JAM Common Era began) and a valid seal signature $\H_\Nsealsig$, signed by the validator holding the secret key corresponding to the entry at the relevant index of $\sealtickets$. Each ticket is in fact a pseudonym for some validator which was agreed the privilege of authoring a block in the corresponding timeslot.

In order to generate $\sealtickets$ while keeping the correspondence between tickets and validators anonymous, we use a novel Ring[vrf]{.smallcaps} cryptographic scheme built on the Bandersnatch curve. This scheme allows validators to provide a proof which simultaneously: (1) guarantees the author controlled a key within the validator key sequence, and (2) produces an unbiasable deterministic hash output, giving us a secure verifiable random function ([vrf]{.smallcaps}). This anonymous [vrf]{.smallcaps} output is the *ticket identifier*. Validators submit their tickets throughout the epoch, accumulating them in $\ticketaccumulator$. The tickets with the best scores are then selected to populate the next epoch's slot-sealer sequence $\sealtickets$, determining which validator may author a block in each corresponding timeslot.

## 6.1 Timekeeping {#sec:timekeeping}

Here, $\thetime$ defines the most recent block's slot index, which we transition to the slot index as defined in the block's header: $$\label{eq:timeslotindex}
  \thetime \in \timeslot \ ,\quad
  \thetime' \equiv \H_\Ntimeslot$$

We track the slot index in state as $\thetime$ in order that we are able to easily both identify a new epoch and determine the slot at which the prior block was authored. We denote $e$ as the prior's epoch index and $m$ as the prior's slot phase index within that epoch and $e'$ and $m'$ are the corresponding values for the present block: $$\begin{aligned}
  \mathrm{let}\quad e \remainder m = \frac{\thetime}{\Cepochlen} \,,\quad
  e' \remainder m' = \frac{\thetime'}{\Cepochlen}\end{aligned}$$

## 6.2 Safrole Basic State {#sec:safrolebasicstate}

We restate $\safrole$ into a number of components: $$\begin{aligned}
  \label{eq:consensusstatecomposition}
  \safrole &\equiv \tuple{
    \pendingset,\,
    \epochroot,\,
    \sealtickets,\,
    \ticketaccumulator
  }\end{aligned}$$

$\epochroot$ is the epoch's root, a Bandersnatch ring root composed with the one Bandersnatch key of each of the next epoch's validators, defined in $\pendingset$ (itself defined in the next section). $$\begin{aligned}
  \label{eq:epochrootspec}
  \epochroot &\in \ringroot\end{aligned}$$

Finally, $\ticketaccumulator$ is the ticket accumulator, a sequence of highest-scoring ticket identifiers to be used for the next epoch. $\sealtickets$ is the current epoch's slot-sealer sequence, which is either a full complement of $\Cepochlen$ tickets or, in the case of a fallback mode, a sequence of $\Cepochlen$ Bandersnatch keys: $$\begin{aligned}
  \label{eq:ticketaccumulatorsealticketsspec}
  \ticketaccumulator \in \sequence[:\Cepochlen]{\safroleticket} \,,\quad
  \sealtickets \in \sequence[\Cepochlen]{\safroleticket} \cup \sequence[\Cepochlen]{\bskey}\end{aligned}$$

Here, $\safroleticket$ is used to denote the set of *tickets*, a combination of a verifiably random ticket identifier $\stNid$ and the ticket's entry-index $\stNentryindex$: $$\begin{aligned}
  \label{eq:ticket}
  \safroleticket &\equiv \tuple{
    \isa{\stNid}{\hash},\,
    \isa{\stNentryindex}{\N}
  }\end{aligned}$$

As we state in section [6.4](#sec:sealandentropy){reference-type="ref" reference="sec:sealandentropy"}, Safrole requires that every block header $\H$ contain a valid seal $\H_\Nsealsig$, which is a Bandersnatch signature produced with the private key corresponding to the entry at index $m'$ of the current epoch's slot-sealer sequence $\sealtickets'$.

## 6.3 Key Rotation {#sec:keyrotation}

In addition to the active sequence of validator keys $\activeset$ and staging sequence $\stagingset$, internal to the Safrole state we retain a pending sequence $\pendingset$. The active validator keys identifies the nodes which are currently privileged to author blocks and carry out the validation processes, whereas the pending keys $\pendingset$, which is reset to $\stagingset$ at the beginning of each epoch, is the sequence of keys which will be active in the next epoch and which determine the Bandersnatch ring root which authorizes tickets into the slot-sealer contest for the next epoch. The length of each sequence is always a multiple of 3 between 6 and $3\Ccorecount$. $$\begin{gathered}
  \label{eq:validatorkeys}
  \stagingset \in \allvalkeys \;,\quad
  \pendingset \in \allvalkeys \;,\quad
  \activeset \in \allvalkeys \;,\quad
  \previousset \in \allvalkeys \\
  \label{eq:valcount}
  \valcount \equiv \set{\build{3c}{c \in \Nclamp{2}{\Ccorecount+1}}}\end{gathered}$$

We must introduce $\valkey$, the set of validator key tuples. This is a combination of a set of cryptographic public keys and metadata which is an opaque octet sequence, but utilized to specify practical identifiers for the validator, not least a hardware address.

The set of validator keys itself is equivalent to the set of 336-octet sequences. However, for clarity, we divide the sequence into four easily denoted components. For any validator key $k$, the Bandersnatch key is denoted $k_\vkNbs$, and is equivalent to the first 32-octets; the Ed25519 key, $k_\vkNed$, is the second 32 octets; the [bls]{.smallcaps} key denoted $k_\vkNbls$ is equivalent to the following 144 octets, and finally the metadata $k_\vkNmetadata$ is the last 128 octets. Formally: $$\begin{aligned}
  \valkey &\equiv \blob[336] \\
  \forall \vkX \in \valkey : \vkX_\vkNbs \in \bskey &\equiv \vkX\subrange{0}{32} \\
  \forall \vkX \in \valkey : \vkX_\vkNed \in \edkey &\equiv \vkX\subrange{32}{32} \\
  \forall \vkX \in \valkey : \vkX_\vkNbls \in \blskey &\equiv \vkX\subrange{64}{144} \\
  \forall \vkX \in \valkey : \vkX_\vkNmetadata \in \metadatakey &\equiv \vkX\subrange{208}{128}\end{aligned}$$

We also define $\nullvalkey$, the *null* validator key, used in place of the key of a validator which must be prevented from taking part in the protocol. Formally: $$\label{eq:nullvalkey}
  \begin{aligned}
    \nullvalkey &\in \valkey \\
    (\nullvalkey)_\vkNbs &= \sq{0, 0, \dots} \\
    (\nullvalkey)_\vkNed &= \sq{2, 0, 0, \dots} \\
    (\nullvalkey)_\vkNbls &= \sq{0, 0, \dots} \\
    (\nullvalkey)_\vkNmetadata &= \sq{0, 0, \dots}
  \end{aligned}$$

No valid signature exists under $\nullvalkey$ since none of its cryptographic components is a valid public key. Note that this is the reason its Ed25519 component is $\sq{2, 0, 0, \dots}$ rather than zero: unlike the Bandersnatch and [bls]{.smallcaps} cases, the all-zero Ed25519 sequence does encode a curve point, of order four, under which a signature may be forged for any message without knowledge of any secret. The value $2$ instead encodes a $y$-coordinate admitting no corresponding curve point.

With a new epoch under regular conditions, validator keys get rotated and the epoch's Bandersnatch ring root is updated into $\epochroot'$: $$\begin{aligned}
  \tup{\pendingset', \activeset', \previousset', \epochroot'} &\equiv \begin{cases}
    (\Phi(\stagingset), \pendingset, \activeset, z) &\when e' > e \\ \tup{\pendingset, \activeset, \previousset, \epochroot} &\otherwise
  \end{cases} \\
  \nonumber \where z &= \getringroot{\sq{\build{k_\vkNbs}{k \orderedin \pendingset'}}} \\
  \label{eq:blacklistfilter} \Phi(\mathbf{k}) &\equiv \sq{
    \build{
      \begin{rcases}
        \nullvalkey &\when \vkX_\vkNed \in \offenders' \\
        \vkX &\otherwise
      \end{rcases}
    }{
      \vkX \orderedin \mathbf{k}
    }
  }\end{aligned}$$

Note that on epoch changes the posterior queued validator key sequence $\pendingset'$ is defined such that incoming keys belonging to the offenders $\offenders'$ are replaced with the null key $\nullvalkey$. The origin of the offenders is explained in section [10](#sec:disputes){reference-type="ref" reference="sec:disputes"}.

## 6.4 Sealing and Entropy Accumulation {#sec:sealandentropy}

The header must contain a valid seal and valid entropy source. These are two [vrf]{.smallcaps} signatures both using the private key corresponding to the slot-sealer sequence entry for the current timeslot; the message data of the former is the header's serialization omitting the seal component $\H_\Nsealsig$, whereas the latter is used as a bias-resistant entropy source and thus its message must already have been fixed: we use the entropy stemming from the [vrf]{.smallcaps} of the seal signature. Formally: $$\begin{aligned}
  \nonumber \using i = \cyclic{\sealtickets'[\H_\Ntimeslot]}\colon \\
  \label{eq:ticketconditiontrue}
  \sealtickets' \in \sequence{\safroleticket} &\implies \abracegroup[\,]{
      &i_\stNid = \banderout{\H_\Nsealsig}\,,\\
      &\H_\Nsealsig \in \bssignature{\H_\Nauthorbskey}{\Xticket \concat \entropy'_3 \append i_\stNentryindex}{\encodeunsignedheader{\H}}\,,\\
      &\isticketed = 1
  }\\
  \label{eq:ticketconditionfalse}
  \sealtickets' \in \sequence{\bskey} &\implies \abracegroup[\,]{
      &i = \H_\Nauthorbskey\,,\\
      &\H_\Nsealsig \in \bssignature{\H_\Nauthorbskey}{\Xfallback \concat \entropy'_3 \concat \encode[4]{\H_\Ntimeslot}}{\encodeunsignedheader{\H}}\,,\\
      &\isticketed = 0
  }\\
  \label{eq:vrfsigcheck}
  \H_\Nvrfsig &\in \bssignature{\H_\Nauthorbskey}{\Xentropy \concat \banderout{\H_\Nsealsig}}{\sq{}} \\
  \Xentropy &= \token{\$jam\_entropy}\\
  \Xfallback &= \token{\$jam\_fallback\_seal}\\
  \Xticket &= \token{\$jam\_ticket\_seal}
  \end{aligned}$$

Sealing using the ticket is of greater security, and we utilize this knowledge when determining a candidate block on which to extend the chain, detailed in section [19](#sec:bestchain){reference-type="ref" reference="sec:bestchain"}. We thus note that the block was sealed under the regular security with the boolean marker $\isticketed$. We define this only for the purpose of ease of later specification.

In addition to the entropy accumulator $\entropyaccumulator$, we retain three additional historical values of the accumulator at the point of each of the three most recently ended epochs, $\entropy_1$, $\entropy_2$ and $\entropy_3$. The second-oldest of these $\entropy_2$ is utilized to help ensure future entropy is unbiased (see equation [\[eq:ticketsextrinsic\]](#eq:ticketsextrinsic){reference-type="ref" reference="eq:ticketsextrinsic"}) and seed the fallback slot-sealer generation function with randomness (see equation [\[eq:slotkeysequence\]](#eq:slotkeysequence){reference-type="ref" reference="eq:slotkeysequence"}). The oldest is used to regenerate this randomness when verifying the seal above (see equations [\[eq:ticketconditionfalse\]](#eq:ticketconditionfalse){reference-type="ref" reference="eq:ticketconditionfalse"} and [\[eq:ticketconditiontrue\]](#eq:ticketconditiontrue){reference-type="ref" reference="eq:ticketconditiontrue"}). $$\begin{aligned}
  \label{eq:entropycomposition}
  \entropy &\in \sequence[4]{\hash}\end{aligned}$$

$\entropyaccumulator$ defines the state of the randomness accumulator to which the provably random output of the [vrf]{.smallcaps}, the signature over some unbiasable input, is combined each block. $\entropy_1$, $\entropy_2$ and $\entropy_3$ meanwhile retain the state of this accumulator at the end of the three most recently ended epochs in order. $$\begin{aligned}
  \entropyaccumulator' &\equiv \blake{\entropyaccumulator \concat \banderout{\H_\Nvrfsig}}\end{aligned}$$

On an epoch transition (identified as the condition $e' > e$), we therefore rotate the accumulator value into the history $\entropy_1$, $\entropy_2$ and $\entropy_3$: $$\begin{aligned}
  \tup{\entropy'_1, \entropy'_2, \entropy'_3} &\equiv \begin{cases}
    \tup{\entropy_0, \entropy_1, \entropy_2} &\when e' > e \\
    \tup{\entropy_1, \entropy_2, \entropy_3} &\otherwise
  \end{cases}\end{aligned}$$

## 6.5 The Slot-Sealer Sequence {#sec:slotkeysequence}

The posterior slot-sealer sequence $\sealtickets'$ is one of three expressions depending on the circumstance of the block. If the block is not the first in an epoch, then it remains unchanged from the prior $\sealtickets$. If the block signals the next epoch (by epoch index) and the previous block's slot was within the closing period of the previous epoch, then it takes the value of the prior ticket accumulator $\ticketaccumulator$. Otherwise, it takes the value of the fallback key sequence. Formally: $$\begin{aligned}
  \label{eq:slotkeysequence}
  \sealtickets' &\equiv \begin{cases}
    Z(\ticketaccumulator) &\when e' = e + 1 \wedge m \geq \Cepochtailstart \wedge \len{\ticketaccumulator} = \Cepochlen\!\!\\
    \sealtickets &\when e' = e \\
    F(\entropy'_2, \activeset') \!\!\!&\otherwise
  \end{cases}\end{aligned}$$

Here, we use $Z$ as the outside-in sequencer function, defined as follows: $$Z\colon\abracegroup[\,]{
    \sequence[\Cepochlen]{\safroleticket} &\to \sequence[\Cepochlen]{\safroleticket}\\
    \mathbf{s} &\mapsto \sq{\mathbf{s}_0, \mathbf{s}_{\len{\mathbf{s}} - 1}, \mathbf{s}_1, \mathbf{s}_{\len{\mathbf{s}} - 2}, \dots}\\
  }$$

Finally, $F$ is the fallback key sequence function which selects an epoch's worth of validator Bandersnatch keys ($\sequence[\Cepochlen]{\bskey}$) from the validator key sequence $\mathbf{k}$ using the entropy collected on-chain $r$: $$\label{eq:fallbackkeysequence}
  F\colon \abracegroup[\ ]{
    \tuple{\hash,\,\sequence{\valkey}} &\to \sequence[\Cepochlen]{\bskey}\\
    \tup{r,\, \mathbf{k}} &\mapsto \sq{\build{
      \cyclic{\mathbf{k}\sub{\decode[4]{\blake{r \concat \encode[4]{i}}_{\dots 4}}}}_\vkNbs
    }{
      i \in \epochindex
    }}
  }\!\!\!$$

## 6.6 The Markers {#sec:epochmarker}

The epoch and winning-tickets markers are information placed in the header in order to minimize data transfer necessary to determine the validator keys associated with any given epoch. They are particularly useful to nodes which do not synchronize the entire state for any given block since they facilitate the secure tracking of changes to the validator key sequences using only the chain of headers.

As mentioned earlier, the header's epoch marker $\H_\Nepochmark$ is either empty or, if the block is the first in a new epoch, then a tuple of the next and current epoch randomness, along with a sequence of tuples containing both Bandersnatch keys and Ed25519 keys for each validator defining the validator keys beginning in the next epoch. Formally: $$\begin{aligned}
  \label{eq:epochmarker}
  \H_\Nepochmark &\equiv \begin{cases}
    \tup{ \entropyaccumulator, \entropy_1, \sq{\build{
      \tup{k_\vkNbs, k_\vkNed}
    }{
      k \orderedin \pendingset'
    }} } &\when e' > e \\
    \none & \otherwise
  \end{cases}\end{aligned}$$

The winning-tickets marker $\H_\Nwinnersmark$ is either empty or, if the block is the first after the end of the submission period for tickets and if the ticket accumulator is saturated, then the final sequence of ticket identifiers. Formally: $$\begin{aligned}
  \label{eq:winningticketsmarker}
  \H_\Nwinnersmark &\equiv \begin{cases}
    Z(\ticketaccumulator) &\when e' = e \wedge m < \Cepochtailstart \le m' \wedge \len{\ticketaccumulator} = \Cepochlen \\
    \none & \otherwise
  \end{cases}\end{aligned}$$

## 6.7 The Extrinsic and Tickets {#sec:safrolextandtickets}

The extrinsic $\xttickets$ is a sequence of proofs of valid tickets; a ticket implies an entry in our epochal "contest" to determine which validators are privileged to author a block for each timeslot in the following epoch. Tickets specify an entry index (a natural number less than the maximum number of ticket entries per validator, defined in equation [\[eq:ticketsextrinsic\]](#eq:ticketsextrinsic){reference-type="ref" reference="eq:ticketsextrinsic"}) together with a proof of ticket's validity. The proof implies a ticket identifier, a high-entropy unbiasable 32-octet sequence, which is used both as a score in the aforementioned contest and as input for the block's entropy source $\textsc{vrf}$ signature.

Towards the end of the epoch (i.e. $\Cepochtailstart$ slots from the start) this contest is closed implying successive blocks within the same epoch must have an empty tickets extrinsic. At this point, the following epoch's slot-sealer sequence becomes fixed.

We define the extrinsic as a sequence of proofs of valid tickets, each of which is a tuple of an entry index and a proof of ticket validity. To ensure the accumulator can be saturated, when there are fewer validators, each validator is permitted more tickets. Formally: $$\begin{aligned}
  \label{eq:ticketsextrinsic}
  \begin{split}
    \xttickets &\in \sequence{\tuple{
      \isa{\xtNentryindex}{\Nmax{n}},\,
      \isa{\xtNproof}{\bsringproof{\epochroot'}{\Xticket \concat \entropy'_2 \append \xtNentryindex}{\sq{}}}
    }} \\
    &\phantom{{}\in{}} \where n = \ceil{\frac{2\Cepochlen}{\len{\pendingset'}}}
  \end{split} \\
  \label{eq:enforceticketlimit}
  \len{\xttickets} &\le \begin{cases}
      \Cmaxblocktickets &\when m' < \Cepochtailstart \\
      0 &\otherwise
  \end{cases}\end{aligned}$$

We define $\mathbf{n}$ as the sequence of new tickets, with the ticket identifier, a hash, defined as the output component of the Bandersnatch Ring[vrf]{.smallcaps} proof: $$\begin{aligned}
  \mathbf{n} &\equiv \sq{\build{
    \tup{
      \is{\stNid}{\banderout{i_\xtNproof}},\,
      \is{\stNentryindex}{i_\stNentryindex}
    }
  }{
    i \orderedin \xttickets
  }}\end{aligned}$$

The tickets submitted via the extrinsic must already have been placed in order of their implied identifier. Duplicate identifiers are never allowed lest a validator submit the same ticket multiple times: $$\begin{aligned}
  \mathbf{n} &= \sqorderuniqby{x_\stNid}{x \in \mathbf{n}} \\
  \set{ \build{ x_\stNid }{ x \in \mathbf{n} }} &\disjoint \set{ \build { x_\stNid }{ x \in \ticketaccumulator }}\end{aligned}$$

The new ticket accumulator $\ticketaccumulator'$ is constructed by merging new tickets into the previous accumulator value (or the empty sequence if it is a new epoch): $$\begin{aligned}
    \ticketaccumulator' &\equiv  {\overrightarrow{\sqorderby{x_\stNid}{x \in \mathbf{n} \cup \begin{cases} \none\ &\when e' > e \\ \ticketaccumulator\ &\otherwise \end{cases}}~}}^\Cepochlen \\
  \end{aligned}$$

The maximum size of the ticket accumulator is $\Cepochlen$. On each block, the accumulator becomes the lowest items of the sorted union of tickets from prior accumulator $\ticketaccumulator$ and the submitted tickets. It is invalid to include useless tickets in the extrinsic, so all submitted tickets must exist in their posterior ticket accumulator. Formally: $$\begin{aligned}
  \mathbf{n} \subseteq \ticketaccumulator'\end{aligned}$$

Note that it can be shown that in the case of an empty extrinsic $\xttickets = \sq{}$, as implied by $m' \ge \Cepochtailstart$, and unchanged epoch ($e' = e$), then $\ticketaccumulator' = \ticketaccumulator$.

# 7 Recent History {#sec:recenthistory}

We retain in state information on the most recent $\Crecenthistorylen$ blocks. This is used to preclude the possibility of duplicate or out of date work-reports from being submitted. $$\begin{aligned}
  \label{eq:recentspec}
  \recent &\equiv \tup{\recenthistory, \accoutbelt}\\
  \label{eq:recenthistoryspec}
  \recenthistory &\in \sequence[:\Crecenthistorylen]{\tuple{
    \isa{\rhNheaderhash}{\hash},
    \isa{\rhNstateroot}{\hash},
    \isa{\rhNaccoutlogsuperpeak}{\hash},
    \isa{\rhNtimeslot}{\timeslot},
    \isa{\rhNreportedpackagehashes}{\dictionary{\hash}{\hash}}
  }}\\
  \label{eq:accoutbeltspec}
  \accoutbelt &\in \sequence{\optional{\hash}} \\
  \label{eq:lastaccoutspec}
  \lastaccout &\in \sequence{\tup{\serviceid, \hash}}\end{aligned}$$

For each recent block, we retain its header hash, its state root, its accumulation-result [mmb]{.smallcaps} and the corresponding work-package hashes of each item reported (which is no more than the total number of cores, $\Ccorecount = 341$).

During the accumulation stage, a value with the partial transition of this state is provided which contains the correction for the newly-known state-root of the parent block: $$\label{eq:correctlaststateroot}
  \recenthistorypostparentstaterootupdate \equiv \recenthistory\quad\exc\quad\recenthistorypostparentstaterootupdate\subb{\len{\recenthistory} - 1}_\rhNstateroot = \H_\Npriorstateroot$$

We define the new Accumulation Output Log $\accoutbelt$. This is formed from the block's accumulation-output sequence $\lastaccout'$ (defined in section [12](#sec:accumulation){reference-type="ref" reference="sec:accumulation"}), taking its root using the basic binary Merklization function ($\fnmerklizewb$, defined in appendix [28](#sec:merklization){reference-type="ref" reference="sec:merklization"}) and appending it to the previous log value with the [mmb]{.smallcaps} append function (defined in appendix [28.2](#sec:mmr){reference-type="ref" reference="sec:mmr"}). Throughout, the Keccak hash function is used to maximize compatibility with legacy systems: $$\begin{aligned}
  \using \mathbf{s} &= \sq{\build{\encode[4]{s} \concat \encode{h}}{\tup{s, h} \orderedin \lastaccout'}}\\
  \label{eq:accoutbeltdef}
  \accoutbelt' &\equiv \mmrappend{\accoutbelt, \merklizewb{\mathbf{s}, \fnkeccak}, \fnkeccak}\end{aligned}$$

The final state transition for $\recenthistory$ appends a new item including the new block's header hash, a Merkle commitment to the block's Accumulation Output Log and the set of work-reports made into it (for which we use the guarantees extrinsic, $\xtguarantees$). Formally: $$\label{eq:recenthistorydef}
  \begin{aligned}
    \recenthistory' &\equiv {\overleftarrow{\recenthistorypostparentstaterootupdate \append \tup{
      \is{\rhNheaderhash}{\blake{\theheader}},
      \is{\rhNstateroot}{\zerohash},
      \is{\rhNaccoutlogsuperpeak}{\mmrsuperpeak{\accoutbelt'}},
      \is{\rhNtimeslot}{\H_\Ntimeslot},
      \rhNreportedpackagehashes
      }}}^\Crecenthistorylen \\
    \where \rhNreportedpackagehashes &= \set{\build{
        \kv{
          ((g_\gNworkreport)_\wrNavspec)_\asNpackagehash
        }{
          ((g_\gNworkreport)_\wrNavspec)_\asNsegroot
        }
      }{
        g \in \xtguarantees
      }}
  \end{aligned}$$

The new state-trie root is the zero hash, $\zerohash$, which is inaccurate but safe since $\recent'$ is not utilized except to define the next block's $\recentpostparentstaterootupdate$, which contains a corrected value for this, as per equation [\[eq:correctlaststateroot\]](#eq:correctlaststateroot){reference-type="ref" reference="eq:correctlaststateroot"}.

# 8 Authorization {#sec:authorization}

We have previously discussed the model of work-packages and services in section [4.9](#sec:coremodelandservices){reference-type="ref" reference="sec:coremodelandservices"}, however we have yet to make a substantial discussion of exactly how some *coretime* resource may be apportioned to some work-package and its associated service. In the *YP* Ethereum model, the underlying resource, gas, is procured at the point of introduction on-chain and the purchaser is always the same agent who authors the data which describes the work to be done (i.e. the transaction). Conversely, in Polkadot the underlying resource, a parachain slot, is procured with a substantial deposit for typically 24 months at a time and the procurer, generally a parachain team, will often have no direct relation to the author of the work to be done (i.e. a parachain block).

On a principle of flexibility, we would wish JAM capable of supporting a range of interaction patterns both Ethereum-style and Polkadot-style. In an effort to do so, we introduce the *authorization system*, a means of disentangling the intention of usage for some coretime from the specification and submission of a particular workload to be executed on it. We are thus able to disassociate the purchase and assignment of coretime from the specific determination of work to be done with it, and so are able to support both Ethereum-style and Polkadot-style interaction patterns.

## 8.1 Authorizers and Authorizations

The authorization system involves three key concepts: *Authorizers*, *Tokens* and *Traces*. A Token is simply a piece of opaque data to be included with a work-package to help make an argument that the work-package should be authorized. Similarly, a Trace is a piece of opaque data which helps characterize or describe some successful authorization. An Authorizer meanwhile, is a piece of logic which executes within some pre-specified and well-known computational limits and determines whether a work-package---including its Token---is authorized for execution on some particular core and yields a Trace on success.

Authorizers are identified as the hash of their [pvm]{.smallcaps} code hash concatenated with their Configuration blob, the latter being, like Tokens and Traces, opaque data meaningful to the [pvm]{.smallcaps} code. The process by which work-packages are determined to be authorized (or not) is not the competence of on-chain logic and happens entirely in-core and as such is discussed in section [14.3](#sec:packagesanditems){reference-type="ref" reference="sec:packagesanditems"}. However, on-chain logic must identify each set of authorizers assigned to each core in order to verify that a work-package is legitimately able to utilize that resource. It is this subsystem we will now define.

## 8.2 Pool and Queue

We define the set of authorizers allowable for a particular core $\Ncore$ as the *authorizer pool* $\authpool[\Ncore]$. To maintain this value, a further portion of state is tracked for each core: the core's current *authorizer queue* $\authqueue[\Ncore]$, from which we draw values to fill the pool. Formally: $$\label{eq:authstatecomposition}
  \authpool \in \sequence[\Ccorecount]{\sequence[:\Cauthpoolsize]{\hash}}\ , \qquad
  \authqueue \in \sequence[\Ccorecount]{\sequence[\Cauthqueuesize]{\hash}}$$

Note: The portion of state $\authqueue$ may be altered only through an exogenous call made from the accumulate logic of an appropriately privileged service.

The state transition of a block involves placing a new authorization into the pool from the queue: $$\begin{aligned}
  &\forall \Ncore \in \coreindex : \authpool'\subb{\Ncore} \equiv {\overleftarrow{F(\Ncore) \append \cyclic{\authqueue'\subb{\Ncore}\subb{\H_\Ntimeslot}}}}^{\Cauthpoolsize} \\
  &F(\Ncore) \equiv \begin{cases} \authpool[\Ncore] \seqminusl \set{(g_\gNworkreport)_\wrNauthorizer} &\when \exists g \in \xtguarantees : (g_\gNworkreport)_\Ncore = \Ncore \\ \authpool[\Ncore] & \otherwise \end{cases}\end{aligned}$$

Since $\authpool'$ is dependent on $\authqueue'$, practically speaking, this step must be computed after accumulation, the stage in which $\authqueue'$ is defined. Note that we utilize the guarantees extrinsic $\xtguarantees$ to remove the oldest authorizer which has been used to justify a guaranteed work-package in the current block. This is further defined in equation [\[eq:guaranteesextrinsic\]](#eq:guaranteesextrinsic){reference-type="ref" reference="eq:guaranteesextrinsic"}.

# 9 Service Accounts {#sec:accounts}

As we already noted, a service in JAM is somewhat analogous to a smart contract in Ethereum in that it includes amongst other items, a code component, a storage component and a balance. Unlike Ethereum, the code is split over two isolated entry-points each with their own environmental conditions; one, *Refinement*, is essentially stateless and happens in-core, and the other, *Accumulation*, which is stateful and happens on-chain. It is the latter which we will concern ourselves with now.

Service accounts are held in state under $\accounts$, a partial mapping from a service identifier $\serviceid$ into a tuple of named elements which specify the attributes of the service relevant to the JAM protocol. Formally: $$\begin{aligned}
\label{eq:serviceaccounts}
  \serviceid &\equiv \Nbits{32} \\
  \accounts &\in \dictionary{\serviceid}{\serviceaccount}\end{aligned}$$

The service account is defined as the tuple of storage dictionary $\saNstorage$, preimage lookup dictionaries $\saNpreimages$ and $\saNrequests$, code hash $\saNcodehash$, balance $\saNbalance$ and gratis storage offset $\saNgratis$, supervisor $\saNsupervisor$ and its creation slot $\saNsupervisorcreated$ and protected balance $\saNsupervisorbalance$, as well as the two code gas limits $\saNminaccgas$ & $\saNminmemogas$. We also record certain usage characteristics concerning the account: the time slot at creation $\saNcreated$, the time slot at the most recent accumulation $\saNlastacc$ and the parent service $\saNparent$. Formally: $$\begin{aligned}
\label{eq:serviceaccount}
  \serviceaccount \equiv \tuple{\ \begin{aligned}
    \saNstorage &\in \dictionary{\blob}{\blob}\,,\
    \saNpreimages \in \dictionary{\hash}{\blob}\,,\\
    \saNrequests &\in \dictionary{\tuple{\hash,\preimagelen}}{\sequence[:3]{\timeslot}}\,,\
    \saNgratis \in \balance\,,\
    \saNcodehash \in \hash\,,\\
    \saNbalance &\in \balance\,,\
    \saNsupervisor \in \serviceid\,,\
    \saNsupervisorcreated \in \timeslot\,,\
    \saNsupervisorbalance \in \balance\,,\\
    \saNminaccgas &\in \gas\,,\
    \saNminmemogas \in \gas\,,\
    \saNcreated \in \timeslot\,,\
    \saNlastacc \in \timeslot\,,\
    \saNparent \in \serviceid\\
    %i, o, f
  \end{aligned}\,}\end{aligned}$$

Thus, the balance of the service of index $s$ would be denoted $\accounts\subb{s}_\saNbalance$ and the storage item of key $\mathbf{k} \in \blob$ for that service is written $\accounts\subb{s}_\saNstorage\subb{\mathbf{k}}$.

## 9.1 Code and Gas

The code of a service account is identified by a hash which, if the service is to be functional, must be present within its preimage lookup (see section [9.2](#sec:lookups){reference-type="ref" reference="sec:lookups"}). We thus define the actual code $\saNcode$: $$\begin{aligned}
  \forall \mathbf{a} \in \serviceaccount : \mathbf{a}_\saNcode \equiv \mathbf{a}_\saNpreimages[\mathbf{a}_\saNcodehash]\end{aligned}$$ To be functional, service code must follow the standard JAM program blob format, defined in appendix [24.7](#sec:standardprograminit){reference-type="ref" reference="sec:standardprograminit"}.

There are two entry-points in the code:

0 `refine`

:   Refinement, executed in-core and stateless.[^10]

1 `accumulate`

:   Accumulation, executed on-chain and stateful.

Refinement and accumulation are described in more detail in sections [14.4](#sec:computeworkreport){reference-type="ref" reference="sec:computeworkreport"} and [12.2](#sec:accumulationexecution){reference-type="ref" reference="sec:accumulationexecution"} respectively.

As stated in appendix [24](#sec:virtualmachine){reference-type="ref" reference="sec:virtualmachine"}, execution time in the JAM virtual machine is measured deterministically in units of *gas*, represented as a natural number less than $2^{64}$ and formally denoted $\gas$. There are two limits specified in the account, which determine the minimum gas required in order to execute the *Accumulate* entry-point of the service's code. $\saNminaccgas$ is the minimum gas required per work-item, while $\saNminmemogas$ is the minimum gas required per deferred-transfer.

## 9.2 Preimage Lookups {#sec:lookups}

In addition to storing data in arbitrary key/value pairs available only on-chain, an account may also solicit data to be made available also in-core, and thus available to the Refine logic of the service's code. State concerning this facility is held under the service's $\saNpreimages$ and $\saNrequests$ components.

There are several differences between preimage-lookups and storage. Firstly, preimage-lookups act as a mapping from a hash to its preimage, whereas general storage maps arbitrary keys to values. Secondly, preimage data is supplied extrinsically, whereas storage data originates as part of the service's accumulation. Thirdly preimage data, once supplied, may not be removed freely; instead it goes through a process of being marked as unavailable, and only after a period of time may it be removed from state. This ensures that historical information on its existence is retained. The final point especially is important since preimage data is designed to be queried in-core, under the Refine logic of the service's code, and thus it is important that the historical availability of the preimage is known.

We begin by reformulating the portion of state concerning our data-lookup system. The purpose of this system is to provide a means of storing static data on-chain such that it may later be made available within the execution of any service code as a function accepting only the hash of the data and its length in octets.

During the on-chain execution of the *Accumulate* function, this is trivial to achieve since there is inherently a state which all validators verifying the block necessarily have complete knowledge of, i.e. $\thestate$. However, for the in-core execution of *Refine*, there is no such state inherently available to all validators; we thus name a historical state, the *lookup anchor* which must be considered recently finalized before the work's implications may be accumulated hence providing this guarantee.

By retaining historical information on its availability, we become confident that any validator with a recently finalized view of the chain is able to determine whether any given preimage was available at any time within the period where auditing may occur. This ensures confidence that judgments will be deterministic even without consensus on chain state.

Restated, we must be able to define some *historical* lookup function $\histlookup$ which determines whether the preimage of some hash was available for lookup by some service account at some timeslot, and if so, provide it: $$\begin{aligned}
  \histlookup\colon \abracegroup[\ ]{
    \tuple{\serviceaccount, \Nmax{(\H_\Ntimeslot - \Cexpungeperiod) \dots \H_\Ntimeslot}, \hash} &\to \optional{\blob} \\
    (\mathbf{a}, t, \blake{\mathbf{p}}) &\mapsto v : v \in \set{ \mathbf{p}, \none }
  }
\end{aligned}$$

This function is defined shortly below in equation [\[eq:historicallookup\]](#eq:historicallookup){reference-type="ref" reference="eq:historicallookup"}.

The preimage lookup for some service of index $s$ is denoted $\accounts\subb{s}_\saNpreimages$ is a dictionary mapping a hash to its corresponding preimage. Additionally, there is metadata associated with the lookup denoted $\accounts\subb{s}_\saNrequests$ which is a dictionary mapping some hash and presupposed length into historical information.

### 9.2.1 Invariants

The state of the lookup system naturally satisfies a number of invariants. Firstly, any preimage value must correspond to its hash, equation [\[eq:preimageconstraints\]](#eq:preimageconstraints){reference-type="ref" reference="eq:preimageconstraints"}. Secondly, a preimage value being in state implies that its hash and length pair has some associated status, also in equation [\[eq:preimageconstraints\]](#eq:preimageconstraints){reference-type="ref" reference="eq:preimageconstraints"}. Formally: $$\label{eq:preimageconstraints}
  \forall \mathbf{a} \in \serviceaccount, \kv{h}{\mathbf{d}} \in \mathbf{a}_\saNpreimages \Rightarrow
    h = \blake{\mathbf{d}}\wedge
    \tup{h , \len{\mathbf{d}}} \in \keys{\mathbf{a}_\saNrequests}$$

### 9.2.2 Semantics

The historical status component $h \in \sequence[:3]{\timeslot}$ is a sequence of up to three time slots and the cardinality of this sequence implies one of four modes:

-   $h = \sequence{}$: The preimage is *requested*, but has not yet been supplied.

-   $h \in \sequence[1]{\timeslot}$: The preimage is *available* and has been from time $h_0$.

-   $h \in \sequence[2]{\timeslot}$: The previously available preimage is now *unavailable* since time $h_1$. It had been available from time $h_0$.

-   $h \in \sequence[3]{\timeslot}$: The preimage is *available* and has been from time $h_2$. It had previously been available from time $h_0$ until time $h_1$.

The historical lookup function $\histlookup$ may now be defined as: $$\begin{aligned}\label{eq:historicallookup}
    &\histlookup\colon \tuple{\serviceaccount, \timeslot, \hash} \to \optional{\blob} \\
    &\histlookup(\mathbf{a}, t, h) \equiv \begin{cases}
      \mathbf{a}_\saNpreimages\subb{h}\!\!\!\! &\when h \in \keys{\mathbf{a}_\saNpreimages} \wedge I(\mathbf{a}_\saNrequests\subb{h, \len{\mathbf{a}_\saNpreimages\subb{h}}}, t) \!\!\!\!\! \\
      \none &\otherwise
    \end{cases}\\
    &\where I(\mathbf{l}, t) = \begin{cases}
      \bot &\when \sq{} = \mathbf{l} \\
      x \le t &\when \sq{x} = \mathbf{l} \\
      x \le t < y &\when \sq{x, y} = \mathbf{l} \\
      x \le t < y \vee z \le t &\when \sq{x, y, z} = \mathbf{l} \\
    \end{cases}
  \end{aligned}$$

## 9.3 Account Footprint and Threshold Balance

We define the dependent values $\saNitems$ and $\saNoctets$ as the storage footprint of the service, specifically the number of items in storage and the total number of octets used in storage. They are defined purely in terms of the storage map of a service, and it must be assumed that whenever a service's storage is changed, these change also.

Furthermore, as we will see in the account serialization function in section [26](#sec:serialization){reference-type="ref" reference="sec:serialization"}, these are expected to be found explicitly within the Merklized state data.

We may then define a third dependent term $\saNminbalance$, the minimum, or *threshold*, balance needed for any given service account in terms of its storage footprint. $$\begin{aligned}
  \forall \mathbf{a} \in \serviceaccount\colon \abracegroup{
    \mathbf{a}_\saNitems &\equiv
      2\cdot\len{\,\mathbf{a}_\saNrequests\,} + \len{\,\mathbf{a}_\saNstorage\,} \\
    \mathbf{a}_\saNoctets &\equiv
      \sum\limits_{\,\tup{h, z} \in \keys{\mathbf{a}_\saNrequests}\,} \!\!\!\!81 + z \\
    &\phantom{\equiv\ } + \sum\limits_{\kv{x}{y} \in \mathbf{a}_\saNstorage} 34 + \len{y} + \len{x} \\
    \label{eq:deposits}
    \mathbf{a}_\saNminbalance &\equiv
      \max(0,
        \Cbasedeposit
        + \Citemdeposit \cdot \mathbf{a}_\saNitems
        + \Cbytedeposit \cdot \mathbf{a}_\saNoctets
        - \mathbf{a}_\saNgratis
      )
  }\end{aligned}$$

## 9.4 Service Privileges

JAM includes the ability to bestow privileges on a number of services. The portion of state in which this is held is denoted $\privileges$ and includes five kinds of privilege. The first, $\manager$, is the index of the *manager* service which is the service able to effect an alteration of $\privileges$ from block to block as well as bestow services with storage deposit credits. The next, $\delegator$, is able to set $\stagingset$. Then $\registrar$ alone is able to create new service accounts with indices in the protected range. The following, $\assigners$, are the service indices capable of altering the authorizer queue $\authqueue$, one for each core. The delegator, registrar and assigner privileges are *owned*: the holder of each may pass it on to another service through the `bless` host-call, though an alteration made by the manager within the same block takes precedence (see equation [\[eq:accpar\]](#eq:accpar){reference-type="ref" reference="eq:accpar"}).

Finally, $\alwaysaccers$ is a small dictionary containing the indices of services which automatically accumulate in each block together with a basic amount of gas with which each accumulates. Formally: $$\begin{aligned}
  \label{eq:privilegestype}
  \privilegestype &\equiv \tuple{\begin{aligned}
    \isa{\prNmanager&}{\serviceid}\,,\;
    \isa{\prNdelegator}{\serviceid}\,,\;
    \isa{\prNregistrar}{\serviceid}\,,\\
    \isa{\prNassigners&}{\sequence[\Ccorecount]{\serviceid}}\,,\;
    \isa{\prNalwaysaccers}{\dictionary{\serviceid}{\gas}}
  \end{aligned}} \\
  \label{eq:privilegesspec}
  \privileges &\in \privilegestype\end{aligned}$$

## 9.5 Supervisors

Each service has a designated *supervisor* $\saNsupervisor$; all non-privileged mutating operations are permitted to be done on a service by its supervisor. Only the supervisor may designate a new supervisor (using the `supervisor` host-call). A service's supervisor may be itself.

In addition to the regular balance of a service $\saNbalance$, there is an additional supervisor balance $\saNsupervisorbalance$. This balance is aggregated with the regular balance when determining data footprint limits for the service, but may only be transferred by the supervisor.

Alongside a service's supervisor $\saNsupervisor$, we record the time slot in which the supervisor was created $\saNsupervisorcreated$. We define the *effective supervisor* of a service to be the designated supervisor $\saNsupervisor$ if this service exists and has the expected creation slot, or the service itself otherwise. The purpose of the creation slot check is to prevent unintentional transfer of power in the case that the supervisor is ejected and a new service is created with the same identifier: the new service will *not* be considered the supervisor despite having the correct identifier, as it will have a newer creation slot. For convenience, given a service accounts dictionary $\mathbf{d}$ and a service identifier $s$, we express the effective supervisor of $s$ as $\effectivesupervisor{\mathbf{d}}{s}$. Formally: $$\label{eq:effectivesupervisor}
  \begin{aligned}
    &\forall \mathbf{d} \in \dictionary{\serviceid}{\serviceaccount}, s \in \keys{\mathbf{d}} : \\
    &\quad\begin{aligned}
      \effectivesupervisor{\mathbf{d}}{s} &\equiv \begin{cases}
        u &\when u \in \keys{\mathbf{d}} \land \mathbf{d}\subb{u}_\saNcreated = d \\
        s &\otherwise
      \end{cases} \\
      &\phantom{{}\equiv{}} \where u = \mathbf{d}\subb{s}_\saNsupervisor \\
      &\phantom{{}\equiv{}} \also d = \mathbf{d}\subb{s}_\saNsupervisorcreated
    \end{aligned}
  \end{aligned}$$

# 10 Disputes, Verdicts and Judgments {#sec:disputes}

JAM provides a means of recording *judgments*: consequential votes amongst most of the validators over the validity of a *work-report* (a unit of work done within JAM, see section [11](#sec:reporting){reference-type="ref" reference="sec:reporting"}). Such collections of judgments are known as *verdicts*. JAM also provides a means of registering *offenses*, judgments and guarantees which dissent with an established *verdict*. Together these form the *disputes* system.

The registration of a verdict is not expected to happen very often in practice, however it is an important security backstop for removing and banning invalid work-reports from the processing pipeline as well as removing troublesome keys from the validator set where there is consensus over their malfunction. It also helps coordinate nodes to revert chain-extensions containing invalid work-reports and provides a convenient means of aggregating all offending validators for punishment in a higher-level system.

Judgement statements come about naturally as part of the auditing process and are expected to be positive, further affirming the guarantors' assertion that the work-report is valid. In the event of a negative judgment, then all validators audit said work-report and we assume a verdict will be reached. Auditing and guaranteeing are off-chain processes properly described in sections [14](#sec:workpackagesandworkreports){reference-type="ref" reference="sec:workpackagesandworkreports"} and [17](#sec:auditing){reference-type="ref" reference="sec:auditing"}.

A judgment against a report implies that the chain is already reverted to some point prior to the accumulation of said report, usually forking at the block immediately prior to that at which accumulation happened. The specific strategy for chain selection is described fully in section [19](#sec:bestchain){reference-type="ref" reference="sec:bestchain"}. Authoring a block with a non-positive verdict has the effect of cancelling its imminent accumulation, as can be seen in equation [\[eq:removenonpositive\]](#eq:removenonpositive){reference-type="ref" reference="eq:removenonpositive"}.

Registering a verdict also has the effect of placing a permanent record of the event on-chain and allowing any offending keys to be placed on-chain both immediately or in forthcoming blocks, again for permanent record.

Having a persistent on-chain record of misbehavior is helpful in a number of ways. It provides a very simple means of recognizing the circumstances under which action against a validator must be taken by any higher-level validator-selection logic. Should JAM be used for a public network such as *Polkadot*, this would imply the slashing of the offending validator's stake on the staking parachain.

As mentioned, recording reports found to have a high confidence of invalidity is important to ensure that said reports are not allowed to be resubmitted. Conversely, recording reports found to be valid ensures that additional disputes cannot be raised in the future of the chain.

## 10.1 The State

The *disputes* state includes four items, three of which concern verdicts: a good-set ($\goodset$), a bad-set ($\badset$) and a wonky-set ($\wonkyset$) containing the hashes of all work-reports which were respectively judged to be correct, incorrect or that it appears impossible to judge. The fourth item, the punish-set ($\offenders$), is a set of Ed25519 keys representing validators which were found to have misjudged a work-report. $$\label{eq:disputesspec}
  \disputes \equiv \tup{\goodset, \badset, \wonkyset, \offenders}$$

## 10.2 Extrinsic

The disputes extrinsic $\xtdisputes$ is functional grouping of three otherwise independent extrinsics. It comprises *verdicts* $\xtverdicts$, *culprits* $\xtculprits$, and *faults* $\xtfaults$. Verdicts are a compilation of judgments coming from either the active validator set or the previous epoch's validator set, i.e. the Ed25519 keys of $\activeset$ or $\previousset$. Culprits and faults are proofs of the misbehavior of one or more validators, respectively either by guaranteeing a work-report found to be invalid, or by signing a judgment found to be in contradiction to a work-report's validity. Both of these are considered a kind of *offense*. Formally: $$\label{eq:disputesextrinsics}
  \begin{aligned}
    \xtdisputes &\equiv \tuple{\xtverdicts, \xtculprits, \xtfaults} \\
    \where \xtverdicts &\in \sequence[:\Cmaxextrinsicverdicts]{\tuple{
      \hash,
      \ffrac{\thetime}{\Cepochlen} - \N_2,
      \sequence{\tuple{
        \set{\top, \bot},
        \N,
        \edsignaturebase
      }}
    }}\\
    \also \xtculprits &\in \sequence[:\Cmaxextrinsicoffenses]{\tuple{\hash, \edkey, \edsignaturebase}} \\
    \also \xtfaults &\in \sequence[:\Cmaxextrinsicoffenses]{\tuple{\hash, \set{\top,\bot}, \edkey, \edsignaturebase}}
  \end{aligned}$$

The signatures of all judgments must be valid in terms of one of the two allowed validator key-sets, identified by the verdict's second term which must be either the epoch index of the prior state or one less. Each verdict must contain judgments from exactly two-thirds plus one of the identified validators. Formally: $$\begin{gathered}
  K(\xvNepochindex) \equiv \begin{cases}
    \activeset &\when \xvNepochindex = \displaystyle \ffrac{\thetime}{\Cepochlen}\\
    \previousset &\otherwise
  \end{cases}\\
  \begin{aligned}
    \forall \tup{\xvNreporthash, \xvNepochindex, \xvNjudgments} \in \xtverdicts : \bigwedge &\abracegroup{
      &\len{\xvNjudgments} = \floor{\twothirds\len{\mathbf{k}}} + 1 \,,\\
      &\forall \tup{\xvjNvalidity, \xvjNjudgeindex, \xvjNsignature} \in \xvNjudgments :\\
      &\quad \xvjNjudgeindex < \len{\mathbf{k}} \wedge \xvjNsignature \in \edsignature{\mathbf{k}[\xvjNjudgeindex]_\vkNed}{\Xvalidif{v} \concat \xvNreporthash}
    }\\
    &\where \mathbf{k} = K(\xvNepochindex)
  \end{aligned}\\
  \Xvalid \equiv \text{{\small \texttt{\$jam\_valid}}}\,,\ \Xinvalid \equiv \text{{\small \texttt{\$jam\_invalid}}}\end{gathered}$$

Offender signatures must be similarly valid and reference work-reports with judgments and may not report keys which are already in the punish-set: $$\begin{aligned}
  \forall \tup{\xcNreporthash, \xcNoffenderindex, \xcNsignature} &\in \xtculprits : \bigwedge \abracegroup{
    &\xcNreporthash \in \badset' \,,\\
    &\xcNoffenderindex \in \mathbf{k} \,,\\
    &\xcNsignature \in \edsignature{\xcNoffenderindex}{\Xguarantee \concat \xcNreporthash}
  }\\
  \forall \tup{\xfNreporthash, \xfNvalidity, \xfNoffenderindex, \xfNsignature} &\in \xtfaults : \bigwedge \abracegroup{
    &\xfNreporthash \in \badset' \Leftrightarrow \xfNreporthash \not\in \goodset' \Leftrightarrow \xfNvalidity \,,\\
    &\xfNoffenderindex \in \mathbf{k} \,,\\
    &\xfNsignature \in \edsignature{\xfNoffenderindex}{\Xvalidif{v} \concat \xfNreporthash}\\
  }\\
  \nonumber\where \mathbf{k} &= \set{\build{i_\vkNed}{i \in \previousset \cup \activeset}} \setminus \offenders\end{aligned}$$

Verdicts $\xtverdicts$ must be ordered by report hash. Offender signatures $\xtculprits$ and $\xtfaults$ must each be ordered by the validator's Ed25519 key. There may be no duplicate report hashes within the extrinsic, nor amongst any past reported hashes. Formally: $$\begin{aligned}
  &\xtverdicts = \sqorderuniqby{\xvNreporthash}{\tup{\xvNreporthash, \xvNepochindex, \xvNjudgments} \in \xtverdicts}\\
  &\xtculprits = \sqorderuniqby{\xcNoffenderindex}{\tup{\xcNreporthash, \xcNoffenderindex, \xcNsignature} \in \xtculprits} \,,\
  \xtfaults = \sqorderuniqby{\xfNoffenderindex}{\tup{\xfNreporthash, \xfNvalidity, \xfNoffenderindex, \xfNsignature} \in \xtfaults}\!\!\!\!\!\!\\
  &\set{\build{\xvNreporthash}{\tup{\xvNreporthash, \xvNepochindex, \xvNjudgments} \in \xtverdicts}} \disjoint \goodset \cup \badset \cup \wonkyset\end{aligned}$$

The judgments of all verdicts must be ordered by validator index and there may be no duplicates: $$\forall \tup{\xvNreporthash, \xvNepochindex, \xvNjudgments} \in \xtverdicts : \xvNjudgments = \sqorderuniqby{\xvjNjudgeindex}{\tup{\xvjNvalidity, \xvjNjudgeindex, \xvjNsignature} \in \xvNjudgments}$$

We define $\mathbf{v}$ to derive from the sequence of verdicts introduced in the block's extrinsic. For each verdict, $\mathbf{v}$ contains only the report hash and whether the report is good ($\top$), bad ($\bot$) or wonky ($\none$), which is determined from the sum of positive judgments. We require this sum to be either exactly two-thirds-plus-one, zero or one-third of the validator set indicating, respectively, that the report is good, that it's bad, or that it's wonky.[^11] Formally: $$\label{eq:verdicts}
  \begin{aligned}
    \mathbf{v}&\in \sequence{\tup{\hash, \set{\top, \bot, \none}}} \\
    \mathbf{v}&\equiv \sq{\build{
      \tup{\xvNreporthash, V(\xvNepochindex, \xvNjudgments)}
    }{
      \tup{\xvNreporthash, \xvNepochindex, \xvNjudgments} \orderedin \xtverdicts
    }} \\
    V(\xvNepochindex, \xvNjudgments) &\equiv \begin{cases}
      \top &\when t = \floor{\twothirds\len{\mathbf{k}}} + 1 \\
      \bot &\when t = 0 \\
      \none &\when t = \floor{\onethird\len{\mathbf{k}}}
    \end{cases} \\
    \where t &= \sum_{\tup{\xvjNvalidity, \xvjNjudgeindex, \xvjNsignature} \in \xvNjudgments}\!\!\!\! \xvjNvalidity \\
    \also \mathbf{k} &= K(\xvNepochindex)
  \end{aligned}$$

Any verdict containing solely valid judgments implies the same report having at least one valid entry in the faults sequence $\xtfaults$. Formally: $$\begin{aligned}
  \forall \tup{\Nreporthash, \top} \in \mathbf{v}&:
    \exists \tup{\Nreporthash, \dots} \in \xtfaults\end{aligned}$$

We clear any availability assignments for work-reports which we judged as uncertain or invalid: $$\label{eq:removenonpositive}
  \forall c \in \coreindex : \availassignmentspostjudgment\subb{c} = \begin{cases}
    \none &\!\!\!\!\when
      \tup{\blake{(\availassignments\subb{c}_\aaNguarantee)_\gNworkreport}, v} \in \mathbf{v},
      v\in \set{\bot, \none} \\
    \availassignments\subb{c} &\!\!\!\!\otherwise
  \end{cases}\!\!\!\!\!\!\!$$

The state's good-set, bad-set and wonky-set assimilate the hashes of the reports from each verdict. Finally, the punish-set accumulates the keys of any validators who have been found guilty of offending. Formally: $$\begin{aligned}
  \label{eq:goodsetdef}
  \goodset' &\equiv \goodset \cup \set{\build{
      \Nreporthash
    }{
      \tup{\Nreporthash, \top} \in \mathbf{v}
    }} \\
  \label{eq:badsetdef}
  \badset' &\equiv \badset \cup \set{\build{
      \Nreporthash
    }{
      \tup{\Nreporthash, \bot} \in \mathbf{v}
    }} \\
  \label{eq:wonkysetdef}
  \wonkyset' &\equiv \wonkyset \cup \set{\build{
      \Nreporthash
    }{
      \tup{\Nreporthash, \none} \in \mathbf{v}
    }} \\
  \label{eq:offendersdef}
  \begin{split}
    \offenders' &\equiv \offenders \cup \set{\build{
        \Noffenderindex
      }{
        \tup{\Noffenderindex, \dots} \in \xtculprits
      }} \\
    &\phantom{{} \equiv \offenders {}} \cup \set{\build{
        \Noffenderindex
      }{
        \tup{\Noffenderindex, \dots} \in \xtfaults
      }}
  \end{split}\end{aligned}$$

## 10.3 Header {#sec:judgmentmarker}

The offenders markers must contain exactly the keys of all new offenders, respectively. Formally: $$\begin{aligned}
  \H_\Noffendersmark &\equiv
    \sq{\build{\Noffenderindex}{\tup{\Noffenderindex,\dots} \orderedin \xtculprits}}
    \concat
    \sq{\build{\Noffenderindex}{\tup{\Noffenderindex,\dots} \orderedin \xtfaults}}\end{aligned}$$

# 11 Reporting and Assurance {#sec:reporting}

Reporting and assurance are the two on-chain processes we do to allow the results of in-core computation to make their way into the state of service accounts, $\accounts$. A *work-package*, which comprises several *work-items*, is transformed by validators acting as *guarantors* into its corresponding *work-report*, which similarly comprises several *work-digests* and then presented on-chain within the *guarantees* extrinsic. At this point, the work-package is erasure coded into a multitude of segments and each segment distributed to the associated validator who then attests to its availability through an *assurance* placed on-chain. After enough assurances the work-report is considered *available*, and the work-digests transform the state of their associated service by virtue of accumulation, covered in section [12](#sec:accumulation){reference-type="ref" reference="sec:accumulation"}. The report may also be *timed-out*, implying it may be replaced by another report without accumulation.

From the perspective of the work-report, therefore, the guarantee happens first and the assurance afterwards. However, from the perspective of a block's state-transition, the assurances are best processed first since each core may only have one *availability assignment* (a guaranteed work-report pending availability). Thus, we will first cover the transition arising from processing the availability assurances followed by the work-report guarantees. This synchroneity can be seen formally through the requirement of an intermediate state $\availassignmentspostassurances$, utilized later in equation [\[eq:reportcoresareunused\]](#eq:reportcoresareunused){reference-type="ref" reference="eq:reportcoresareunused"}.

## 11.1 State

The state of the reporting and availability portion of the protocol is largely contained within $\availassignments$, which tracks each core's *availability assignment*, if any. An availability assignment is a work-report guarantee which has been reported but is not yet known to be available to a super-majority of validators, together with the time at which it was reported. Formally: $$\label{eq:reportingstate}
  \availassignments \in \sequence[\Ccorecount]{
    \optional{\tuple{
      \isa{\aaNguarantee}{\guarantee} ,\,
      \isa{\aaNtimestamp}{\timeslot}
    }}
  }$$

As usual, intermediate and posterior values ($\availassignmentspostjudgment$, $\availassignmentspostassurances$, $\availassignmentspostguarantees$) are held under the same constraints as the prior value.

A work-report guarantee, of the set $\guarantee$, consists of a work-report together with signatures from guarantors attesting to its correctness. $\guarantee$ is formally defined and guarantees discussed further in section [11.4](#sec:workreportguarantees){reference-type="ref" reference="sec:workreportguarantees"}. For now, we concern ourselves with the work-reports that guarantees attest to.

### 11.1.1 Work Report {#sec:workreport}

A work-report, of the set $\workreport$, is defined as a tuple of the work-package specification, $\wrNavspec$; the refinement context, $\wrNcontext$; the core-index (i.e. on which the work is done), $\wrNcore$; as well as the authorizer hash $\wrNauthorizer$; the gas consumed during the Is-Authorized invocation, $\wrNauthgasused$; the trace $\wrNauthtrace$; a segment-root lookup dictionary $\wrNsrlookup$; and finally the work-digests $\wrNdigests$ which comprise the results of the evaluation of each of the items in the package together with some associated data. Formally: $$\label{eq:workreport}
  \workreport \equiv \tuple{
    \begin{aligned}
      &\isa{\wrNavspec}{\avspec},\
      \isa{\wrNcontext}{\workcontext},\
      \isa{\wrNcore}{\coreindex},\
      \isa{\wrNauthorizer}{\hash},\
      \isa{\wrNauthgasused}{\gas},\\
      &\isa{\wrNauthtrace}{\blob},\
      \isa{\wrNsrlookup}{\dictionary{\hash}{\hash}},\
      \isa{\wrNdigests}{\sequence[1:\Cmaxpackageitems]{\workdigest}}
    \end{aligned}
  }$$

We limit the sum of the number of items in the segment-root lookup dictionary and the number of prerequisites to $\Cmaxreportdeps = 8$: $$\label{eq:limitreportdeps}
  \forall \wrX \in \workreport : \len{\wrX_\wrNsrlookup} + \len{(\wrX_\wrNcontext)_\wcNprerequisites} \le \Cmaxreportdeps$$

### 11.1.2 Refinement Context

A *refinement context*, denoted by the set $\workcontext$, describes the context of the chain at the point that the report's corresponding work-package was evaluated. It identifies two historical blocks, the *anchor*, header hash $\wcNanchorhash$, timeslot $\wcNanchortime$, posterior state-root $\wcNanchorpoststate$ and accumulation output log super-peak $\wcNanchoraccoutlog$; and the *lookup-anchor*, header hash $\wcNlookupanchorhash$, timeslot $\wcNlookupanchortime$ and posterior state-root $\wcNlookupanchorpoststate$. Finally, it identifies the hash of any prerequisite work-packages $\wcNprerequisites$. Formally: $$\label{eq:workcontext}
  \workcontext \equiv \tuple{\,\begin{alignedat}{5}
    \isa{\wcNanchorhash&}{\hash}\,,\;
    \isa{&\wcNanchortime&}{\timeslot}\,,\;
    \isa{&\wcNanchorpoststate&}{\hash}\,,\;
    \isa{&\wcNanchoraccoutlog&}{\hash}\,,\;\\
    \isa{\wcNlookupanchorhash&}{\hash}\,,\;
    \isa{&\wcNlookupanchortime&}{\timeslot}\,,\;
    \isa{&\wcNlookupanchorpoststate&}{\hash}\,,\;
    \isa{&\wcNprerequisites&}{\protoset{\hash}}
  \end{alignedat}}$$

### 11.1.3 Availability

We define the set of *availability specifications*, $\avspec$, as the tuple of the work-package's hash $\asNpackagehash$, an auditable work bundle length $\asNbundlelen$ (see section [14.4.1](#sec:availabiltyspecifier){reference-type="ref" reference="sec:availabiltyspecifier"} for more clarity on what this is), together with an erasure-root $\asNerasureroot$, the total number of erasure-coded chunks $\asNerasureshards$, a segment-root $\asNsegroot$ and segment-count $\asNsegcount$. Work-reports include this availability specification in order to ensure the original work-package is able to be correctly reconstructed and the purported ramifications audited. Formally: $$\begin{aligned}
  \label{eq:avspec}
  \avspec &\equiv \tuple{
    \isa{\asNpackagehash}{\hash}\,,\;
    \isa{\asNbundlelen}{\bloblength}\,,\;
    \isa{\asNerasureroot}{\hash}\,,\;
    \isa{\asNerasureshards}{\valcount}\,,\;
    \isa{\asNsegroot}{\hash}\,,\;
    \isa{\asNsegcount}{\N}
  }\end{aligned}$$

The *erasure-root* ($\asNerasureroot$) is the root of a binary Merkle tree whose leaves are the $\asNerasureshards$ chunks produced by erasure-coding the work-package bundle and exported segments. As one chunk is distributed to each assurer, the number of chunks must equal the size of the assuring validator set. The erasure-root functions as a commitment to all data required for the auditing of the report and for use by later work-packages should they need to retrieve any data yielded. It is thus used by assurers to verify the correctness of data they have been sent by guarantors, and it is later verified as correct by auditors. It is discussed fully in section [14](#sec:workpackagesandworkreports){reference-type="ref" reference="sec:workpackagesandworkreports"}.

The *segment-root* ($\asNsegroot$) is the root of a constant-depth, left-biased and zero-hash-padded binary Merkle tree committing to the hashes of each of the exported segments of each work-item. These are used by guarantors to verify the correctness of any reconstructed segments they are called upon to import for evaluation of some later work-package. It is also discussed in section [14](#sec:workpackagesandworkreports){reference-type="ref" reference="sec:workpackagesandworkreports"}.

### 11.1.4 Work Digest

We finally come to define a *work-digest*, $\workdigest$, which is the data conduit by which services' states may be altered through the computation done within a work-package. $$\label{eq:workdigest}
  \workdigest \equiv \tuple{
    \begin{alignedat}{9}
      \isa{\wdNserviceindex&}{\serviceid}\,,\;
      \isa{&\wdNcodehash&}{\hash}\,,\;
      \isa{&\wdNpayloadhash&}{\hash}\,,\;
      \isa{&\wdNgaslimit&}{\gas}\,,\;
      \isa{&\wdNresult&}{\blob \cup \workerror}\,,\;\\
      \isa{\wdNgasused&}{\gas}\,,\;
      \isa{&\wdNimportcount&}{\N}\,,\;
      \isa{&\wdNxtcount&}{\N}\,,\;
      \isa{&\wdNxtsize&}{\N}\,,\;
      \isa{&\wdNexportcount&}{\N}
    \end{alignedat}
  }$$

Work-digests are a tuple comprising several items. Firstly $\wdNserviceindex$, the index of the service whose state is to be altered and thus whose refine code was already executed. We include the hash of the code of the service at the time of being reported $\wdNcodehash$, which must be accurately predicted within the work-report according to equation [\[eq:reportcodesarecorrect\]](#eq:reportcodesarecorrect){reference-type="ref" reference="eq:reportcodesarecorrect"}.

Next, the hash of the payload ($\wdNpayloadhash$) within the work item which was executed in the refine stage to give this result. This has no immediate relevance, but is something provided to the accumulation logic of the service. We follow with the gas limit $\wdNgaslimit$ for executing this item's accumulate.

There is the work *result*, the output blob or error of the execution of the code, $\wdNresult$, which may be either an octet sequence in case it was successful, or a member of the set $\workerror$, if not. This latter set is defined as the set of possible errors, formally: $$\label{eq:workerror}
  \workerror \in \set{ \oog, \panic, \badexports, \oversize, \token{BAD}, \token{BIG} }$$

The first two are special values concerning execution of the virtual machine, $\oog$ denoting an out-of-gas error and $\panic$ denoting an unexpected program termination. Of the remaining four, the first indicates that the number of exports made was invalidly reported, the second that the size of the digest (refinement output) would cross the acceptable limit, the third indicates that the service's code was not available for lookup in state at the posterior state of the lookup-anchor block. The fourth indicates that the code was available but was beyond the maximum size allowed $\Cmaxservicecodesize$.

Finally, we have five fields describing the level of activity which this workload imposed on the core in bringing the result to bear. We include $\wdNgasused$ the actual amount of gas used during refinement; $\wdNimportcount$ and $\wdNexportcount$ the number of segments imported from, and exported into, the D$^3$L respectively; and $\wdNxtcount$ and $\wdNxtsize$ the number of, and total size in octets of, the extrinsics used in computing the workload. See section [14](#sec:workpackagesandworkreports){reference-type="ref" reference="sec:workpackagesandworkreports"} for more information on the meaning of these values.

In order to ensure fair use of a block's extrinsic space, work-reports are limited in the maximum total size of the successful refinement output blobs together with the authorizer trace, effectively limiting their overall size: $$\begin{aligned}
  \label{eq:limitworkreportsize}
  \forall \wrX \in \workreport &:
    \len{\wrX_\wrNauthtrace} + \sum\limits_{i=0}^{i<\len{\wrX_\wrNdigests}} L(\wrX_\wrNdigests\subb{i}_\wdNresult) \le \Cmaxreportvarsize \\
  L(\wdNresult \in \blob \cup \workerror) &\equiv \begin{cases}
    \len{\wdNresult} &\when \wdNresult \in \blob \\
    0 &\otherwise
  \end{cases} \\
  \Cmaxreportvarsize &\equiv 48\cdot2^{10}\end{aligned}$$

## 11.2 Package Availability Assurances

We first define $\availassignmentspostassurances$, the intermediate state to be utilized next in section [11.4](#sec:workreportguarantees){reference-type="ref" reference="sec:workreportguarantees"}, as well as $\justbecameavailable$, the set of available work-reports, which we will utilize later in section [12](#sec:accumulation){reference-type="ref" reference="sec:accumulation"}. Both require the integration of information from the assurances extrinsic $\xtassurances$.

### 11.2.1 The Assurances Extrinsic

The assurances extrinsic is a sequence of *assurance* values, at most one per validator. Each assurance is a sequence of binary values (i.e. a bitstring), one per core, together with a signature and the index of the validator who is assuring. A value of $1$ (or $\top$, if interpreted as a Boolean) at any given index implies that the validator assures they are contributing to its availability.[^12] Formally: $$\begin{aligned}
  \label{eq:xtassurances}
  \xtassurances \in \sequence{\tuple{
    \isa{\xaNavailabilities}{\bitstring[\Ccorecount]},\,
    \isa{\xaNassurer}{\Nmax{\len{\activeset}}},\,
    \isa{\xaNsignature}{\edsignaturebase}
  }}\end{aligned}$$

The assurances must be ordered by validator index, with no duplicate indices: $$\xtassurances = \sqorderuniqby{a_\xaNassurer}{a \in \xtassurances}$$

The signature must be one whose public key is that of the validator assuring and whose message is the serialization of the parent hash $\H_\Nparent$ and the aforementioned bitstring: $$\begin{aligned}
  \label{eq:assurancesig}
  &\forall a \in \xtassurances : a_\xaNsignature \in \edsignature{\activeset\subb{a_\xaNassurer}_\vkNed}{\Xavailable \concat \blake{\encode{\H_\Nparent, a_\xaNavailabilities}}} \\
  &\Xavailable \equiv \token{\$jam\_available}\end{aligned}$$

A bit may only be set if the corresponding core has an availability assignment: $$\forall a \in \xtassurances, \cX \in \coreindex :
  \quad a_\xaNavailabilities\subb{\cX} \Rightarrow \availassignmentspostjudgment\subb{\cX} \ne \none$$

### 11.2.2 Available Reports

A work-report is said to become *available* if and only if there are a clear  super-majority of validators who have marked its core as set within the block's assurance extrinsic. Formally, we define the sequence of newly available work-reports $\justbecameavailable$ as: $$\begin{aligned}
  \label{eq:availableworkreports}
  \justbecameavailable &\equiv \sq{\build{
      (\availassignmentspostjudgment\subb{\cX}_\aaNguarantee)_\gNworkreport
    }{
      \cX \orderedin \coreindex,\;
      \sum_{a \in \xtassurances}\!a_\xaNavailabilities\subb{\cX}\,>\,\twothirds\,\len{\activeset}
    }}\end{aligned}$$

This value is utilized in the definition of both $\accountspost$ and $\availassignmentspostassurances$ which we will define presently as equivalent to $\availassignmentspostjudgment$ except for the removal of items which are either now available or have timed out: $$\label{eq:availassignmentspostassurancesdef}
  \begin{aligned}
    \forall \cX \in \coreindex: \availassignmentspostassurances\subb{\cX} \equiv {} &\begin{cases}
      \none &\when p = \none \vee (p_\aaNguarantee)_\gNworkreport \in \justbecameavailable \vee {} \\
      &\phantom{\when} \H_\Ntimeslot \ge p_\aaNtimestamp + \Cassurancetimeoutperiod \vee \len{\activeset} \ne \len{\activeset'} \\
      p &\otherwise
    \end{cases} \\
    &\where p = \availassignmentspostjudgment\subb{\cX}
  \end{aligned}$$

Note that all items are cleared when the size of the active validator key set $\activeset$ changes. Items cleared in this way can be viewed as having timed out early.

## 11.3 Guarantor Assignments {#sec:coresandvalidators}

As discussed in section [4.9](#sec:coremodelandservices){reference-type="ref" reference="sec:coremodelandservices"}, the amount of in-core computation that is possible scales with the number of validator nodes. Concretely, while there are a fixed number of cores $\Ccorecount = 341$, only the first $\nicefrac{\len{\activeset'}}{3}$ are *active* and capable of processing work-packages.

Every block, each active core has three validators uniquely assigned to guarantee work-reports for it. The core index assigned to each of the validators, as well as the validators' keys are denoted by $\guarantorassignments$: $$\guarantorassignments \in \tuple{\sequence[\len{\activeset'}]{\coreindex}, \sequence[\len{\activeset'}]{\valkey}}$$

We determine the core to which any given validator is assigned through a shuffle using epochal entropy and a periodic rotation to help guard the security and liveness of the network. We use $\entropy_2$ for the epochal entropy rather than $\entropy_1$ to avoid the possibility of fork-magnification where uncertainty about chain state at the end of an epoch could give rise to two established forks before it naturally resolves.

We define the rotation function $R$, the permute function $P$ and finally the guarantor assignments $\guarantorassignments$ as follows: $$\begin{aligned}
  R(\mathbf{c}, n) &\equiv \sq{\build{(x + n) \bmod \frac{\len{\mathbf{c}}}{3}}{x \orderedin \mathbf{c}}}\\
  P(v, e, t) &\equiv R\left(
    \fyshuffle{\sq{\build{\ffrac{i}{3}}{i \orderedin \Nmax{v}}}, e},
    \ffrac{t \bmod \Cepochlen}{\Crotationperiod}
  \right)\\
  \guarantorassignments &\equiv \tup{P(\len{\activeset'}, \entropy'_2, \thetime'), \Phi(\activeset')}\end{aligned}$$

We also define $\guarantorassignmentsunderlastrotation$, which is equivalent to the value $\guarantorassignments$ as it would have been under the previous rotation: $$\label{eq:priorassignments}
  \begin{aligned}
    \using \tup{\mathbf{k}, e} &= \begin{cases}
      \tup{\activeset', \entropy'_2} &\when \displaystyle\ffrac{\thetime' - \Crotationperiod}{\Cepochlen} = \ffrac{\thetime'}{\Cepochlen}\\
      \tup{\previousset', \entropy'_3} &\otherwise
    \end{cases} \\
    \guarantorassignmentsunderlastrotation &\equiv \tup{
      P(\len{\mathbf{k}}, e, \thetime' - \Crotationperiod),
      \Phi(\mathbf{k})
    }
  \end{aligned}$$

## 11.4 Work Report Guarantees {#sec:workreportguarantees}

We begin by defining $\guarantee$, the set of *guarantees*. A guarantee is a tuple of a *work-report* $\gNworkreport$, a credential $\gNcredential$ and its corresponding timeslot $\gNtimeslot$. The credential is a sequence of two or three tuples of a unique validator index and a signature. Formally: $$\label{eq:guarantee}
  \guarantee \equiv \tuple{
    \isa{\gNworkreport}{\workreport},\,
    \isa{\gNtimeslot}{\timeslot},\,
    \isa{\gNcredential}{\sequence[2:3]{\tuple{\N, \edsignaturebase}}}
  }$$

We continue by defining the guarantees extrinsic, $\xtguarantees$, a series of guarantees. The core index of each guarantee in $\xtguarantees$ must be unique and guarantees must be in ascending order of this. Formally: $$\begin{aligned}
  \xtguarantees &\in \sequence[:\Ccorecount]{\guarantee} \label{eq:guaranteesextrinsic} \\
  \xtguarantees &= \sqorderuniqby{(\gX_\gNworkreport)_\wrNcore}{\gX \in \xtguarantees}\end{aligned}$$

Credentials must be ordered by their validator index: $$\begin{aligned}
  \forall g &\in \xtguarantees : g_\gNcredential = \sqorderuniqby{v}{\tup{v, s} \in g_\gNcredential}\end{aligned}$$

The signature must be one whose public key is that of the validator identified in the credential, and whose message is the serialization of the hash of the work-report. The signing validators must have been assigned to the core in the given timeslot $\gNtimeslot$, which must either be in the same rotation as this block's timeslot or in the previous rotation. Use of an inactive core is not permitted even if a timeslot in the previous rotation is used and the core was active then. Formally: $$\begin{gathered}
  \label{eq:guarantorsig}
  \begin{aligned}
    &\begin{aligned}
      \forall \tup{\gNworkreport, \gNtimeslot, \gNcredential} &\in \xtguarantees,\\
      \forall \tup{v, s} &\in \gNcredential
    \end{aligned} : \abracegroup[\,]{
      &v < \len{\mathbf{k}} \wedge \mathbf{c}\sub{v} = \gNworkreport_\wrNcore < \frac{\len{\activeset'}}{3}\\
      &s \in \edsignature{(\mathbf{k}\sub{v})_\vkNed}{\Xguarantee\concat\blake{\gNworkreport}}\\
      &\Crotationperiod(\floor{\nicefrac{\thetime'}{\Crotationperiod}} - 1) \le \gNtimeslot \le \thetime'
    }\\
    &k \in \reporters \Leftrightarrow \exists \tup{\gNworkreport, \gNtimeslot, \gNcredential} \in \xtguarantees, \exists \tup{v, s} \in \gNcredential: k = (\mathbf{k}\sub{v})_\vkNed\\
    &\quad\where \tup{\mathbf{c}, \mathbf{k}} = \begin{cases}
      \guarantorassignments &\when \displaystyle \ffrac{\thetime'}{\Crotationperiod} = \ffrac{t}{\Crotationperiod} \\
      \guarantorassignmentsunderlastrotation &\otherwise
    \end{cases}
  \end{aligned}\\
  \Xguarantee \equiv \token{\$jam\_guarantee}\end{gathered}$$

We note that the Ed25519 key of each validator whose signature is in a credential is placed in the *reporters* set $\reporters$. This is utilized by the validator activity statistics bookkeeping system section [13](#sec:bookkeeping){reference-type="ref" reference="sec:bookkeeping"}.

We denote $\incomingreports$ to be the set of work-reports in the present extrinsic $\theextrinsic$: $$\begin{aligned}
\label{eq:incomingworkreports}
  \using\incomingreports = \set{ \build { \gX_\gNworkreport }{ \gX \in \xtguarantees } }\end{aligned}$$

The total number of erasure-coded chunks for each report must match the number of active validators: $$\forall \wrX \in \incomingreports : (\wrX_\wrNavspec)_\asNerasureshards = \len{\activeset'}$$

No guarantees may be placed on cores which already have availability assignments. A guarantee is valid only if the report's authorizer hash is present in the authorizer pool of the core on which the work is reported. Formally: $$\label{eq:reportcoresareunused}
  \forall \wrX \in \incomingreports :
    \availassignmentspostassurances\subb{\wrX_\wrNcore} = \none \wedge \wrX_\wrNauthorizer \in \authpool\subb{\wrX_\wrNcore}$$

We require that the gas allotted for accumulation of each work-digest in each work-report respects its service's minimum gas requirements. We also require that all work-reports' total allotted accumulation gas is no greater than the overall gas limit $\Creportaccgas$: $$\forall \wrX \in \incomingreports:
    \sum_{\wdX \orderedin \wrX_\wrNdigests}\!(\wdX_\wdNgaslimit) \le \Creportaccgas \ \wedge \
    \forall \wdX \in \wrX_\wrNdigests: \wdX_\wdNgaslimit \ge \accounts\subb{\wdX_\wdNserviceindex}_\saNminaccgas$$

Work-packages are not available on-chain, so consistency between a work-report and its work-package cannot be verified by on-chain logic. Such verification is instead the responsibility of the auditing process discussed in section [17](#sec:auditing){reference-type="ref" reference="sec:auditing"}. Here, we require only that the values given in each work-report are within the limits applied to every work-package (see equations [\[eq:limitworkpackagebandwidth\]](#eq:limitworkpackagebandwidth){reference-type="ref" reference="eq:limitworkpackagebandwidth"}, [\[eq:checkextractsize\]](#eq:checkextractsize){reference-type="ref" reference="eq:checkextractsize"}, [\[eq:maxbundlesize\]](#eq:maxbundlesize){reference-type="ref" reference="eq:maxbundlesize"}, [\[eq:wplimits\]](#eq:wplimits){reference-type="ref" reference="eq:wplimits"} and [\[eq:isauthinvocation\]](#eq:isauthinvocation){reference-type="ref" reference="eq:isauthinvocation"}). Additionally, each work-item exports exactly its declared number of segments, so the segment-count of the availability specification must equal the total export count of the work-digests (see equation [\[eq:computereport\]](#eq:computereport){reference-type="ref" reference="eq:computereport"} and section [14.4.1](#sec:availabiltyspecifier){reference-type="ref" reference="sec:availabiltyspecifier"}). Note that the input data limit ($\Cmaxinputsize$) inequality here is less strict than in equation [\[eq:checkextractsize\]](#eq:checkextractsize){reference-type="ref" reference="eq:checkextractsize"} as only the number of imports and the extrinsic sizes are included in work-reports. $$\label{eq:reportrefineload}
  \forall \wrX \in \incomingreports: \bigwedge \abracegroup{
    \sum_{\wdX \orderedin \wrX_\wrNdigests}\!(\wdX_\wdNgasused) &\le \Cpackagerefgas \\
    \sum_{\wdX \orderedin \wrX_\wrNdigests}\!(\wdX_\wdNimportcount) &\le \Cmaxpackageimports \\
    (\wrX_\wrNavspec)_\asNsegcount = \sum_{\wdX \orderedin \wrX_\wrNdigests}\!(\wdX_\wdNexportcount) &\le \Cmaxpackageexports \\
    \sum_{\wdX \orderedin \wrX_\wrNdigests}\!(\wdX_\wdNxtcount) &\le \Cmaxpackagexts \\
    \sum_{\wdX \orderedin \wrX_\wrNdigests}\!(\wdX_\wdNxtsize + \wdX_\wdNimportcount \cdot \Csegmentfootprint) &\le \Cmaxinputsize \\
    (\wrX_\wrNavspec)_\asNbundlelen &\le \Cmaxbundlesize \\
    \wrX_\wrNauthgasused &\le \Cpackageauthgas
  }$$

### 11.4.1 Contextual Validity of Reports {#sec:contextualvalidity}

For convenience, we define two equivalences $\mathbf{x}$ and $\mathbf{p}$ to be, respectively, the set of all contexts and work-package hashes within the extrinsic: $$\using \mathbf{x}\equiv \set{ \build { \wrX_\wrNcontext }{ \wrX \in \incomingreports } }\ ,\quad
    \mathbf{p}\equiv \set{ \build { (\wrX_\wrNavspec)_\asNpackagehash }{ \wrX \in \incomingreports } }$$

There must be no duplicate work-package hashes (i.e. two work-reports of the same package). Therefore, we require the cardinality of $\mathbf{p}$ to be the length of the work-report sequence $\incomingreports$: $$\len{\mathbf{p}} = \len{\incomingreports}$$

We require that the anchor block be within the last $\Crecenthistorylen$ blocks and that its details be correct by ensuring that it appears within our most recent blocks $\recenthistorypostparentstaterootupdate$: $$\begin{aligned}
  \forall x \in \mathbf{x}: \exists y \in \recenthistorypostparentstaterootupdate : x_\wcNanchorhash = y_\rhNheaderhash \wedge x_\wcNanchorpoststate = y_\rhNstateroot \wedge x_\wcNanchoraccoutlog = y_\rhNaccoutlogsuperpeak \wedge x_\wcNanchortime = y_\rhNtimeslot \!\!\!\!\!\!\end{aligned}$$

We require that each lookup-anchor block be within the last $\Cmaxlookupanchorage$ timeslots: $$\begin{aligned}
  \label{eq:limitlookupanchorage}
  \forall x \in \mathbf{x}:\ x_\wcNlookupanchortime \ge \H_\Ntimeslot - \Cmaxlookupanchorage\end{aligned}$$

We also require that we have a record of it; this is one of the few conditions which cannot be checked purely with on-chain state and must be checked by virtue of retaining the series of the last $\Cmaxlookupanchorage$ headers as the ancestor set $\ancestors$. Since it is determined through the header chain, it is still deterministic and calculable. Formally: $$\forall x \in \mathbf{x}: \exists h, h' \in \ancestors : \bigwedge \abracegroup{
    h_\Ntimeslot &= x_\wcNlookupanchortime \\
    \blake{h} &= x_\wcNlookupanchorhash \\
    h'_\Nparent &= \blake{h} \\
    h'_\Npriorstateroot &= x_\wcNlookupanchorpoststate
  }$$

We require that the work-package of the report not be the work-package of some other report made in the past. We ensure that the work-package not appear anywhere within our pipeline. Formally: $$\begin{aligned}
  &\using \mathbf{q} = \set{\build{
      (\wrX_\wrNavspec)_\asNpackagehash
    }{
      \tup{\wrX, \mathbf{d}} \in \concatall{\ready}
    }} \\
  &\using \mathbf{a} = \set{\build{
      (((\aaX_\aaNguarantee)_\gNworkreport)_\wrNavspec)_\asNpackagehash
    }{
      \aaX \in \availassignments, \aaX \ne \none
    }} \\
  &\forall p \in \mathbf{p},
    p \not\in \bigcup_{x \in \recenthistory}\keys{x_\rhNreportedpackagehashes}
      \cup
      \bigcup_{x \in \accumulated}x
      \cup \mathbf{q}
      \cup \mathbf{a}\end{aligned}$$

We require that the prerequisite work-packages, if present, and any work-packages mentioned in the segment-root lookup, be either in the extrinsic or in our recent history. $$\begin{aligned}
  &\begin{aligned}
    &\forall \wrX \in \incomingreports,
    \forall p \in (\wrX_\wrNcontext)_\wcNprerequisites \cup
      \keys{\wrX_\wrNsrlookup} :\\
    &\quad p \in \mathbf{p}\cup \set{
      \build{x}{x \in \keys{b_\rhNreportedpackagehashes},\, b \in \recenthistory}}
  \end{aligned}\end{aligned}$$

We require that any segment roots mentioned in the segment-root lookup be verified as correct based on our recent work-package history and the present block: $$\begin{aligned}
  &\using \mathbf{p}= \set{ \build {
    \kv{
      ((g_\gNworkreport)_\wrNavspec)_\asNpackagehash
    }{
      ((g_\gNworkreport)_\wrNavspec)_\asNsegroot
    }
  }{
    g \in \xtguarantees
  } } \\
  &\forall \wrX \in \incomingreports: \wrX_\wrNsrlookup \subseteq \mathbf{p}\cup \bigcup_{b \in \recenthistory} b_\rhNreportedpackagehashes\end{aligned}$$

(Note that these checks leave open the possibility of accepting work-reports in apparent dependency loops. We do not consider this a problem: the pre-accumulation stage effectively guarantees that accumulation never happens in these cases and the reports are simply ignored.)

Finally, we require that all work-digests within the extrinsic predicted the correct code hash for their corresponding service: $$\begin{aligned}
\label{eq:reportcodesarecorrect}
  \forall \wrX \in \incomingreports, \forall \wdX \in \wrX_\wrNdigests : \wdX_\wdNcodehash = \accounts\subb{\wdX_\wdNserviceindex}_\saNcodehash\end{aligned}$$

## 11.5 Transitioning for Reports

We define $\availassignmentspostguarantees$ as being equivalent to $\availassignmentspostassurances$, except where the extrinsic replaced an entry. In the case an entry is replaced, the new value includes the present time $\thetime'$ so that it can be cleared if it is not made available quickly enough (see equation [\[eq:availassignmentspostassurancesdef\]](#eq:availassignmentspostassurancesdef){reference-type="ref" reference="eq:availassignmentspostassurancesdef"}). $$\forall \cX \in \coreindex : \availassignmentspostguarantees\subb{\cX} \equiv \begin{cases}
      \tup{\aaNguarantee,\,\is{\aaNtimestamp}{\thetime'}} &\when \exists \aaNguarantee \in \xtguarantees, (\aaNguarantee_\gNworkreport)_\wrNcore = \cX \\
      \availassignmentspostassurances\subb{\cX} &\otherwise
    \end{cases}$$

It is worth noting that $\availassignmentspostguarantees\subb{\cX}$ is always $\none$ for $\cX \ge \nicefrac{\len{\activeset'}}{3}$; this in particular ensures that we will never have more reports to audit than can safely be managed with the number of active validators.

This concludes the section on reporting and assurance. We now have a complete definition of $\availassignmentspostguarantees$ together with $\justbecameavailable$ to be utilized in section [12](#sec:accumulation){reference-type="ref" reference="sec:accumulation"}, describing the portion of the state transition happening once a work-report is guaranteed and made available.

# 12 Accumulation {#sec:accumulation}

Accumulation may be defined as some function whose arguments are $\justbecameavailable$ and $\accounts$ together with selected portions of (at times partially transitioned) state and which yields the posterior service state $\accountspostpreimage$ together with additional state elements $\stagingset'$, $\authqueue'$ and $\privileges'$.

The proposition of accumulation is in fact quite simple: we merely wish to execute the *Accumulate* logic of the service code of each of the services which has at least one work-digest, passing to it relevant data from said digests together with useful contextual information. However, there are three main complications. Firstly, we must define the execution environment of this logic and in particular the host functions available to it. Secondly, we must define the amount of gas to be allowed for each service's execution. Finally, we must determine the nature of transfers within Accumulate.

## 12.1 History and Queuing

Accumulation of a work-report is deferred in the case that it has a not-yet-fulfilled dependency and is cancelled entirely in the case of an invalid dependency. Dependencies are specified as work-package hashes and in order to know which work-packages have been accumulated already, we maintain a history of what has been accumulated. This history, $\accumulated$, is sufficiently large for an epoch worth of work-reports. Formally: $$\begin{aligned}
  \label{eq:accumulatedspec}
  \accumulated &\in \sequence[\Cepochlen]{\protoset{\hash}} \\
  \accumulatedcup &\equiv \bigcup_{x \in \accumulated}(x)\end{aligned}$$

We also maintain knowledge of ready (i.e. available and/or audited) but not-yet-accumulated work-reports in the state item $\ready$. Each of these were made available at most one epoch ago but have or had unfulfilled dependencies. Alongside the work-report itself, we retain its unaccumulated dependencies, a set of work-package hashes. Formally: $$\begin{aligned}
  \label{eq:readyspec}
  \ready &\in \sequence[\Cepochlen]{\sequence{\tuple{\workreport, \protoset{\hash}}}}\end{aligned}$$

The newly available work-reports, $\justbecameavailable$, are partitioned into two sequences based on the condition of having zero prerequisite work-reports. Those meeting the condition, $\justbecameavailable^!$, are accumulated immediately. Those not, $\justbecameavailable^Q$, are for queued execution. Formally: $$\begin{aligned}
  \justbecameavailable^! &\equiv \sq{\build{r}{r \orderedin \justbecameavailable, \len{(r_\wrNcontext)_\wcNprerequisites} = 0 \wedge r_\wrNsrlookup = \emset}} \\
  \justbecameavailable^Q &\equiv E(\sq{
    D(r) \mid
    r \orderedin \justbecameavailable,
    \len{(r_\wrNcontext)_\wcNprerequisites} > 0 \vee r_\wrNsrlookup \ne \emset
  }, \accumulatedcup)\!\!\!\!\\
  D(r) &\equiv (r, (r_\wrNcontext)_\wcNprerequisites \cup \keys{r_\wrNsrlookup})\end{aligned}$$

We define the queue-editing function $E$, which is essentially a mutator function for items such as those of $\ready$, parameterized by sets of now-accumulated work-package hashes (those in $\accumulated$). It is used to update queues of work-reports when some of them are accumulated. Functionally, it removes all entries whose work-report's hash is in the set provided as a parameter, and removes any dependencies which appear in said set. Formally: $$E\colon\abracegroup{
      &\tuple{\sequence{\tuple{\workreport, \protoset{\hash}}}, \protoset{\hash}} \to \sequence{\tuple{\workreport, \protoset{\hash}}} \\
    &\tup{\mathbf{r}, \mathbf{x}} \mapsto \sq{\build{
      \tup{r, \mathbf{d} \setminus \mathbf{x}}
    }{
      \begin{aligned}
        &\tup{r, \mathbf{d}} \orderedin \mathbf{r} ,\\
        &(r_\wrNavspec)_\asNpackagehash \not\in \mathbf{x}
      \end{aligned}
    }}
  }$$

We further define the accumulation priority queue function $Q$, which provides the sequence of work-reports which are able to be accumulated given a set of not-yet-accumulated work-reports and their dependencies. $$Q\colon\abracegroup{
    &\sequence{\tuple{\workreport, \protoset{\hash}}} \to \workreports \\
    &\mathbf{r} \mapsto \begin{cases}
      \sq{} &\when \mathbf{g} = \sq{} \\
      \mathbf{g} \concat Q(E(\mathbf{r}, P(\mathbf{g})))\!\!\!\! &\otherwise \\
      \multicolumn{2}{l}{\,\where \mathbf{g} = \sq{\build{r}{\tup{r, \emset} \orderedin \mathbf{r}}}}
    \end{cases}
  }$$

Finally, we define the mapping function $P$ which extracts the corresponding work-package hashes from a set of work-reports: $$P\colon\abracegroup{
    \protoset{\workreport} &\to \protoset{\hash}\\
    \mathbf{r} &\mapsto \set{
      \build{(r_\wrNavspec)_\asNpackagehash}{r \in \mathbf{r}}
    }
  }$$

We may now define the sequence of accumulatable work-reports in this block as $\justbecameavailable^*$: $$\begin{aligned}
  \using m &= \H_\Ntimeslot \bmod \Cepochlen\\
  \justbecameavailable^* &\equiv \justbecameavailable^! \concat Q(\mathbf{q}) \\
  \quad\where \mathbf{q} &= E(\concatall{\ready\interval{m}{}} \concat \concatall{\ready\interval{}{m}} \concat \justbecameavailable^Q, P(\justbecameavailable^!))\end{aligned}$$

## 12.2 Execution {#sec:accumulationexecution}

We work with a limited amount of gas per block and therefore may not be able to process all items in $\justbecameavailable^*$ in a single block. There are two slightly antagonistic factors allowing us to optimize the amount of work-items, and thus work-reports, accumulated in a single block:

Firstly, while we have a well-known gas-limit for each work-item to be accumulated, accumulation may still result in a lower amount of gas used. Only after a work-item is accumulated can it be known if it uses less gas than the advertised limit. This implies a sequential execution pattern.

Secondly, since [pvm]{.smallcaps} setup cannot be expected to be zero-cost, we wish to amortize this cost over as many work-items as possible. This can be done by aggregating work-items associated with the same service into the same [pvm]{.smallcaps} invocation. This implies a non-sequential execution pattern.

We resolve this by defining a function $\accseq$ which accumulates work-reports sequentially, and which itself utilizes a function $\accpar$ which accumulates work-reports in a non-sequential, service-aggregated manner. In all but the first invocation of $\accseq$, we also integrate the effects of any *deferred-transfers* implied by the previous round of accumulation, thus the accumulation function must accept both the information contained in work-digests and that of deferred-transfers.

Rather than passing whole work-digests into accumulate, we extract the salient information from them and combine with information implied by their work-reports. We call this kind of combined value an *operand tuple*, $\operandtuple$. Likewise, we denote the set characterizing a *deferred transfer* as $\defxfer$, noting that a transfer includes a memo component $\dxNmemo$ of $\Cmemosize = 128$ octets, together with the service index of the sender $\dxNsource$, the service index of the receiver $\dxNdest$, whether to credit the receiver's regular balance ($\dxNdestsupervisor = \bot$) or its supervisor balance ($\dxNdestsupervisor = \top$), the balance to be transferred $\dxNamount$ and the gas limit $\dxNgas$ for the transfer. Formally: $$\begin{aligned}
  \label{eq:operandtuple}
  \operandtuple &\equiv \tuple{
    \begin{alignedat}{3}
      \isa{\otNpackagehash&}{\hash}\,,\;
      \isa{&\otNsegroot&}{\hash}\,,\;
      \isa{&\otNauthorizer&}{\hash}\,,\;
      \isa{\otNpayloadhash}{\hash}\,,\;\\
      \isa{\otNgaslimit&}{\gas}\,,\;
      \isa{&\otNauthtrace&}{\blob}\,,\;
      \isa{&\otNresult&}{\blob \cup \workerror}
    \end{alignedat}
  }\\
  \label{eq:defxfer}
  \defxfer &\equiv \tuple{
    \begin{alignedat}{3}
      \isa{\dxNsource&}{\serviceid}\,,\;
      \isa{&\dxNdest&}{\serviceid}\,,\;
      \isa{&\dxNdestsupervisor&}{\bool}\,,\;\\
      \isa{\dxNamount&}{\balance}\,,\;
      \isa{&\dxNmemo&}{\memo}\,,\;
      \isa{&\dxNgas&}{\gas}
    \end{alignedat}
  }\end{aligned}$$

The union of the two $\operandtuple \cup \defxfer$ characterizes inputs to the Accumulation invocation function $\Psi_A$ (defined in equation [\[eq:accinvocation\]](#eq:accinvocation){reference-type="ref" reference="eq:accinvocation"}).

Our formalisms continue by defining $\partialstate$ as a characterization of (i.e. values capable of representing) state components which are both needed and mutable by the accumulation process. This comprises the service accounts state (as in $\accountspre$), the upcoming validator keys $\stagingset$, the queue of authorizers $\authqueue$ and the privileges state $\privileges$. Formally: $$\label{eq:partialstate}
  \partialstate \equiv \tuple{\begin{alignedat}{2}
    \isa{\psNaccounts&}{\dictionary{\serviceid}{\serviceaccount}}\,,\;
    \isa{&\psNstagingset&}{\allvalkeys}\,,\;\\
    \isa{\psNauthqueue&}{\sequence[\Ccorecount]{\sequence[\Cauthqueuesize]{\hash}}}\,,\;
    \isa{&\psNprivileges&}{\privilegestype}
  \end{alignedat}}$$

Finally, we define $B$ and $U$, the sets characterizing service-indexed commitments to accumulation output and service-indexed gas usage respectively: $$B\equiv \protoset{\tuple{\serviceid, \hash}} \qquad
  U\equiv \sequence{\tuple{\serviceid, \gas}}$$

It is possible for a service's state to be modified by both the service's Accumulate logic and its supervisor's Accumulate logic. We wish to avoid inconsistent state resulting from concurrent modification while not unnecessarily restricting parallel accumulation. To this end, we optimistically permit execution of a service's Accumulate logic and its supervisor's Accumulate logic in the same round, but discard all results[^13] of the service's execution if both modify the service's state. Note that ejection of a service is considered a modification of its state.

As the result of accumulating a transfer cannot reasonably be discarded (this would cause funds to be lost), deferred transfers to a service are *never* accumulated in parallel with execution of the Accumulate logic of the supervisor. We define the function $T$ which partitions a sequence of deferred transfers into those which may be accumulated in parallel with the Accumulate logic of the services $\mathbf{s}$ and those which must be accumulated in a later round. $$\begin{gathered}
    T(\mathbf{t}, \mathbf{s}, \mathbf{d}) \equiv T^*(\mathbf{t}, \mathbf{s}, \emptyset, \mathbf{d}) \\
    T^*\colon\abracegroup{
      &\tuple{\sequence{\defxfer}, \protoset{\serviceid}, \protoset{\serviceid}, \dictionary{\serviceid}{\serviceaccount}} \to \tuple{\sequence{\defxfer}, \sequence{\defxfer}} \\
      &\tup{\sq{}, \mathbf{s}, \mathbf{i}, \mathbf{d}} \mapsto \tup{\sq{}, \sq{}} \\
      &\tup{\sq{t} \concat \mathbf{t}, \mathbf{s}, \mathbf{i}, \mathbf{d}} \mapsto \begin{cases}
        \tup{\mathbf{t}^!, \sq{t} \concat \mathbf{t}^Q} &\when q = \top \\
        \tup{\sq{t} \concat \mathbf{t}^!, \mathbf{t}^Q} &\otherwise
      \end{cases} \\
      &\quad\where q = (t_\dxNdest \in \keys{\mathbf{d}} \land \effectivesupervisor{\mathbf{d}}{t_\dxNdest} \in (\mathbf{s} \cup \mathbf{i}) \setminus \set{t_\dxNdest}) \lor {} \\
      &\quad\phantom{\where q = {}} \exists s \in \mathbf{i} \setminus \set{t_\dxNdest} : \effectivesupervisor{\mathbf{d}}{s} = t_\dxNdest \\
      &\quad\also \mathbf{i}' = \begin{cases}
        \mathbf{i} &\when q = \top \lor t_\dxNdest \not\in \keys{\mathbf{d}} \\
        \mathbf{i} \cup \set{t_\dxNdest} &\otherwise
      \end{cases} \\
      &\quad\also \tup{\mathbf{t}^!, \mathbf{t}^Q} = T^*(\mathbf{t}, \mathbf{s}, \mathbf{i}', \mathbf{d})
    }
  \end{gathered}$$

Note that a deferred transfer may still be discarded, and the funds effectively burnt, if by the point of its accumulation the destination service has been ejected. See the definition of $\Psi_A$ in equation [\[eq:accinvocation\]](#eq:accinvocation){reference-type="ref" reference="eq:accinvocation"}.

We define the outer accumulation function $\accseq$ which transforms a gas-limit, a sequence of deferred transfers, a sequence of work-reports, an initial partial-state and a dictionary of services enjoying free accumulation, into a tuple of the number of work-reports accumulated, a posterior state-context, the resultant accumulation-output pairings, the service-indexed gas usage and the sequence of processed transfers: $$\label{eq:accseq}
  \accseq\colon\abracegroup{
    &\tuple{\gas, \defxfers, \workreports, \partialstate, \dictionary{\serviceid}{\gas}} \to \tuple{\N, \partialstate, B, U, \defxfers} \\
    &\tup{g, \mathbf{t}, \mathbf{r}, \psX, \mathbf{f}} \!\mapsto\! \begin{cases}
      \tup{0, \psX, \emset, \sq{}, \sq{}} &
        \when n = 0 \\
      \tup{i + j, \psX', \mathbf{b}^* \!\cup \mathbf{b}, \mathbf{u}^* \!\!\concat \mathbf{u}, \mathbf{t}^!\! \concat \mathbf{t}^\dagger}\!\!\!\! &
        \text{o/w}\!\!\!\!\!\!\!\! \\
    \end{cases} \\
    &\quad\where i = \max(\Nmax{\len{\mathbf{r}} + 1}): \\
    &\qquad \sum_{r \in \mathbf{r}\sub{\dots i}, d \orderedin r_\wrNdigests}\!\!\!\!\!\!\!\!(d_\wdNgaslimit) + \sum_{t \orderedin \mathbf{t}}(t_\dxNgas) + \!\!\!\!\sum_{\kv{s}{x} \in \mathbf{f}}\!\!\!\!(x) \le g \\
    &\quad\also \mathbf{s} = \set{\build{d_\wdNserviceindex}{r \in \mathbf{r}\sub{\dots i}, d \in r_\wrNdigests}} \cup \keys{\mathbf{f}} \\
    &\quad\also \tup{\mathbf{t}^!, \mathbf{t}^Q} = T(\mathbf{t}, \mathbf{s}, \psX_\psNaccounts) \\
    &\quad\also n = i + \len{\mathbf{t}^!} + \len{\mathbf{f}} \\
    &\quad\also \tup{\psX^*\!\!, \mathbf{t}^*\!\!, \mathbf{b}^*\!\!, \mathbf{u}^*} = \accpar(\psX, \mathbf{t}^!,\mathbf{r}\sub{\dots i}, \mathbf{f}) \\
    &\quad\also \tup{j, \psX'\!, \mathbf{b}, \mathbf{u}, \mathbf{t}^\dagger} = \accseq(g^*, \mathbf{t}^Q\! \concat \mathbf{t}^*\!\!, \mathbf{r}\sub{i\dots}, \psX^*\!\!, \emset)\\
    &\quad\also g^* = g + \sum_{t \orderedin \mathbf{t^*}}(t_\dxNgas) - \!\!\!\!\!\!\sum_{\tup{s, u} \in \mathbf{u}^*}\!\!\!\!\!\!(u)
  }$$

We come to define the parallelized accumulation function $\accpar$ which, with the help of the single-service accumulation function $\accone$, transforms an initial state-context, together with a sequence of deferred transfers, a sequence of work-reports and a dictionary of privileged always-accumulate services, into a tuple of the posterior state-context, the resultant deferred-transfers and accumulation-output pairings, and the service-indexed gas usage. Note that for the privileges we employ a function $R$ which selects the service to which the manager service changed, or if no change was made, then that which the service itself changed to. This allows privileges to be 'owned' and facilitates the removal of the manager service which we see as a helpful possibility. Formally: $$\begin{gathered}
  \label{eq:accpar}
  \accpar\colon\abracegroup[\;]{\begin{aligned}
    &\tuple{\partialstate, \defxfers, \workreports, \dictionary{\serviceid}{\gas}} \to \tuple{\partialstate, \defxfers, B, U} \\
    &\tup{\psX, \mathbf{t}, \mathbf{r}, \mathbf{f}} \mapsto \tup{
      \tup{\psNaccounts', \psNstagingset', \psNauthqueue', \psNprivileges'}, \concatall{\mathbf{t}'}, \mathbf{b}, \mathbf{u}
    }\!\!\!\!\!\!\\
    &\text{where:}\\
    &\ \begin{aligned}
      \using &\tup{
        \psNaccounts, \psNstagingset, \psNauthqueue, \is{\psNprivileges}{\tup{\prNmanager, \prNdelegator, \prNregistrar, \prNassigners, \prNalwaysaccers}}
      } = \psX \\
      \mathbf{s} &= \set{\build{
        d_\wdNserviceindex
        }{
          r \in \mathbf{r}, d \in r_\wrNdigests
        }} \cup \keys{\mathbf{f}} \cup \set{\build{t_\dxNdest}{t \in \mathbf{t}}} \\
      N(\mathbf{o}) \in \acconeout &\equiv \tup{
        \aoNpoststate,
        \is{\aoNmodifiedaccounts}{\emset},
        \is{\aoNdefxfers}{\sq{}},
        \is{\aoNyield}{\none},
        \is{\aoNgasused}{\mathbf{o}_\aoNgasused},
        \is{\aoNprovisions}{\mathbf{o}_\aoNprovisions}
      } \\
      \accumulate(s) &\equiv \begin{cases}
        N(\mathbf{o}) &\when s \in \mathbf{o}_\aoNmodifiedaccounts \land s \in \mathbf{y}_\aoNmodifiedaccounts \setminus \set{\effectivesupervisor{\psNaccounts}{s}} \\
        \mathbf{o} &\otherwise
      \end{cases} \\
      &\phantom{{}\equiv{}} \where \mathbf{o} = \accone(\psX, \mathbf{t}, \mathbf{r}, \mathbf{f}, s) \\
      &\phantom{{}\equiv{}} \also \mathbf{y} = \accone(\psX, \mathbf{t}, \mathbf{r}, \mathbf{f}, \effectivesupervisor{\psNaccounts}{s}) \\
      \mathbf{u} &= \sq{\build{
          \tup{s, \accumulate(s)_\aoNgasused}
        }{
          s \orderedin \mathbf{s}
        }} \\
      \mathbf{b} &= \set{\build{
          \tup{s, b}
        }{
          s \in \mathbf{s},\,
          b = \accumulate(s)_\aoNyield,\,
          b \ne \none
        }} \\
      \mathbf{t}' &= \sq{\build{
          \accumulate(s)_\aoNdefxfers
        }{
          s \orderedin \mathbf{s}
        }} \\
      \psNaccounts' &= I(
        \mathbf{m} \cup \mathbf{n},
        \bigcup_{s \in \mathbf{s}} \accumulate(s)_\aoNprovisions
      ) \\
      X(s) &\equiv (\accumulate(s)_\aoNpoststate)_\psNprivileges \\
      \psNprivileges'_{\tup{\prNmanager, \prNalwaysaccers}} &=
        X(m)_{\tup{\prNmanager, \prNalwaysaccers}} \\
      \psNprivileges'_\prNdelegator &= R(
        \prNdelegator,
        X(m)_\prNdelegator,
        X(\prNdelegator)_\prNdelegator
      ) \\
      \psNprivileges'_\prNregistrar &= R(
        \prNregistrar,
        X(m)_\prNregistrar,
        X(\prNregistrar)_\prNregistrar
      ) \\
      \forall c \in \coreindex &:
        \psNprivileges'_\prNassigners\subb{c} = R(
          \prNassigners\sub{c},
          (X(m)_\prNassigners)\sub{c},
          (X(\prNassigners\sub{c})_\prNassigners)\sub{c}
        ) \\
      \psNstagingset' &= (
        \accumulate(\prNdelegator)_\aoNpoststate
      )_\psNstagingset \\
      \forall c \in \coreindex &:
        \psNauthqueue'\sub{c} = ((
          \accumulate(\prNassigners\sub{c})_\aoNpoststate
        )_\psNauthqueue)\sub{c} \\
      M(s) &\equiv \begin{cases}
        (\accumulate(s)_\aoNpoststate)_\psNaccounts\subb{s} &\when s \in \accumulate(s)_\aoNmodifiedaccounts \\
        (\accumulate(\effectivesupervisor{\psNaccounts}{s})_\aoNpoststate)_\psNaccounts\subb{s} &\otherwise
      \end{cases} \\
      \mathbf{m} &= \set{\build{\kv{s}{M(s)}}{s \in \keys{\psNaccounts}, M(s) \ne \none}} \\
      \mathbf{n} &= \bigcup_{s \in \mathbf{s}}(
        (\accumulate(s)_\aoNpoststate)_\psNaccounts
          \setminus
        \keys{\psNaccounts}
      )
    \end{aligned}
  \end{aligned}} \\
  R(o, a, b) \equiv \begin{cases}
    b &\when a = o \\
    a &\otherwise
  \end{cases}\end{gathered}$$

$I$ is the preimage integration function, which transforms a dictionary of service states and a set of service/blob pairs into a new dictionary of service states. Preimage provisions into services which no longer exist or whose relevant request is dropped are disregarded: $$\begin{aligned}
  I&\colon\abracegroup{
    &\tuple{\dictionary{\serviceid}{\serviceaccount}, \protoset{\tuple{\serviceid, \blob}}} \to \dictionary{\serviceid}{\serviceaccount} \\
    &\tup{\mathbf{d}, \mathbf{p}} \mapsto \mathbf{d}'\;\where \mathbf{d}' = \mathbf{d}\;\text{except:} \\
    &\quad\forall \tup{s, \mathbf{i}} \in \mathbf{p},\;
      Y(\mathbf{d}, s, \mathbf{i}):\\
    &\qquad \mathbf{d}'\subb{s}_\saNrequests\subb{\tup{\blake{\mathbf{i}}, \len{\mathbf{i}}}} =\sq{\thetime'}\\
    &\qquad \mathbf{d}'\subb{s}_\saNpreimages\subb{\blake{\mathbf{i}}} = \mathbf{i}
  } \\
  Y&\colon\abracegroup{
    &\tuple{\dictionary{\serviceid}{\serviceaccount}, \serviceid, \blob} \to \bool \\
    &\tup{\mathbf{d}, s, \mathbf{i}} \mapsto \begin{cases}
      \mathbf{d}\subb{s}_\saNrequests\subb{\tup{\blake{\mathbf{i}}, \len{\mathbf{i}}}} = \sq{} &\when s \in \keys{\mathbf{d}} \\
      \bot &\otherwise
    \end{cases}
  }\end{aligned}$$

We note that while forming the union of newly added services, defined in the above context as $\mathbf{n}$, different services may not each contribute the same index for a new service. New indices are explicitly selected to avoid such conflicts. In the unlikely event of a conflict, the block must be considered invalid.

The single-service accumulation function, $\accone$, transforms an initial state-context, a sequence of deferred-transfers, a sequence of work-reports, a dictionary of services enjoying free accumulation (with the values indicating the amount of free gas) and a service index into an alterations state-context, a set identifying the modified services, a sequence of *transfers*, a possible accumulation-output, the actual [pvm]{.smallcaps} gas used and a set of preimage provisions. This function wrangles the work-digests of a particular service from a set of work-reports and invokes [pvm]{.smallcaps} execution with said data: $$\label{eq:acconeout}
  \acconeout \equiv \tuple{
    \begin{alignedat}{3}
      \isa{\aoNpoststate&}{\partialstate},\;
      \isa{&\aoNmodifiedaccounts&}{\protoset{\serviceid}},\;
      \isa{&\aoNdefxfers&}{\defxfers},\; \\
      \isa{\aoNyield&}{\optional{\hash}},\;
      \isa{&\aoNgasused&}{\gas},\;
      \isa{&\aoNprovisions&}{\protoset{\tuple{\serviceid, \blob}}}
    \end{alignedat}
  }$$ $$\begin{aligned}
  \label{eq:accone}
  &\accone \colon \abracegroup[\;]{
    &\begin{aligned}
      \tuple{\begin{aligned}
        &\partialstate, \defxfers, \workreports,\\
        &\dictionary{\serviceid}{\gas}, \serviceid
      \end{aligned}}
      &\to \acconeout \\
      \tup{\psX, \mathbf{t}, \mathbf{r}, \mathbf{f}, s} &\mapsto \Psi_A(\psX, \thetime', s, g, \mathbf{i}^T \!\!\concat \mathbf{i}^U)
    \end{aligned} \\
    &\text{where:} \\
    &\ \begin{aligned}
      g &= \subifnone{\mathbf{f}\sub{s}, 0}
        + \!\!\!\!\sum_{t \orderedin \mathbf{t}, t_\dxNdest = s}\!\!\!\!(t_\dxNgas)
        + \!\!\!\!\!\!\!\!\sum_{r \in \mathbf{r}, d \orderedin r_\wrNdigests, d_\wdNserviceindex = s}\!\!\!\!\!\!\!\!(d_\wdNgaslimit) \\
      \mathbf{i}^T &= \sq{\build{
        t
      }{
        t \orderedin \mathbf{t}, t_\dxNdest = s
      }}\\
      \mathbf{i}^U &= \sq{\build{
        \tup{\begin{alignedat}{3}
          \is{\otNresult}{d_\wdNresult},\,
          \is{\otNgaslimit}{d_\wdNgaslimit},\,
          \is{\otNpayloadhash}{d_\wdNpayloadhash},\,
          \is{&\otNauthtrace\;&}{r_\wrNauthtrace&},\\
          \is{\otNsegroot}{(r_\wrNavspec)_\asNsegroot},\,
          \is{\otNpackagehash}{(r_\wrNavspec)_\asNpackagehash},\,
          \is{&\otNauthorizer\;&}{r_\wrNauthorizer&}
        \end{alignedat}}
      }{
        \begin{alignedat}{2}
          r& \orderedin \mathbf{r},&\\
          d& \orderedin r_\wrNdigests,&\ d_\wdNserviceindex = s
        \end{alignedat}
      }}
    \end{aligned}
  }\!\!\!\!\end{aligned}$$

This draws upon $\wdNgaslimit$, the gas limit implied by the selected deferred-transfers, work-reports and gas-privileges.

## 12.3 Final State Integration

Given the result of the top-level $\accseq$, we may define the posterior state $\privileges'$, $\authqueue'$ and $\stagingset'$ as well as the first intermediate state of the service-accounts $\accountspostacc$ and the Accumulation Output Log $\lastaccout'$: $$\begin{gathered}
  \nonumber
  \begin{aligned}
    \using g &= \max\left(
      \Cblockaccgas,
      \Creportaccgas \cdot \Ccorecount + \textstyle \sum_{\kv{s}{x} \in \alwaysaccers}(x)
    \right) \\
    \also \psX &= \tup{
      \is{\psNaccounts}{\accountspre},
      \is{\psNstagingset}{\stagingset},
      \is{\psNauthqueue}{\authqueue},
      \is{\psNprivileges}{\privileges}
    }
  \end{aligned} \\
  \label{eq:finalstateaccumulation}
  \tup{
    n, \psX', \mathbf{b}, \mathbf{u}, \mathbf{t}
  } \equiv \accseq(g, \sq{}, \justbecameavailable^*, \psX, \alwaysaccers) \\
  \lastaccout' \equiv \sq{\tup{s, h} \in \mathbf{b}} \\
  \label{eq:accountspostaccdef}
  \tup{
    \is\psNaccounts{\accountspostacc},
    \is\psNstagingset{\stagingset'},
    \is\psNauthqueue{\authqueue'},
    \is\psNprivileges{\privileges'}
  } \equiv \psX'
  \!\!\!\!\!\end{gathered}$$

From this formulation, we also receive $n$, the total number of work-reports accumulated and $\mathbf{u}$, the gas used in the accumulation process for each service. We compose $\accumulationstatistics$, our accumulation statistics, which is a mapping from the service indices which were accumulated to the amount of gas used throughout accumulation and the number of work-items and transfers accumulated. Formally: $$\begin{aligned}
  \label{eq:accumulationstatisticsspec}
  &\accumulationstatistics \in \dictionary{\serviceid}{\tuple{\N, \N, \gas}} \\
  \label{eq:accumulationstatisticsdef}
  &\textstyle \accumulationstatistics \equiv \set{\build{
    \kv{s}{S(s)}
  }{
    S(s) \ne \tup{0, 0, 0}
  }}
  \!\!\!\!\\
  \nonumber
  \where &S(s) \equiv \tup{N(s), X(s), G(s)} \\
  \nonumber
  \also &N(s) \equiv \len{\sq{\build{d}{
    r \orderedin \justbecameavailable^*\sub{\dots n} ,
    d \orderedin r_\wrNdigests ,
    d_\wdNserviceindex = s
  }}} \\
  \nonumber
  \also &X(s) \equiv \len{\sq{\build{t}{
    t \orderedin \mathbf{t},
    t_\dxNdest = s
  }}} \\
  \nonumber
  \also &G(s) \equiv \sum_{\tup{s, u} \orderedin \mathbf{u}}(u)\end{aligned}$$

The second intermediate state $\accountspostxfer$ may then be defined with the last-accumulation record being updated for all accumulated services: $$\begin{aligned}
  \accountspostxfer &\equiv \set{ \build{ \kv{s}{a'} }{ \kv{s}{a} \in \accountspostacc }} \\
  &\where a' = \begin{cases}
    a \exc a'_\saNlastacc = \thetime' &\when s \in \keys{\accumulationstatistics} \\
    a &\otherwise
  \end{cases}\end{aligned}$$

We define the final state of the ready queue and the accumulated map by integrating those work-reports which were accumulated in this block and shifting any from the prior state with the oldest such items being dropped entirely: $$\begin{aligned}
  \accumulated'_{\Cepochlen - 1} &= P(\justbecameavailable^*\sub{\dots n}) \\
  \forall i \in \Nmax{\Cepochlen - 1}: \accumulated'\sub{i} &\equiv \accumulated\sub{i + 1} \\
  \forall i \in \N_\Cepochlen : \cyclic{\ready'}\sub{m - i} &\equiv \begin{cases}
    E(\justbecameavailable^Q, \accumulated'\sub{\Cepochlen - 1}) &\when i = 0 \\
    \sq{} &\when 1 \le i < \thetime' - \thetime \\
    E(\cyclic{\ready}\sub{m - i}, \accumulated'\sub{\Cepochlen - 1}) &\when i \ge \thetime' - \thetime
  \end{cases}
  \!\!\!\!\end{aligned}$$

## 12.4 Preimage Integration

After accumulation, we must integrate all preimages provided in the lookup extrinsic to arrive at the posterior account state. The lookup extrinsic is a sequence of pairs of service indices and data, of length at most $\Cmaxxtpreimageslen$. These pairs must be ordered and without duplicates (equation [\[eq:preimagesareordered\]](#eq:preimagesareordered){reference-type="ref" reference="eq:preimagesareordered"} requires this). The data must have been solicited by a service but not yet provided in the *prior* state. The total number of data octets within the lookup extrinsic must not exceed $\Cmaxxtpreimagesdatasize$. Formally: $$\begin{aligned}
  \label{eq:xtpreimages}\xtpreimages &\in \sequence[:\Cmaxxtpreimageslen]{\tuple{ \serviceid,\, \blob }} \\
  \label{eq:preimagesareordered}\xtpreimages &= \sqorderuniqby{i}{i \in \xtpreimages} \\
  \forall \tup{\xpNserviceindex, \xpNdata} &\in \xtpreimages : Y(\accountspre, \xpNserviceindex, \xpNdata) \\
  \label{eq:maxxtpreimagesdatasize}\sum_{\tup{\xpNserviceindex, \xpNdata} \in \xtpreimages}\!\!\!\!\len{\xpNdata} &\le \Cmaxxtpreimagesdatasize\end{aligned}$$

We disregard, without prejudice, any preimages which due to the effects of accumulation are no longer useful. We define $\accountspostpreimage$ as the state after the integration of the still-relevant preimages: $$\accountspostpreimage = I(\accountspostxfer, \xtpreimages)$$

# 13 Statistics {#sec:bookkeeping}

## 13.1 Validator Activity

The JAM chain does not explicitly issue rewards---we leave this as a job to be done by the staking subsystem (in Polkadot's case envisioned as a system parachain---hosted without fees---in the current imagining of a public JAM network). However, much as with validator punishment information, it is important for the JAM chain to facilitate the arrival of information on validator activity in to the staking subsystem so that it may be acted upon.

Such performance information cannot directly cover all aspects of validator activity; whereas block production, guarantor reports and availability assurance can easily be tracked on-chain, [Grandpa]{.smallcaps}, [Beefy]{.smallcaps} and auditing activity cannot. In the latter case, this is instead tracked with validator voting activity: validators vote on their impression of each other's efforts and a median may be accepted as the truth for any given validator. With an assumption of 50% honest validators, this gives an adequate means of oraclizing this information.

The validator statistics are made on a per-epoch basis and we retain one record of completed statistics ($\valstatsprevious$) together with one record which serves as an accumulator for the present epoch ($\valstatsaccumulator$). For each epoch we track a performance record for each validator. Together with the core and service statistics defined in the following section $\corestats$ and $\servicestats$, these form $\activity$, which is thus a tuple of four elements. $$\begin{aligned}
\label{eq:activityspec}
  \activity &\equiv \tup{\valstatsaccumulator, \valstatsprevious, \corestats, \servicestats}\\
  \tuple{\valstatsaccumulator, \valstatsprevious} &\in \sequence{\tuple{
    \isa{\vsNblocks}{\N}\,,
    \isa{\vsNtickets}{\N}\,,
    \isa{\vsNpreimagecount}{\N}\,,
    \isa{\vsNpreimagesize}{\N}\,,
    \isa{\vsNguarantees}{\N}\,,
    \isa{\vsNassurances}{\N}
%    \isa{\mathbf{u}}{\sequence[\Cvalcount]{\N}}
  }}^2
  \!\!\!\!\!\!\!\!\!\!\\
  \len{\valstatsaccumulator} &= \len{\activeset}\ , \qquad \len{\valstatsprevious} = \len{\previousset}\end{aligned}$$

The six validator statistics we track are:

$\vsNblocks$

:   The number of blocks produced by the validator.

$\vsNtickets$

:   The number of tickets introduced by the validator.

$\vsNpreimagecount$

:   The number of preimages introduced by the validator.

$\vsNpreimagesize$

:   The total number of octets across all preimages introduced by the validator.

$\vsNguarantees$

:   The number of reports guaranteed by the validator.

$\vsNassurances$

:   The number of availability assurances made by the validator.

The objective statistics are updated in line with their description, formally: $$\begin{aligned}
  \begin{split}
    \valstatsaccumulator^\dagger &\equiv \valstatsaccumulator \text{ except } \forall v \in \Nmax{\len{\activeset}}: \\
    \valstatsaccumulator^\dagger\subb{v}_\vsNassurances &=
      \valstatsaccumulator\subb{v}_\vsNassurances +
        (\exists a \in \xtassurances : a_\xaNassurer = v)
  \end{split} \\
  \begin{split}
    \tup{\valstatsaccumulator^\ddagger, \valstatsprevious'} &\equiv \begin{cases}
      \tup{\valstatsaccumulator^\dagger, \valstatsprevious} &\when e' = e \\
      \tup{\sq{\tup{0, \dots}, \dots}, \valstatsaccumulator^\dagger} &\otherwise
    \end{cases} \\
    \where e &= \ffrac{\thetime}{\Cepochlen} \ ,\quad e' = \ffrac{\thetime'}{\Cepochlen}
  \end{split} \\
  \begin{split}
    \valstatsaccumulator' &\equiv \valstatsaccumulator^\ddagger \text{ except } \forall v \in \Nmax{\len{\activeset'}}: \\
    \valstatsaccumulator'\subb{v}_\vsNblocks &=
      \valstatsaccumulator^\ddagger\subb{v}_\vsNblocks + (v = \H_\Nauthorindex)\\
    \valstatsaccumulator'\subb{v}_\vsNtickets &=
      \valstatsaccumulator^\ddagger\subb{v}_\vsNtickets + \begin{cases}
        \len{\xttickets} &\when v = \H_\Nauthorindex \\
        0 &\otherwise
      \end{cases}\\
    \valstatsaccumulator'\subb{v}_\vsNpreimagecount &=
      \valstatsaccumulator^\ddagger\subb{v}_\vsNpreimagecount + \begin{cases}
        \len{\xtpreimages} &\when v = \H_\Nauthorindex \\
        0 &\otherwise
      \end{cases}\\
    \valstatsaccumulator'\subb{v}_\vsNpreimagesize &=
      \valstatsaccumulator^\ddagger\subb{v}_\vsNpreimagesize + \begin{cases}
        \sum_{\mathbf{p} \in \xtpreimages}\len{\mathbf{p}_\xpNdata} &\when v = \H_\Nauthorindex \\
        0 &\otherwise
      \end{cases}\\
    \valstatsaccumulator'\subb{v}_\vsNguarantees &=
      \valstatsaccumulator^\ddagger\subb{v}_\vsNguarantees + (\activeset'\subb{v}_\vkNed \in \reporters)
  \end{split}\end{aligned}$$

Note that $\reporters$ is the *Reporters* set, as defined in equation [\[eq:guarantorsig\]](#eq:guarantorsig){reference-type="ref" reference="eq:guarantorsig"}.

## 13.2 Cores and Services

The other two components of statistics are the core and service activity statistics. These are tracked only on a per-block basis unlike the validator statistics which are tracked over the whole epoch. $$\begin{aligned}
  \corestats &\in \sequence[\Ccorecount]{\tuple{
    \begin{alignedat}{7}
      \isa{\csNdaload&}{\N}\,,\;
      \isa{&\csNpopularity&}{\N}\,,\;
      \isa{&\csNimportcount&}{\N}\,,\;
      \isa{&\csNxtcount&}{\N}\,,\;\\
      \isa{\csNxtsize&}{\N}\,,\;
      \isa{&\csNexportcount&}{\N}\,,\;
      \isa{&\csNbundlelen&}{\N}\,,\;
      \isa{&\csNgasused&}{\gas}
    \end{alignedat}
  }}\\
  \servicestats &\in \dictionary{\serviceid}{\tuple{
    \begin{alignedat}{3}
      \isa{\ssNprovision&}{\tup{\N, \N}}\,,\;
      \isa{&\ssNrefinement&}{\tup{\N, \gas}}\,,\;\\
      \isa{\ssNimportcount&}{\N}\,,\;
      \isa{\ssNxtcount}{\N}\,,\;
      \isa{&\ssNxtsize&}{\N}\,,\;
      \isa{\ssNexportcount}{\N}\,,\;\\
      \isa{\ssNaccumulation&}{\tup{\N, \N, \gas}}
    \end{alignedat}
  }}\end{aligned}$$

The core statistics are updated using several intermediate values from across the overall state-transition function; $\incomingreports$, the incoming work-reports, as defined in [\[eq:incomingworkreports\]](#eq:incomingworkreports){reference-type="ref" reference="eq:incomingworkreports"} and $\justbecameavailable$, the newly available work-reports, as defined in [\[eq:availableworkreports\]](#eq:availableworkreports){reference-type="ref" reference="eq:availableworkreports"}. We define the statistics as follows: $$\begin{aligned}
  \forall c \in \coreindex : \corestats'\subb{c} &\equiv \tup{
    \begin{alignedat}{3}
      \is{\csNimportcount&}{R(c)_\Nimportcount}\,,\;
      \is{&\csNxtcount&}{R(c)_\Nxtcount}\,,\;
      \is{&\csNxtsize&}{R(c)_\Nxtsize}\,,\\
      \is{\csNexportcount&}{R(c)_\Nexportcount}\,,\;
      \is{&\csNgasused&}{R(c)_\Ngasused}\,,\;
      \is{&\csNbundlelen&}{L(c)}\,,\\
      \is{\csNdaload&}{D(c)}\,,\;
      \is{&\csNpopularity&}{\span\span \textstyle \sum_{a \in \xtassurances} a_\xaNavailabilities\subb{c}\qquad}
    \end{alignedat}
  }\!\!\!\!\\
  \where R(c \in \coreindex) &\equiv
    \!\!\!\!\!\!\!\!\!\!\!
    \sum_{\wdX \orderedin \wrX_\wrNdigests, \wrX \in \incomingreports, \wrX_\wrNcore = c}
    \!\!\!\!\!\!\!\!\!\!\!
    \tup{
      \wdX_\Nimportcount,
      \wdX_\Nxtcount,
      \wdX_\Nxtsize,
      \wdX_\Nexportcount,
      \wdX_\Ngasused,
    }\\
  \also L(c \in \coreindex) &\equiv
    \!\!\!\!\!\!\!
    \sum_{\wrX \in \incomingreports, \wrX_\wrNcore = c}
    \!\!\!\!\!\!\!
    (\wrX_\wrNavspec)_\asNbundlelen\\
  \also D(c \in \coreindex) &\equiv
    \!\!\!\!\!\!
    \sum_{\wrX \in \justbecameavailable, \wrX_\wrNcore = c}
    \!\!\!\!\!\!
    (\wrX_\wrNavspec)_\asNbundlelen +
    \Csegmentsize\ceil{(\wrX_\wrNavspec)_\asNsegcount\nicefrac{65}{64}}\end{aligned}$$

Finally, the service statistics are updated using the same intermediate values as the core statistics, but with a different set of calculations: $$\begin{aligned}
  \forall s \in \mathbf{s}: \servicestats'\subb{s} &\equiv \tup{
    \begin{alignedat}{3}
      \is{\ssNimportcount&}{R(s)_\Nimportcount}\,,\;
      \is{&\ssNxtcount&}{R(s)_\Nxtcount}\,,\;
      \is{&\ssNxtsize&}{R(s)_\Nxtsize}\,,\\
      \is{\ssNexportcount&}{R(s)_\Nexportcount}\,,\;
      \is{&\ssNrefinement&}{\tup{R(s)_n, R(s)_\Ngasused}}\,,\;\span\span\\
      \is{\ssNprovision&}{
        \sum_{\mathbf{p} \in \xtpreimages, \mathbf{p}_\xpNserviceindex = s}\tup{1, \len{\mathbf{p}_\xpNdata}}
      }\,,\;\span\span\span\span\\
      \is{\ssNaccumulation&}{
        \subifnone{\accumulationstatistics\subb{s}, \tup{0, 0, 0}}
      }\span\span\span\span
    \end{alignedat}
  }\!\!\!\!\\
  \where \mathbf{s}&=
    \mathbf{s}^R\cup
    \mathbf{s}^P\cup
    \keys{\accumulationstatistics}\\
  \also \mathbf{s}^R&= \set{
    \build{\wdX_\wdNserviceindex}{\wdX \in \wrX_\wrNdigests, \wrX \in \incomingreports}
  }\\
  \also \mathbf{s}^P&= \set{
    \build{s}{\exists x: \tup{s, x} \in \xtpreimages}
  }\\
  \also R(s \in \serviceid) &\equiv
    \!\!\!\!\!\!\!\!\!\!\!
    \sum_{\wdX \orderedin \wrX_\wrNdigests, \wrX \in \incomingreports, \wdX_\wdNserviceindex = s}
    \!\!\!\!\!\!\!\!\!\!\!
    \tup{
      \is{n}{1},
      \wdX_\wdNgasused,
      \wdX_\wdNimportcount,
      \wdX_\wdNxtcount,
      \wdX_\wdNxtsize,
      \wdX_\wdNexportcount
    }\end{aligned}$$

# 14 Work Packages and Work Reports {#sec:workpackagesandworkreports}

## 14.1 Honest Behavior

We have so far specified how to recognize blocks for a correctly transitioning JAM blockchain. Through defining the state transition function and a state Merklization function, we have also defined how to recognize a valid header. While it is not especially difficult to understand how a new block may be authored for any node which controls a key which would allow the creation of the two signatures in the header, nor indeed to fill in the other header fields, readers will note that the contents of the extrinsic remain unclear.

We define not only correct behavior through the creation of correct blocks but also *honest behavior*, which involves the node taking part in several *off-chain* activities. This does have analogous aspects within *YP* Ethereum, though it is not mentioned so explicitly in said document: the creation of blocks along with the gossiping and inclusion of transactions within those blocks would all count as off-chain activities for which honest behavior is helpful. In JAM's case, honest behavior is well-defined and expected of over $\twothirds$ of validators.

Beyond the production of blocks, incentivized honest behavior includes:

-   the guaranteeing and reporting of work-packages, along with chunking and distribution of both the chunks and the work-package itself, discussed in section [15](#sec:guaranteeing){reference-type="ref" reference="sec:guaranteeing"};

-   assuring the availability of work-packages after being in receipt of their data;

-   determining which work-reports to audit, fetching and auditing them, and creating and distributing judgments appropriately based on the outcome of the audit;

-   submitting the correct amount of auditing work seen being done by other validators, discussed in section [13](#sec:bookkeeping){reference-type="ref" reference="sec:bookkeeping"}.

## 14.2 Segments and the Manifest

Work-packages are generally small to ensure guarantors need not invest a lot of bandwidth in order to discover whether they can get paid for their evaluation into a work-report. Rather than having much data inline, they instead *reference* data through commitments. The simplest commitments are extrinsic data.

Extrinsic data are blobs which are being introduced into the system alongside the work-package itself generally by the work-package builder. They are exposed to the Refine logic as an argument. We commit to them through including each of their hashes in the work-package.

Work-packages have two other types of external data associated with them: A cryptographic commitment to each *imported* segment and finally the number of segments which are *exported*.

### 14.2.1 Segments, Imports and Exports {#sec:segments}

The ability to communicate large amounts of data from one work-package to some subsequent work-package is a key feature of the JAM availability system. An export segment, defined as the set $\segment$, is an octet sequence of fixed length $\Csegmentsize = 4104$. It is the smallest datum which may individually be imported from---or exported to---the long-term D$^3$L during the Refine function of a work-package. $$\label{eq:segment}
  \segment \equiv \blob[\Csegmentsize]$$

Exported segments are data which are *generated* through the execution of the Refine logic and thus are a side effect of transforming the work-package into a work-report. Since their data is deterministic based on the execution of the Refine logic, we do not require any particular commitment to them in the work-package beyond knowing how many are associated with each Refine invocation in order that we can supply an exact index.

On the other hand, imported segments are segments which were exported by previous work-packages. In order for them to be easily fetched and verified they are referenced not by hash but rather the root of a Merkle tree which includes any other segments introduced at the time, together with an index into this sequence. This allows for justifications of correctness to be generated, stored, included alongside the fetched data and verified. This is described in depth in the next section.

### 14.2.2 Data Collection and Justification

It is the task of a guarantor to reconstitute all imported segments through fetching said segments' erasure-coded chunks from enough unique validators. Reconstitution alone is not enough since corruption of the data would occur if one or more validators provided an incorrect chunk. For this reason we ensure that the import segment specification (a Merkle root and an index into the tree) be a kind of cryptographic commitment capable of having a justification applied to demonstrate that any particular segment is indeed correct.

Justification data must be available to any node over the course of its segment's potential requirement. At around 350 bytes to justify a single segment, justification data is too voluminous to have all validators store all data. We therefore use the same overall availability framework for hosting justification metadata as the data itself.

The guarantor is able to use this proof to justify to themselves that they are not wasting their time on incorrect behavior. We do not force auditors to go through the same process. Instead, guarantors build an *Auditable Work Package*, and place this in the Audit [da]{.smallcaps} system. This is the original work-package, its extrinsic data, its imported data and a concise proof of correctness of that imported data. This tactic routinely duplicates data between the D$^3$L and the Audit [da]{.smallcaps}, however it is acceptable in order to reduce the bandwidth cost for auditors who must justify the correctness as cheaply as possible as auditing happens on average 30 times for each work-package whereas guaranteeing happens only twice or thrice.

## 14.3 Packages and Items {#sec:packagesanditems}

We begin by defining a *work-package*, of set $\workpackage$, and its constituent *work-item*s, of set $\workitem$. A work-package includes a simple blob acting as an authorization token $\wpNauthtoken$, the index of the service which hosts the authorization code $\wpNauthcodehost$, an authorization code hash $\wpNauthcodehash$ and a configuration blob $\wpNauthconfig$, a context $\wpNcontext$ and a sequence of work items $\wpNworkitems$: $$\label{eq:workpackage}
  \workpackage \equiv \tuple{
    \isa{\wpNauthtoken}{\blob},\
    \isa{\wpNauthcodehost}{\serviceid},\
    \isa{\wpNauthcodehash}{\hash},\
    \isa{\wpNauthconfig}{\blob},\
    \isa{\wpNcontext}{\workcontext},\
    \isa{\wpNworkitems}{\sequence[1:\Cmaxpackageitems]{\workitem}}
  }$$

A work item includes: $\wiNserviceindex$ the identifier of the service to which it relates, the code hash of the service at the time of reporting $\wiNcodehash$ (whose preimage must be available from the perspective of the lookup anchor block), a payload blob $\wiNpayload$, gas limits for Refinement and Accumulation $\wiNrefgaslimit$ & $\wiNaccgaslimit$, and the three elements of its manifest, a sequence of imported data segments $\wiNimportsegments$ which identify a prior exported segment through an index and the identity of an exporting work-package, $\wiNextrinsics$, a sequence of extrinsic data hashes and lengths and $\wiNexportcount$ the number of data segments exported by this work item. $$\label{eq:workitem}
  \workitem \equiv \tuple{\begin{aligned}
    &\isa{\wiNserviceindex}{\serviceid},
    \isa{\wiNcodehash}{\hash},
    \isa{\wiNpayload}{\blob},
    \isa{\wiNrefgaslimit}{\gas},
    \isa{\wiNaccgaslimit}{\gas},
    \isa{\wiNexportcount}{\N}, \\
    &\isa{\wiNimportsegments}{\sequence{\tuple{\hash \cup (\hash^\boxplus),\N}}},
    \isa{\wiNextrinsics}{\sequence{\tuple{\hash, \N}}}
  \end{aligned}}$$

Note that an imported data segment's work-package is identified through the union of sets $\hash$ and a tagged variant $\hash^\boxplus$. A value drawn from the regular $\hash$ implies the hash value is of the segment-root containing the export, whereas a value drawn from $\hash^\boxplus$ implies the hash value is the hash of the exporting work-package. In the latter case it must be converted into a segment-root by the guarantor and this conversion reported in the work-report for on-chain validation. Work-packages referenced in this manner are considered dependencies, as are work-packages explicitly listed as prerequisites in the context $\wpNcontext$. We limit the total number of dependencies to $\Cmaxreportdeps = 8$: $$\forall \wpX \in \workpackage: \len{\set{\build{h}{\wiX \in \wpX_\wpNworkitems, \tup{h^\boxplus, n} \in \wiX_\wiNimportsegments}}} + \len{(\wpX_\wpNcontext)_\wcNprerequisites} \le \Cmaxreportdeps$$

We limit the total number of exported items to $\Cmaxpackageexports = 3072$, the total number of imported items to $\Cmaxpackageimports = 3072$, and the total number of extrinsics to $\Cmaxpackagexts = 128$: $$\label{eq:limitworkpackagebandwidth}
  \!\!\!\!
  \begin{aligned}
    &\forall \wpX \in \workpackage: \\
    &\ \sum_{\wiX \orderedin \wpX_\wpNworkitems} \wiX_\wiNexportcount \le \Cmaxpackageexports \wedge\
    \sum_{\wiX \orderedin \wpX_\wpNworkitems} \len{\wiX_\wiNimportsegments} \le \Cmaxpackageimports \wedge\
    \sum_{\wiX \orderedin \wpX_\wpNworkitems} \len{\wiX_\wiNextrinsics} \le \Cmaxpackagexts
  \end{aligned}$$

We make an assumption that the preimage to each extrinsic hash in each work-item is known by the guarantor. In general this data will be passed to the guarantor alongside the work-package.

We limit the total size of the *input data* of a work-package, its import and extrinsic items together with all payloads, the authorizer configuration and the authorization token, to around 13.8[mb]{.smallcaps}. This limit allows 2[mb]{.smallcaps}/s/core D$^{3}$L imports, and thus a full complement of 3,072 imports, assuming no extrinsics, 64 bytes for each of the authorization token and the authorizer configuration, and a work-item payload of 4[kb]{.smallcaps}: $$\begin{aligned}
  \label{eq:checkextractsize}
  &\begin{aligned}
    &\forall \wpX \in \workpackage: \Big(\len{\wpX_\wpNauthtoken} + \len{\wpX_\wpNauthconfig} +
    \!\!\sum_{\wiX \orderedin \wpX_\wpNworkitems}\!\!S(\wiX)\Big) \le \Cmaxinputsize \\
    &\where S(\wiX \in \workitem) \equiv \len{\wiX_\wiNpayload} + \len{\wiX_\wiNimportsegments}\cdot\Csegmentfootprint + \!\!\!\!\!\!\sum_{\tup{h, l} \orderedin \wiX_\wiNextrinsics} \!\!\!l
  \end{aligned}\\
  \label{eq:segmentfootprint}
  &\Csegmentfootprint \equiv \Csegmentsize + 32\ceil{\log_2(\Cmaxpackageexports)}\\
  &\Cmaxinputsize \equiv \Cmaxpackageimports\cdot\Csegmentfootprint + 4096 + 64 + 64 = 13,791,360\end{aligned}$$

The encoded bundle (see equation [\[eq:makebundle\]](#eq:makebundle){reference-type="ref" reference="eq:makebundle"}) also contains the fixed-size fields and length prefixes of the work-package (214 octets) and work-items (62 octets each), a 32 octet hash for each prerequisite, a 34-octet reference and a one-octet justification length prefix for each imported segment, and a 36-octet reference for each extrinsic. The bundle length is thus bounded by $\Cmaxbundlesize$: $$\label{eq:maxbundlesize}
  \begin{aligned}
    \Cmaxbundlesize &\equiv \Cmaxinputsize + 214 + 32\Cmaxreportdeps + 62\Cmaxpackageitems + 35\Cmaxpackageimports + 36\Cmaxpackagexts \\
    &= 13,904,950
  \end{aligned}$$

We limit the sums of each of the two gas limits to be at most the maximum gas allocated to a core for the corresponding operation: $$\label{eq:wplimits}
  \forall \wpX \in \workpackage:\ \;
    \sum_{\wiX \orderedin \wpX_\wpNworkitems}(\wiX_\wiNaccgaslimit) \le \Creportaccgas
  \quad\wedge\ \;
    \sum_{\wiX \orderedin \wpX_\wpNworkitems}(\wiX_\wiNrefgaslimit) \le \Cpackagerefgas$$

Given the result $\wdNresult$ and gas used $\wdNgasused$ of some work-item, we define the item-to-digest function $C$ as: $$C\colon\abracegroup{
    \tuple{\workitem, \blob \cup \workerror, \gas} &\to \workdigest\\
    \tup{\tup{\begin{aligned}
      &\Nserviceindex, \Ncodehash, \Npayload,\\
      &\wiNaccgaslimit, \Nexportcount, \wiNimportsegments, \wiNextrinsics
    \end{aligned}
    }, \wdNresult, \wdNgasused} &\mapsto \tup{\begin{aligned}
      &\wdNserviceindex,\,
      \wdNcodehash,\,
      \is{\wdNpayloadhash}{\blake{\Npayload}},\,
      \is{\wdNgaslimit}{\wiNaccgaslimit},\,
      \wdNresult,\,
      \wdNgasused,\\
      &\is{\wdNimportcount}{\len{\wiNimportsegments}},\,
      \wdNexportcount,\,
      \is{\wdNxtcount}{\len{\wiNextrinsics}},\,
      \is{\wdNxtsize}{\!\!\!\!\sum_{\tup{h, z} \orderedin \wiNextrinsics}\!\!\!\!z}
    \end{aligned}}\!\!\!\!
  }$$

We define the work-package's implied authorizer as $\wpX_\wpNauthorizer$, the hash of the authorization code hash concatenated with the configuration. We define the authorization code as $\wpX_\wpNauthcode$ and require that it be available at the time of the lookup anchor block from the historical lookup of service $\wpX_\wpNauthcodehost$. Formally: $$\forall \wpX \in \workpackage: \abracegroup[\,]{
    \wpX_\wpNauthorizer &\equiv \blake{\wpX_\wpNauthcodehash \concat \wpX_\wpNauthconfig} \\
    \wpX_\wpNauthcode &\equiv \histlookup(\accounts\subb{\wpX_\wpNauthcodehost}, (\wpX_\wpNcontext)_\wcNlookupanchortime, \wpX_\wpNauthcodehash)
  }$$

(The historical lookup function, $\histlookup$, is defined in equation [\[eq:historicallookup\]](#eq:historicallookup){reference-type="ref" reference="eq:historicallookup"}.)

### 14.3.1 Exporting

Any of a work-package's work-items may *export* segments and a *segments-root* is placed in the work-report committing to these, ordered according to the work-item which is exporting. It is formed as the root of a constant-depth binary Merkle tree as defined in equation [\[eq:constantdepthmerkleroot\]](#eq:constantdepthmerkleroot){reference-type="ref" reference="eq:constantdepthmerkleroot"}.

Guarantors are required to erasure-code and distribute two data sets: one blob, the auditable *bundle* containing the encoded work-package, extrinsic data and self-justifying imported segments which is placed in the short-term Audit [da]{.smallcaps} store; and a second set of exported-segments data together with the *Paged-Proofs* metadata. Items in the first store are short-lived; assurers are expected to keep them only until finality of the block in which the availability of the work-result's work-package is assured. Items in the second, meanwhile, are long-lived and expected to be kept for a minimum of 28 days (672 complete epochs) following the reporting of the work-report. This latter store is referred to as the *Distributed, Decentralized, Data Lake* or D$^3$L owing to its large size.

We define the paged-proofs function $P$ which accepts a series of exported segments $\mathbf{s}$ and defines some series of additional segments placed into the D$^3$L via erasure-coding and distribution. The function evaluates to pages of hashes, together with subtree proofs, such that justifications of correctness based on a segments-root may be made from it: $$\label{eq:pagedproofs}
  \!\!P\colon\abracegroup{
    \sequence{\segment} \to {} &\sequence{\segment} \\
    \mathbf{s} \mapsto {} &\sq{\build{
      \zeropad{l}{\encode{
        \var{\merklejustsubpath{6}{\mathbf{s}, i}},
        \var{\merklesubtreepage{6}{\mathbf{s}, i}}
      }}
    }{
      i \orderedin \Nmax{\ceil{\nicefrac{\len{\mathbf{s}}}{64}}}
    }} \\
    & \where l = \Csegmentsize
  }\!\!\!\!$$

## 14.4 Computation of Work-Report {#sec:computeworkreport}

We now come to the work-report computation function $\computereport$. This forms the basis for all utilization of cores on JAM. It accepts some work-package $\wpX$, nominated core $\Ncore$, segment-root dictionary $\wrNsrlookup$, and assurer set size $\asNerasureshards$, and results in either an error $\error$ or the work-report. This function is deterministic and requires only that it be evaluated within eight epochs of a recently finalized block thanks to the historical lookup functionality. It can thus comfortably be evaluated by any node within the auditing period, even allowing for practicalities of imperfect synchronization. Formally: $$\label{eq:computereport}
  \computereport \colon \abracegroup{
    &\tuple{\workpackage, \coreindex, \dictionary{\hash}{\hash}, \valcount} \to \workreport \cup \set{\error} \\
    &\tup{\wpX, \Ncore, \wrNsrlookup, \asNerasureshards} \mapsto \begin{cases}
      \error &\when E \\
      \tup{\begin{aligned}
        &\wrNavspec, \is{\wrNcontext}{\wpX_\wpNcontext}, \Ncore, \\
        &\is{\wrNauthorizer}{\wpX_\wpNauthorizer}, \wrNauthgasused, \wrNauthtrace, \wrNsrlookup, \wrNdigests
      \end{aligned}} &\otherwise
    \end{cases}
  }$$

Where: $$\begin{aligned}
  \tup{\wrNauthtrace, \wrNauthgasused} &= \Psi_I(\wpX, \Ncore) \\
  E &= \wrNauthtrace \not\in \blob[:\Cmaxreportvarsize] \vee \keys{\wrNsrlookup} \ne \set{\build{h}{\wiX \in \wpX_\wpNworkitems, \tup{h^\boxplus, n} \in \wiX_\wiNimportsegments}} \\
  \tup{\wrNdigests, \overline{\mathbf{e}}} &= \transpose \sq{\build{
    (C(\wpX_\wpNworkitems\subb{j}, r, u), \mathbf{e})
  }{
    \tup{r, u, \mathbf{e}} = I(\wpX, j),\,
    j \orderedin \Nmax{\len{\wpX_\wpNworkitems}}
  }} \\
  I(\wpX, j) &\equiv \begin{cases}
    \tup{r, u, \sq{\segment_0, \segment_0, \dots}\interval{}{m_\wiNexportcount}} &\when r \not\in \blob \\
    \tup{\oversize, u, \sq{\segment_0, \segment_0, \dots}\interval{}{m_\wiNexportcount}} &\otherwhen \len{r} + z > \Cmaxreportvarsize\\
    \tup{\badexports, u, \sq{\segment_0, \segment_0, \dots}\interval{}{m_\wiNexportcount}} &\otherwhen \len{\mathbf{e}} \ne m_\wiNexportcount \\
    \tup{r, u, \mathbf{e}} &\otherwise \\
    \multicolumn{2}{l}{\where \tup{r, \mathbf{e}, u} = \Psi_R(
      c, j, \wpX, \wrNauthtrace, S^\#_\wrNsrlookup(\wpX_\wpNworkitems), \ell
    )}\\
    \multicolumn{2}{l}{\also h = \blake{\wpX}\,,\; m= \wpX_\wpNworkitems\subb{j}\,,\; \ell = \sum_{k < j}\wpX_\wpNworkitems\subb{k}_\wiNexportcount}\\
    \multicolumn{2}{l}{\also z = \len{\wrNauthtrace} + \sum_{k < j, \tup{r \in \blob, \dots} = I(\wpX, k)} \len{r}}
  \end{cases}\end{aligned}$$

Note that we gracefully handle both the case where the size of the work output would take the work-report beyond its acceptable size and where number of segments exported by a work-item's Refinement execution is incorrectly reported in the work-item's export segment count. In both cases, the work-package continues to be valid as a whole, but the work-item's exported segments are replaced by a sequence of zero-segments equal in size to the export segment count and its output is replaced by an error.

The first term to be introduced, $\tup{\wrNauthtrace, \wrNauthgasused}$, is the authorization trace, the result of the Is-Authorized function together with the amount of gas it used. The Is-Authorized logic must be executed first in order to ensure that the work-package warrants the needed core-time.

The next term, $E$, is $\top$ if there is no valid report for the given arguments. This is the case if the Is-Authorized function fails, or if the segment-root dictionary $\wrNsrlookup$ does not contain the expected entries. $\wrNsrlookup$ is expected to have entries for all unique work-package hashes of imported segments not identified directly via a segment-root but rather through a work-package hash.

In order to expect to be compensated for a work-report they are building, guarantors must compose a value for $\wrNsrlookup$ to ensure not only the above but also a further constraint that all pairs of work-package hashes and segment-roots do properly correspond: $$\begin{aligned}
    &\forall \kv{h}{e} \in \wrNsrlookup : \exists \wpX, \Ncore, \mathbf{d}, \asNerasureshards \in \workpackage, \coreindex, \dictionary{\hash}{\hash}, \valcount :\\
    &\blake{\wpX} = h \wedge (\computereport(\wpX, \Ncore, \mathbf{d}, \asNerasureshards)_\wrNavspec)_\asNsegroot = e
  \end{aligned}$$

As long as the guarantor is unable to satisfy the above constraints, then it should consider the work-package unable to be guaranteed. Auditors are not expected to populate $\wrNsrlookup$ but rather to reuse the value in the work-report they are auditing.

The third term, $\tup{\wrNdigests, \overline{\mathbf{e}}}$ is the sequence of results for each of the work-items in the work-package together with all segments exported by each work-item. The fourth definition $I$ performs an ordered accumulation (i.e. counter) in order to ensure that the Refine function has access to the total number of exports made from the work-package up to the current work-item.

The above relies on two functions, $S_\wrNsrlookup$ and $X$ which, respectively, define the import segment data (utilising the segment-root dictionary $\wrNsrlookup$) and the extrinsic data for some work-item argument $\wiX$. We also define the segment-root lookup function $L_\wrNsrlookup$, which collapses a segment-root or work-package hash into a segment-root, and $J_\wrNsrlookup$, which compiles justifications of segment data: $$\begin{aligned}
    X(\wiX \in \workitem) &\equiv \sq{\build{\mathbf{d}}{(\blake{\mathbf{d}}, \len{\mathbf{d}}) \orderedin \wiX_\wiNextrinsics}} \\
    \forall \wrNsrlookup \in \dictionary{\hash}{\hash} &: \\
    L_\wrNsrlookup(r \in \hash \cup \hash^\boxplus) &\equiv \begin{cases}
      r &\when r \in \hash \\
      \wrNsrlookup\subb{h} &\when \exists h \in \hash: r = h^\boxplus
    \end{cases} \\
    S_\wrNsrlookup(\wiX \in \workitem) &\equiv \sq{\build{\mathbf{b}\subb{n}}{\merklizecd{\mathbf{b}} = L_\wrNsrlookup(r), \tup{r, n} \orderedin \wiX_\wiNimportsegments}} \\
    J_\wrNsrlookup(\wiX \in \workitem) &\equiv \sq{\build{\var{\merklejustsubpath{0}{\mathbf{b}, n}}}{\merklizecd{\mathbf{b}} = L_\wrNsrlookup(r), \tup{r, n} \orderedin \wiX_\wiNimportsegments}}
  \end{aligned}$$

Note that while the formulations of $S_\wrNsrlookup$ and $J_\wrNsrlookup$ seem to require (due to the inner term $\mathbf{b}$) all segments exported by all work-packages exporting a segment to be imported, such a vast amount of data is not generally needed. In particular, each justification can be derived through a single paged-proof. This reduces the worst case data fetching for a guarantor to two segments for every one to be imported. In the case that contiguously exported segments are imported (which we might assume is a fairly common situation), then a single proof-page should be sufficient to justify many imported segments.

Using these three functions, we may now define the *Bundle Assembly* function $\makebundle$, which assembles an audit-friendly bundle from a work-package and a segment-root dictionary. The bundle comprises the work-package itself, the extrinsic data, and the concatenated import segments along with their proofs of correctness. $$\label{eq:makebundle}
  \makebundle \colon \abracegroup{
    &\tuple{\workpackage, \dictionary{\hash}{\hash}} \to \blob \\
    &\tup{\wpX, \wrNsrlookup} \mapsto \encode{
      \wpX,
      X^\#(\wpX_\wpNworkitems),
      S_\wrNsrlookup^\#(\wpX_\wpNworkitems),
      J_\wrNsrlookup^\#(\wpX_\wpNworkitems)
    }
  }$$

Note the lack of length prefixes: only the Merkle paths for the justifications have a length prefix. All other sequence lengths are determinable through the work package itself.

Finally, we may define $\wrNavspec$ as the data availability specification of the package using $\makebundle$ together with the yet to be defined *Availability Specifier* function $A$ (see section [14.4.1](#sec:availabiltyspecifier){reference-type="ref" reference="sec:availabiltyspecifier"}): $$\wrNavspec = A(
    \blake{\wpX},
    \makebundle(\wpX, \wrNsrlookup),
    \concatall{\overline{\mathbf{e}}},
    \asNerasureshards
  )$$

Before executing the Refine function, the guarantor should ensure that all segment-tree roots which form imported segment commitments are known and have not expired. Additionally, the guarantor should ensure that they can fetch all preimage data referenced as the commitments of extrinsic segments.

The guarantor must reconstruct imported segments, though this process may in fact be lazy as the Refine function makes no usage of the data until the *fetch* host-call is made. Fetching generally implies that, for each imported segment, erasure-coded chunks are retrieved from enough unique validators (approximately one third) and is described in more depth in appendix [31](#sec:erasurecoding){reference-type="ref" reference="sec:erasurecoding"}. (Since we specify systematic erasure-coding, its reconstruction is trivial in the case that the correct validators are responsive.) Chunks must be fetched for both the data itself and for justification metadata which allows us to ensure that the data is correct.

Validators, in their role as availability assurers, should index such chunks according to the index of the segments-tree whose reconstruction they facilitate. Since the data for segment chunks is so small (12 octets in the case of 1023 assurers), fixed communications costs should be kept to a bare minimum. A good network protocol (out of scope at present) will allow guarantors to specify only the segments-tree root and index together with a Boolean to indicate whether the proof chunk need be supplied. Since we assume enough other validators are online and benevolent, we can assume that the guarantor can compute $S_\wrNsrlookup$ and $J_\wrNsrlookup$ above with confidence, based on the general availability of data committed to with $\mathbf{s}^\clubsuit$, which is specified below. Note that each imported segment must be fetched from the validator set which assured its availability; this set may no longer be active and its size may differ from that of the active validator set.

### 14.4.1 Availability Specifier {#sec:availabiltyspecifier}

We define the availability specifier function $A$, which creates an availability specifier from the package hash, an octet sequence of the audit-friendly work-package bundle, the sequence of exported segments, and the size of the assuring validator set: $$\!\!\!
  A\colon\abracegroup[\,]{
    \tuple{\hash, \blob, \sequence{\segment}, \valcount} &\to \avspec\\
    \tup{\asNpackagehash, \mathbf{b},\,\mathbf{s}, \asNerasureshards} &\mapsto \tup{
      \asNpackagehash,\,
      \is{\asNbundlelen}{\len{\mathbf{b}}},\,
      \asNerasureroot,\,
      \asNerasureshards,\,
      \is{\asNsegroot}{\merklizecd{\mathbf{s}}},\,
      \is{\asNsegcount}{\len{\mathbf{s}}}
    }
  }\!\!\!\!\!$$ $$\begin{aligned}
  \where \asNerasureroot &= \merklizewb{
    \sq{\build{\concatall{\mathbf{x}}}{\mathbf{x} \orderedin \transpose \sq{\mathbf{b}^\clubsuit, \mathbf{s}^\clubsuit}}}
  }\\
  \also \mathbf{b}^\clubsuit &= \blakemany{\erasurecode{\asNerasureshards}{\ceil{\nicefrac{\len{\mathbf{b}}}{z}}}{\zeropadtomultiple{z}{\mathbf{b}}}}\\
  \also \mathbf{s}^\clubsuit &= \merklizewbmany{{}^\text{T}_{\asNerasureshards}\erasurecodemany{\asNerasureshards}{\nicefrac{\Csegmentsize}{z}}{\mathbf{s} \concat P(\mathbf{s})}}\\
  \also z &= 2 \cdot \fnecoriginalshards(\asNerasureshards)\end{aligned}$$

The paged-proofs function $P$, defined earlier in equation [\[eq:pagedproofs\]](#eq:pagedproofs){reference-type="ref" reference="eq:pagedproofs"}, accepts a sequence of segments $\mathbf{s}$ and returns a sequence of paged-proofs sufficient to justify the correctness of every segment. There are exactly $\ceil{\nicefrac{\len{\mathbf{s}}}{64}}$ paged-proof segments, each composed of a page of 64 hashes of segments, together with a Merkle proof from the root to the subtree-root which includes those 64 segments.

Note that if no segments are exported, each item of $\mathbf{s}^\clubsuit$ is the zero hash $\zerohash$.

The functions $\fnmerklizecd$ and $\fnmerklizewb$ are the fixed-depth and simple binary Merkle root functions, defined in equations [\[eq:constantdepthmerkleroot\]](#eq:constantdepthmerkleroot){reference-type="ref" reference="eq:constantdepthmerkleroot"} and [\[eq:simplemerkleroot\]](#eq:simplemerkleroot){reference-type="ref" reference="eq:simplemerkleroot"}. The functions $\fnerasurecode{}{}$ and $\fnecoriginalshards$ are the erasure-coding and original-chunk-count functions, defined in appendix [31](#sec:erasurecoding){reference-type="ref" reference="sec:erasurecoding"}.

And $\fnzeropad{n}$ and $\fnzeropadtomultiple{n}$ are the zero-padding functions to take an octet array to exactly $n$ octets in length and a multiple of $n$ octets in length respectively: $$\begin{aligned}
  \label{eq:zeropadding}
  \fnzeropad{n \in \N}&\colon\abracegroup{
    \blob[:n] &\to \blob[n]\\
    \mathbf{x} &\mapsto \mathbf{x} \concat \sq{0, 0, \dots}\interval{\len{\mathbf{x}}}{n}
  } \\
  \label{eq:zeropaddingtomultiple}
  \fnzeropadtomultiple{n \in \Nclamp{1}{}}&\colon\abracegroup{
    \blob &\to \blob[k \cdot n]\\
    \mathbf{x} &\mapsto \zeropad{\ceil{\nicefrac{\len{\mathbf{x}}}{n}} \cdot n}{\mathbf{x}}
  }\end{aligned}$$ Note that $\len{\zeropad{n}{\sq{}}} = n$ but $\len{\zeropadtomultiple{n}{\sq{}}} = 0$.

Validators are incentivized to distribute each newly erasure-coded data chunk to the relevant validator, since they are not paid for guaranteeing unless a work-report is considered to be *available* by a super-majority of validators. Given our work-package $\mathbf{p}$, we should therefore send the corresponding work-package bundle chunk and exported segments chunks to each validator, together with proofs such that each validator can justify completeness according to the work-report's *erasure-root*. In the case of a coming epoch change, they may also maximize expected reward by distributing to the new validator set. Note that as erasure-coding depends on the size of the assuring validator set, distribution to two validator sets of different sizes necessitates performing erasure-coding twice and production of two distinct work-reports, only one of which may be reported on-chain.

We will see this function utilized in the next sections, for guaranteeing, auditing and judging.

# 15 Guaranteeing {#sec:guaranteeing}

Guaranteeing work-packages involves the creation and distribution of a corresponding *work-report* which requires certain conditions to be met. Along with the report, a signature demonstrating the validator's commitment to its correctness is needed. With two guarantor signatures, the work-report may be distributed to the forthcoming JAM chain block author in order to be used in the $\xtguarantees$, which leads to a reward for the guarantors.

We presume that in a public system, validators will be punished severely if they malfunction and commit to a report which does not faithfully represent the result of $\computereport$ applied on a work-package. Overall, the process is:

1.  Evaluation of the work-package's authorization, and cross-referencing against the authorization pool in the most recent JAM chain state.

2.  Evaluation of each work-item's refine logic.

3.  Chunking of the work-package bundle and the data exported by the refine logic, according to the erasure codec.

4.  Assembly and publication of a work-package report.

5.  Distributing the aforementioned chunks across the validator set.

6.  Providing the work-package bundle and exported data to other validators on request is also helpful for optimal network performance.

For any work-package $\mathbf{p}$ a guarantor is in receipt of, the work-report $\mathbf{r}$, if any, may be determined by: $$\mathbf{r} = \computereport(\mathbf{p}, c, \mathbf{l}, v)$$

When JAM chain state is needed, the chain state of the most recent block should always be utilized. The guarantor may choose values for $c$ (the core index), $\mathbf{l}$ (the segment-root dictionary), and $v$ (the size of the assuring validator set), but should be careful to choose values which allow the work-report to be included on-chain (see section [11.4](#sec:workreportguarantees){reference-type="ref" reference="sec:workreportguarantees"}). Typically $c$ should be the core currently assigned to the guarantor, $v$ should be the size of the active validator set, and $\mathbf{l}$ should be derived from previously guaranteed work-reports.

Following production of a work-report $\mathbf{r}$, a guarantor may safely create and distribute the payload $\tup{s, i}$, where $i$ identifies the guarantor by index and $s$ is a signature created according to equation [\[eq:guarantorsig\]](#eq:guarantorsig){reference-type="ref" reference="eq:guarantorsig"}. Specifically, $s$ is a signature using the validator's registered Ed25519 key on a payload $l$: $$l = \Xguarantee \concat \blake{\encode{\mathbf{r}}}$$

To maximize profit, the guarantor should require the work-report meets all expectations which are in place during the guarantee extrinsic described in section [11.4](#sec:workreportguarantees){reference-type="ref" reference="sec:workreportguarantees"}. This includes contextual validity and inclusion of the authorization in the authorization pool. Not doing so does not result in punishment, but will prevent the block author from including the report and so reduces rewards.

Advanced nodes may maximize the likelihood that their reports will be includable on-chain by attempting to predict the state of the chain at the time that the report will get to the block author. Naive nodes may simply use the current chain head when verifying the work-package. To minimize work done, nodes should make all such evaluations *prior* to evaluating the $\Psi_R$ function to calculate the report's work-digests.

Once evaluated as a reasonable work-package to guarantee, guarantors should maximize the chance that their work is not wasted by attempting to form consensus over the core. To achieve this they should send the work-package to any other guarantors on the same core which they do not believe already know of it.

In order to minimize the work for block authors and thus maximize expected profits, guarantors should attempt to construct their core's next guarantee extrinsic from the work-report and set of attestations including their own and as many others as possible.

In order to minimize the chance of any block authors disregarding the guarantor for anti-spam measures, guarantors should sign an average of no more than two work-reports per timeslot.

# 16 Availability Assurance {#sec:assurance}

Every timeslot, each validator should issue a signed statement, called an *assurance*, indicating which of the current availability assignments the validator has received its erasure-coded shards for. There are two classes of shard a validator must have for an availability assignment before claiming possession in an assurance:

Firstly, their erasure-coded shard for the assigned report's bundle. This shard is needed to verify the work-report's validity and completeness and need not be retained after the work-report is considered audited. Until then, it should be provided on request to validators.

Secondly, the validator should have in hand the corresponding erasure-coded shard for each of the exported segments referenced by the assigned report's *segments root*. These should be retained for 28 days and provided to any validator on request.

The validity of a validator's shards for a work-report can be trivially proven through the work-report's work-package erasure-root and a Merkle-proof of inclusion in the correct location. Shards distributed by guarantors should be accompanied by such proofs, and a validator should not claim possession of shards in an assurance unless it has, and has verified, the corresponding proofs.

# 17 Auditing and Judging {#sec:auditing}

The auditing and judging system is theoretically equivalent to that in [Elves]{.smallcaps}, introduced by [@cryptoeprint:2024/961]. For a full security analysis of the mechanism, see this work. There is a difference in terminology, where the terms *backing*, *approval* and *inclusion* there refer to our guaranteeing, auditing and accumulation, respectively.

## 17.1 Overview {#overview}

The auditing process involves each node requiring themselves to fetch, evaluate and issue judgment on a random but deterministic[^14] subset of the work-reports made available $\justbecameavailable$ in each JAM chain block. Prior to any evaluation, a node announces and proves its requirement. The set of work-reports which a node requires itself to evaluate from each block's $\justbecameavailable$ may be enlarged if any announced intentions are not matched by a positive judgment in a reasonable time or if any negative judgment is received. Unmatched intentions are called *no-shows* and the enlargement events triggered by them are called *tranches*.

A node considers a work-report *audited* if either:

1.  The node has evaluated the work-report itself, and found it to be good.

2.  At some juncture, among other minor conditions which will be covered later in this section, all announced intentions for the work-report have been matched by either a positive judgment or a non-empty tranche, and no negative judgments have been observed.

3.  Positive judgments have been seen from at least one-third of the validator set and no negative judgments have been seen.

Once all of any given block's newly available work-reports are audited, then the block is considered to be *audited*. One prerequisite of a node voting to finalize a block is for it to view the block as audited. Finality is discussed further in section [\[sec:grandpa\]](#sec:grandpa){reference-type="ref" reference="sec:grandpa"}.

In regular operation, no negative judgments will be found for a work-report, and there will be no direct consequences of the auditing stage. In the unlikely event that a negative judgment is found, then *all* validators are required to evaluate the report and issue a judgment of their own. If greater than $\twothirds$ of the validators still issue positive judgments, then validators issuing negative judgments may receive a punishment for time-wasting. If greater than $\onethird$ of the validators issue negative judgments, then the block which includes the work-report is ban-listed. It and all its descendants are disregarded and may not be built on. In all cases, once there are enough votes, a verdict can be constructed by a block author and placed in a disputes extrinsic to denote the outcome. See section [10](#sec:disputes){reference-type="ref" reference="sec:disputes"} for details on this.

All announcements and judgments are published to all validators along with metadata describing the signed material. On receipt of such data, validators are expected to update their perspective accordingly (later defined as $J$ and $A$).

## 17.2 Data Fetching {#sec:auditfetching}

For each work-report to be audited, we use its erasure-root to request erasure-coded chunks from enough assurers, and then reconstruct the work-package bundle from these chunks. The bundle contains the work-package together with its extrinsic data, imported segments, and imported segment justifications.

We may validate the work-package by ensuring its hash is equivalent to the hash included as part of the work-package specification in the work-report. We may validate the extrinsic data through ensuring their hashes are each equivalent to those found in the relevant work-item.

Finally, we may validate each imported segment as a justification must follow the concatenated segments which allows verification that each segment's hash is included in the referencing Merkle root and index of the corresponding work-item.

Exported segments need not be reconstructed in the same way, but rather should be determined in the same manner as with guaranteeing, i.e. through the execution of the Refine logic.

All items in the work-package specification field of the work-report should be recalculated from this now known-good data and verified, essentially retracing the guarantors steps and ensuring correctness.

## 17.3 Selection of Reports {#sec:auditselection}

Each validator shall perform auditing duties on each valid block received. Since we are entering off-chain logic, and we cannot assume consensus, we henceforth consider ourselves a specific validator of index $v$ and assume ourselves focused on some recent block $\block$ with other terms corresponding to the state-transition implied by that block, so $\availassignments$ is said block's prior availability assignments, $\activeset$ is its prior validator set, $\header$ is its header &c. Practically, all considerations must be replicated for all blocks and multiple blocks' considerations may be underway simultaneously.

We define the sequence of work-reports which we may be required to audit as $\mathbf{q}$, a sequence of length equal to the number of *active* cores, which functions as a mapping of core index to a work-report which has just become available, or $\none$ if no report became available on the core. Formally: $$\begin{aligned}
  \mathbf{q}&\in \sequence[\nicefrac{\len{\activeset}}{3}]{\optional{\workreport}} \\
  \mathbf{q}&\equiv \sq{\build{
    \begin{rcases}
      (\availassignments\subb{\cX}_\aaNguarantee)_\gNworkreport &\when (\availassignments\subb{\cX}_\aaNguarantee)_\gNworkreport \in \justbecameavailable \\
      \none &\otherwise
    \end{rcases}
  }{
    \cX \orderedin \Nmax{\nicefrac{\len{\activeset}}{3}}
  }}\end{aligned}$$

We define our initial audit tranche---tranche 0---in terms of a verifiable random quantity $s\sub{0}$ created specifically for it: $$\begin{aligned}
  \label{eq:initialaudit}
  s\sub{0}&\in \bssignature{
    \activeset\subb{v}_\vkNbs
  }{
    \Xaudit \concat \banderout{\H_\Nvrfsig}
  }{
    \sq{}
  } \\
  \Xaudit &= \token{\$jam\_audit}\end{aligned}$$

We may then define $\mathbf{a}\sub{0}$ as the non-empty items to audit through a verifiably random selection of ten cores: $$\mathbf{a}\sub{0}= \set{\build{\wrX}{\wrX \in \fyshuffle{\mathbf{q}, \banderout{s\sub{0}}}\interval{}{10}, \wrX \ne \none}}$$ The function $\fnfyshuffle$ is defined in appendix [29](#sec:shuffle){reference-type="ref" reference="sec:shuffle"}.

If a report $\wrX$ is not selected in our initial tranche, the tranche in which we will require ourselves to audit it is defined in terms of a separate verifiable random quantity specific to the report $S(\wrX)$: $$\label{eq:latertranches}
  S(\wrX \in \workreport) \in \bssignature{
    \activeset\subb{v}_\vkNbs
  }{
    \Xaudit \concat \banderout{\H_\Nvrfsig} \concat \blake{\wrX}
  }{
    \sq{}
  }$$

We finally define $N(\wrX)$, the tranche in which we will audit $\wrX$, as: $$\begin{aligned}
  N(\wrX \in \workreport) &\equiv \begin{cases}
    0 &\when \wrX \in \mathbf{a}\sub{0}\\
    1 + \left(R(\wrX) \bmod t\right) &\otherwise
  \end{cases} \\
  \nonumber
  \where R(\wrX) &= \decode[8]{\banderout{S(\wrX)}\interval{}{8}} \\
  \nonumber
  \also t &= \floor{\frac{100 \cdot (\len{\activeset} - 30)}{225}}\end{aligned}$$

The definition of $N$ is such that the expected size of each additional tranche, and thus the expected number of new validators which step up to cover each no-show, is 2.25. Modeling by [@cryptoeprint:2024/961] shows that this is close to optimal. Note that if there are 30 or fewer validators, all validators select all cores in their initial tranche.

The number of tranches we require for a work-report is determined by the announcements and judgments received from other validators, as well as the wall-clock time which has elapsed since receipt of the former. Note that there may not be consensus on the number of tranches required for a particular work-report. We define $A(\wrX \in \workreport, n)$ as a dictionary whose keys are the indices of the validators which have announced their intent to evaluate $\wrX$ in tranche $n$, and whose corresponding values are counts of whole seconds elapsed since announcement receipt. $$A: \tuple{\workreport, \N} \to \dictionary{\Nmax{\len{\activeset}}}{\N}$$

A well-behaved validator should announce intent to audit a particular work-report in at most one tranche. The definitions above however allow a validator to prove their requirement to audit a particular report in both the initial tranche and a later tranche. If two such conflicting announcements are received, the later tranche announcement should be ignored and should not be returned by $A$. Formally: $$\begin{aligned}
    &\forall \wrX \in \workreport, n \in \Nclamp{1}{}, d \in \Nmax{\len{\activeset}} : \\
    &\quad d \in \keys{A(\wrX, 0)} \Rightarrow d \not\in \keys{A(\wrX, n)}
  \end{aligned}$$

We further define $J_\top$ and $J_\bot$ to be the validator indices who we know to have made respectively, positive and negative, judgments mapped from each work-report. We don't care from which tranche a judgment is made. $$\begin{aligned}
  J_\bool: \workreport \to \protoset{\Nmax{\len{\activeset}}}\end{aligned}$$

We now define the last-tranche function $L$, which given a work-report provides a pair $\tup{n, u}$. $n$ is the index of the last tranche that is currently required for the work-report and $u$ is either $\top$ if no more tranches are scheduled and this tranche is considered old enough for us to have observed all announcements for it, or $\bot$ otherwise. Note that if positive judgments have been seen from at least one-third of the validator set, we do not require any tranches beyond the initial tranche. Otherwise, we require one additional tranche per no-show and one per empty tranche. $$\begin{gathered}
  L\colon \abracegroup{
    &\workreport \to \tuple{\isa{n}{\N}, \isa{u}{\bool}} \\
    &\wrX \mapsto \begin{cases}
      \tup{\is{n}{0}, \is{u}{\top}} &\when \len{J_\top(\wrX)} \ge \onethird\len{\activeset} \\
      L^*(\wrX, 0, a_0, \sq{}) &\otherwise
    \end{cases}
  } \\
  L^* \colon \abracegroup{
    &\tuple{\workreport, \N, \N, \sequence{\Z}} \to \tuple{\isa{n}{\N}, \isa{u}{\bool}} \\
    &\tup{\wrX, n, a, \mathbf{e}} \mapsto \begin{cases}
      \tup{n, \is{u}{a \ge \Cmintrancheageseconds}} &\when \mathbf{e}' = \sq{} \\
      \tup{n, \is{u}{\bot}} &\text{o/w if } \mathbf{e}'\sub{0} < 0 \\
      L^*(\wrX, n + 1, \mathbf{e}'\sub{0}, \mathbf{e}'\interval{1}{}) &\otherwise
    \end{cases} \\
    &\quad \where \mathbf{m} = A(\wrX, n) \setminus J_\top(\wrX) \\
    &\quad \also \mathbf{e}^m = \order{\build{\min(g - \Cnoshowseconds, a)}{\kv{d}{g} \in \mathbf{m}}} \\
    &\quad \also \mathbf{e}^\dagger = \begin{cases}
      \sq{a - \Cmintrancheageseconds} &\when A(\wrX, n) = \emset \\
      \mathbf{e}^m &\otherwise
    \end{cases} \\
    &\quad \also \mathbf{e}' = \begin{cases}
      \sq{} &\when n = N(\wrX) \\
      \sqorderby{-g}{g \in \mathbf{e} \concat \mathbf{e}^\dagger} &\otherwise
    \end{cases}
  }\end{gathered}$$

The helper function $L^*$ iterates over each currently required tranche via tail-recursion, with the $n$ argument giving the tranche index. The $a$ and $\mathbf{e}$ arguments are respectively the *age* of the tranche and an ordered sequence of later tranche ages. A non-negative age means that the tranche has been triggered and is the whole number of seconds which have elapsed since. By definition all currently required tranches have a non-negative age. A negative age means that the tranche has not yet been triggered but is scheduled to be triggered in the future unless a message is received which prevents this. The age of tranche 0 is the same for all work-reports: $a_0$. It is the number of whole seconds elapsed since we began auditing the block, which we should do shortly after receiving the block.

Note that a tranche is never deemed empty until at least $\Cmintrancheageseconds$ seconds have elapsed since its triggering: prior to this it is assumed that announcements for the tranche may simply not have been received yet. Also note that only positive judgments are considered by $L$; if a negative judgment is received for a report, we immediately schedule its evaluation and abandon the regular tranche mechanism.

$L(\wrX)_n$ varies as time progresses and as messages are received from other validators. Its progression may not be monotonic: it may increase as more validators are considered to be no-shows or decrease if a judgment is received from a validator previously considered to be a no-show. We define $L^\circ(\wrX)$ as the maximum value of $L(\wrX)_n$ observed so far. Unlike $L(\wrX)_n$, $L^\circ(\wrX)$ necessarily increases monotonically over time.

We may now define our auditing responsibilities as the set of work-reports $\mathbf{a}$, which may grow over time but never shrinks. We also define the set $\mathbf{o}$, the subset of $\mathbf{a}$ which we must announce to other validators. We need not announce intent to audit work-reports for which we have received a negative judgment; the negative judgment should be gossiped instead. $$\begin{aligned}
  \mathbf{a}&\equiv \mathbf{a}^t \cup \mathbf{a}^j \ ,\qquad
    \mathbf{o}\equiv \mathbf{a}^t \setminus \mathbf{a}^j \\
  \nonumber
  \where \mathbf{a}^t &= \set{\build{\wrX}{\wrX \in \justbecameavailable, N(\wrX) \le L^\circ(\wrX)}} \\
  \nonumber
  \also \mathbf{a}^j &= \set{\build{\wrX}{\wrX \in \justbecameavailable, J_\bot(\wrX) \ne \emset}}\end{aligned}$$

Announcements for the work-reports $\mathbf{o}$ must be published promptly, even if we do not have sufficient computing capacity to begin evaluation immediately. An announcement for a report $\wrX$ consists of the block's header hash $\blake{\header}$, our validator index $v$, the tranche $N(\wrX)$, the core $c$ (such that $\mathbf{q}\sub{c} = \wrX$), and the [vrf]{.smallcaps} signature proving the auditing requirement: $s\sub{0}$ for the initial tranche, $S(\wrX)$ for later tranches (see equations [\[eq:initialaudit\]](#eq:initialaudit){reference-type="ref" reference="eq:initialaudit"} and [\[eq:latertranches\]](#eq:latertranches){reference-type="ref" reference="eq:latertranches"}). *Publication of an announcement should be taken as a contract to complete the audit regardless of any future information.*

We must attempt to reconstruct all work-package bundles corresponding to each work-report in the set $\mathbf{a}$. This may be done through requesting erasure-coded chunks from one-third of the validators, verified through the erasure coding's Merkle root, and reconstructing the bundles as per the recovery function $\fnecrecover{\len{\activeset}}{}$ defined in appendix $\ref{sec:erasurecoding}$.

Thus, for any such work-report $\wrX \in \mathbf{a}$ we are assured we will be able to reconstruct some candidate work-package bundle $C(\wrX) \in \blob$. We decode this candidate bundle into a work-package and its associated extrinsic data, imported segments, and imported segment proofs. These are verified as described in section [17.2](#sec:auditfetching){reference-type="ref" reference="sec:auditfetching"}. We then attempt to reproduce the report on the core to give $E$, a mapping from reports to evaluations: $$\begin{aligned}
    &\forall \wrX \in \mathbf{a}: \\
    &E(\wrX) \Leftrightarrow \begin{cases}
      M(\wrX, \wpX) &\when \exists \wpX \in \workpackage: \makebundle(\wpX, \wrX_\wrNsrlookup) = C(\wrX) \\
      \bot &\otherwise
    \end{cases} \\
    &\where M(\wrX, \wpX) \equiv \wrX = \computereport(\wpX, \wrX_\wrNcore, \wrX_\wrNsrlookup, (\wrX_\wrNavspec)_\asNerasureshards)
  \end{aligned}$$

Here, $\makebundle$ is the bundle assembly function as defined in equation [\[eq:makebundle\]](#eq:makebundle){reference-type="ref" reference="eq:makebundle"} and $\computereport$ is the work-report computation function as defined in equation [\[eq:computereport\]](#eq:computereport){reference-type="ref" reference="eq:computereport"}. Note that a failure to decode or verify the bundle implies an invalid work-report.

It may be possible to bypass the fetching of erasure-coded chunks and reconstruction of the bundle from them by asking a cooperative third party (e.g. an original guarantor) directly for the full bundle data. If this data cannot be decoded or verified however, we must fall back to reconstruction from erasure-coded chunks.

From the mapping $E$ the validator issues a set of judgments $\mathbf{j}$: $$\label{eq:judgments}
  \mathbf{j} \equiv \set{\build{
    \edsigndata{
      \activeset\subb{v}\sub{\vkNed}
    }{
      \Xvalidif{E(\wrX)} \concat \blake{\wrX}
    }
  }{
    \wrX \in \mathbf{a}
  }}$$

All judgments $\mathbf{j}$ should be published to other validators in order that they build their view of $J$ and in the case of a negative judgment arising, can form an extrinsic for $\xtdisputes$.

Note that the guarantors of a report are expected to follow the same procedure as all other validators, but having already attested to the report's validity in the guarantee may reasonably skip fetching and evaluation and immediately issue a positive judgment.

We now formalize the *audited* condition for a work-report $\wrX$ as $U(\wrX)$: $$U(\wrX) \Leftrightarrow \begin{cases}
    E(\wrX) &\when \wrX \in \mathbf{a}\\
    L(\wrX)_u &\otherwise
  \end{cases}$$

Our block $\block$ may be considered audited, a condition denoted $\isaudited$, when all the work-reports which were made available are considered audited. Formally: $$\begin{aligned}
  \isaudited &\Leftrightarrow \forall \wrX \in \justbecameavailable : U(\wrX)\end{aligned}$$

For any block we must judge it to be audited (i.e. $\isaudited = \top$) before we vote for the block to be finalized in [Grandpa]{.smallcaps}. See section [\[sec:grandpa\]](#sec:grandpa){reference-type="ref" reference="sec:grandpa"} for more information here. Note that a block may be finalized without us considering it to be audited (i.e. $\isaudited = \bot$). In this case, we may terminate the auditing process without waiting for $\isaudited = \top$. We must however complete evaluation of all announced or disputed reports and publish corresponding judgments (announced reports meaning those for which we have published an announcement, and disputed reports meaning those for which we have received a negative judgment from another validator).

Furthermore, we pointedly disregard chains which include the accumulation of a report which we know at least $\onethird$ of validators judge as being invalid. Any chains including such a block are not eligible for authoring on. The *best block*, i.e. that on which we build new blocks, is defined as the chain with the most regular Safrole blocks which does *not* contain any such disregarded block. Implementation-wise, this may require reversion to an earlier head or alternative fork.

As a block author, if we have observed a sufficient number of judgments for a work-report, and at least one negative judgment, we may construct a *verdict* for the work-report and include it in the disputes extrinsic. If the verdict establishes that the work-report is not valid (i.e. fewer than two-thirds-plus-one of judgments confirm validity) then, as per the preceding paragraph, it should be introduced on a chain where the report has not yet been accumulated. The verdict will cause the corresponding availability assignment to be cleared from $\availassignments$, preventing accumulation of the invalid work-report. Refer to section [10](#sec:disputes){reference-type="ref" reference="sec:disputes"} for more details on this.

# 18 Beefy Distribution {#sec:beefy}

For each finalized block $\block$ which a validator imports, said validator shall make a [bls]{.smallcaps} signature on the [bls]{.smallcaps}- curve, as defined by [@bls12-381], affirming the Keccak hash of the block's most recent [Beefy]{.smallcaps} [mmr]{.smallcaps}. This should be published and distributed freely, along with the signed material. These signatures may be aggregated in order to provide concise proofs of finality to third-party systems. The signing and aggregation mechanism is defined fully by [@cryptoeprint:2022/1611].

Formally, let $\accoutcommitment{v}$ be the signed commitment of validator index $v$ which will be published: $$\begin{aligned}
\label{eq:accoutsignedcommitment}
  \accoutcommitment{v} &\equiv \blssigndata{\activeset'\subb{v}\sub{\vkNbls}}{\Xbeefy \concat \text{last}(\recenthistory)_\rhNaccoutlogsuperpeak}\\
  \Xbeefy &= \token{\$jam\_beefy}\end{aligned}$$

# 19 Grandpa and the Best Chain {#sec:bestchain}

[]{#sec:grandpa label="sec:grandpa"}

Nodes take part in the [Grandpa]{.smallcaps} protocol as defined by [@stewart2020grandpa].

We define the latest finalized block as $\block^\natural$. All associated terms concerning block and state are similarly superscripted. We consider the *best block*, $\block^\flat$ to be that which is drawn from the set of acceptable blocks of the following criteria:

-   Has the finalized block as an ancestor.

-   Contains no unfinalized blocks where we see an equivocation (two valid blocks at the same timeslot).

-   Is considered audited.

Formally: $$\begin{aligned}
  \ancestors(\header^\flat) &\owns \header^\natural\\
  \isaudited^\flat&\equiv \top \\
  \not\exists \header^A, \header^B &: \bigwedge \abracegroup[\,]{
    \header^A &\ne \header^B \\
    \header^A_\Ntimeslot &= \header^B_\Ntimeslot \\
    \header^A &\in \ancestors(\header^\flat) \\
    \header^A &\not\in \ancestors(\header^\natural)
  }\end{aligned}$$

Of these acceptable blocks, that which contains the most ancestor blocks whose author used a slot-sealer ticket, rather than a fallback key should be selected as the best head, and thus the chain on which the participant should make [Grandpa]{.smallcaps} votes.

Formally, we aim to select $\block^\flat$ to maximize the value $m$ where: $$m = \sum_{\header^A \in \ancestors^\flat} \isticketed^A$$

The specific data to be voted on in [Grandpa]{.smallcaps} shall be the block header of the best block, $\block^\flat$ together with its *posterior* state root, $\merklizestate{\thestate'}$. The state root has no direct relevance to the [Grandpa]{.smallcaps} protocol, but is included alongside the header during voting/signing into order to ensure that systems utilizing the output of [Grandpa]{.smallcaps} are able to verify the most recent chain state as possible.

This implies that the posterior state must be known at the time that [Grandpa]{.smallcaps} voting occurs in order to finalize the block. However, since [Grandpa]{.smallcaps} is relied on primarily for state-root verification it makes little sense to finalize a block without an associated commitment to the posterior state.

The posterior state only affects [Grandpa]{.smallcaps} voting in so much as votes for the same block hash but with different associated posterior state roots are considered votes for different blocks. This would only happen in the case of a misbehaving node or an ambiguity in the present document.

# 20 Discussion {#sec:discussion}

## 20.1 Technical Characteristics

In total, with our stated target of 1,023 validators and three validators per core, along with requiring a mean of ten audits per validator per timeslot, and thus 30 audits per work-report, JAM is capable of trustlessly processing and integrating 341 work-packages per timeslot.

We assume node hardware is a modern 16 core [cpu]{.smallcaps} with 64[gb]{.smallcaps} [ram]{.smallcaps}, 8[tb]{.smallcaps} secondary storage and 0.5[g]{.smallcaps}be networking.

Our performance models assume a rough split of [cpu]{.smallcaps} time as follows:

::: center
                                                  *Proportion*          
  ----------------------------------------------- --------------------- --
  Audits                                          $\nicefrac{10}{16}$   
  Merklization                                    $\nicefrac{1}{16}$    
  Block execution                                 $\nicefrac{2}{16}$    
  [Grandpa]{.smallcaps} and [Beefy]{.smallcaps}   $\nicefrac{1}{16}$    
  Erasure coding                                  $\nicefrac{1}{16}$    
  Networking & misc                               $\nicefrac{1}{16}$    
:::

Estimates for network bandwidth requirements are as follows:

::: center
  Throughput, [mb]{.smallcaps}/slot               *Tx*      *Rx*
  ----------------------------------------------- --------- ---------
  Guaranteeing                                    106       48
  Assuring                                        144       13
  Auditing                                        0         133
  Authoring                                       53        87
  [Grandpa]{.smallcaps} and [Beefy]{.smallcaps}   4         4
  **Total**                                       **304**   **281**
  **Implied bandwidth**, [m]{.smallcaps}b/s       **387**   **357**
:::

Thus, a connection able to sustain 500[m]{.smallcaps}b/s should leave a sufficient margin of error and headroom to serve other validators as well as some public connections, though the burstiness of block publication would imply validators are best to ensure that peak bandwidth is higher.

Under these conditions, we would expect an overall network-provided data availability capacity of 2[pb]{.smallcaps}, with each node dedicating at most $6$[tb]{.smallcaps} to availability storage.

Estimates for memory usage are as follows:

::: center
                    [gb]{.smallcaps}   
  ----------------- ------------------ -------------------------------------------
  Auditing          20                 2 $\times$ 10 [pvm]{.smallcaps} instances
  Block execution   2                  1 [pvm]{.smallcaps} instance
  State cache       40                 
  Misc              2                  
  **Total**         **64**             
:::

As a rough guide, each parachain has an average footprint of around 2[mb]{.smallcaps} in the Polkadot Relay chain; a 40[gb]{.smallcaps} state would allow 20,000 parachains' information to be retained in state.

What might be called the "virtual hardware" of a JAM core is essentially a regular [cpu]{.smallcaps} core executing at somewhere between 25% and 50% of regular speed for the whole six-second portion and which may draw and provide 2[mb]{.smallcaps}/s average in general-purpose [i/o]{.smallcaps} and utilize up to 2[gb]{.smallcaps} in [ram]{.smallcaps}. The [i/o]{.smallcaps} includes any trustless reads from the JAM chain state, albeit in the recent past. This virtual hardware also provides unlimited reads from a semi-static preimage-lookup database.

Each work-package may occupy this hardware and execute arbitrary code on it in six-second segments to create some result of at most 48[kb]{.smallcaps}. This work-result is then entitled to 10ms on the same machine, this time with no "external" [i/o]{.smallcaps}, but instead with full and immediate access to the JAM chain state and may alter the service(s) to which the results belong.

## 20.2 Illustrating Performance

In terms of pure processing power, the JAM machine architecture can deliver extremely high levels of homogeneous trustless computation. However, the core model of JAM is a classic parallelized compute architecture, and for solutions to be able to utilize the architecture well they must be designed with it in mind to some extent. Accordingly, until such use-cases appear on JAM with similar semantics to existing ones, it is very difficult to make direct comparisons to existing systems. That said, if we indulge ourselves with some assumptions then we can make some crude comparisons.

### 20.2.1 Comparison to Polkadot

Polkadot is at present capable of validating at most 80 parachains each doing one second of native computation and 5[mb]{.smallcaps} of [i/o]{.smallcaps} in every six. This corresponds to an aggregate compute performance of around 13x native [cpu]{.smallcaps} and a total 24-hour distributed availability of around 67[mb]{.smallcaps}/s. Accumulation is beyond Polkadot's capabilities and so not comparable.

For comparison, in our basic models, JAM should be capable of attaining around 85x the computation load of a single native [cpu]{.smallcaps} core and a distributed availability of 682[mb]{.smallcaps}/s.

### 20.2.2 Simple Transfers

We might also attempt to model a simple transactions-per-second amount, with each transaction requiring a signature verification and the modification of two account balances. Once again, until there are clear designs for precisely how this would work we must make some assumptions. Our most naive model would be to use the JAM cores (i.e. refinement) simply for transaction verification and account lookups. The JAM chain would then hold and alter the balances in its state. This is unlikely to give great performance since almost all the needed [i/o]{.smallcaps} would be synchronous, but it can serve as a basis.

A 12[mb]{.smallcaps} work-package can hold around 96k transactions at 128 bytes per transaction. However, a 48[kb]{.smallcaps} work-result could only encode around 6k account updates when each update is given as a pair of a 4 byte account index and 4 byte balance, resulting in a limit of 3k transactions per package, or 171k [tps]{.smallcaps} in total. It is possible that the eight bytes could typically be compressed by a byte or two, increasing maximum throughput a little. Our expectations are that state updates, with highly parallelized Merklization, can be done at between 500k and 1 million reads/write per second, implying around 250k-350k [tps]{.smallcaps}, depending on which turns out to be the bottleneck.

A more sophisticated model would be to use the JAM cores for balance updates as well as transaction verification. We would have to assume that state and the transactions which operate on them can be partitioned between work-packages with some degree of efficiency, and that the 12[mb]{.smallcaps} of the work-package would be split between transaction data and state witness data. Our basic models predict that a 32-bit account system paginated into $2^{10}$ accounts/page and 128 bytes per transaction could, assuming only around 1% of oraclized accounts were useful, average upwards of 1.4m[tps]{.smallcaps} depending on partitioning and usage characteristics. Partitioning could be done with a fixed fragmentation (essentially sharding state), a rotating partition pattern or a dynamic partitioning (which would require specialized sequencing).

Interestingly, we expect neither model to be bottlenecked in computation, meaning that transactions could be substantially more sophisticated, perhaps with more flexible cryptography or smart-contract functionality, without a significant impact on performance.

### 20.2.3 Computation Throughput

The [tps]{.smallcaps} metric does not lend itself well to measuring distributed systems' computational performance, so we now turn to another slightly more compute-focussed benchmark: the [evm]{.smallcaps}. The basic *YP* Ethereum network, now approaching a decade old, is probably the best known example of general purpose decentralized computation and makes for a reasonable yardstick. It is able to sustain a computation and [i/o]{.smallcaps} rate of 1.25M gas/sec, with a peak throughput of twice that. The [evm]{.smallcaps} gas metric was designed to be a time-proportional metric for predicting and constraining program execution. Attempting to determine a concrete comparison to [pvm]{.smallcaps} throughput is non-trivial and necessarily opinionated owing to the disparity between the two platforms, including word size, endianness, stack/register architecture and memory model. However, we will attempt to determine a reasonable range of values.

[Evm]{.smallcaps} gas does not directly translate into native execution as it also combines state reads and writes as well as transaction input data, implying it is able to process some combination of up to 595 storage reads, 57 storage writes and 1.25M computation-gas as well as 78[kb]{.smallcaps} input data in each second, trading one against the other.[^15] We cannot find any analysis of the typical breakdown between storage [i/o]{.smallcaps} and pure computation, so to make a very conservative estimate, we assume it does all four. In reality, we would expect it to be able to do on average of each.

Our experiments[^16] show that on modern, high-end consumer hardware with a high-quality [evm]{.smallcaps} implementation, we can expect somewhere between 100 and 500 gas/µs in throughput on pure-compute workloads (we specifically utilized Odd-Product, Triangle-Number and several implementations of the Fibonacci calculation). To make a conservative comparison to [pvm]{.smallcaps}, we propose transpilation of the [evm]{.smallcaps} code into [pvm]{.smallcaps} code and then re-execution of it under the Polka[vm]{.smallcaps} prototype.[^17]

To help estimate a reasonable lower-bound of [evm]{.smallcaps} gas/µs, e.g. for workloads which are more memory and [i/o]{.smallcaps} intensive, we look toward real-world permissionless deployments of the [evm]{.smallcaps} and see that the Moonbeam network, after correcting for the slowdown of executing within the recompiled WebAssembly platform on the somewhat conservative Polkadot hardware platform, implies a throughput of around 100 gas/µs. We therefore assert that in terms of computation, 1µs approximates to around 100-500 [evm]{.smallcaps} gas on modern high-end consumer hardware.[^18]

Benchmarking and regression tests show that the prototype [pvm]{.smallcaps} engine has a fixed preprocessing overhead of around 5ns/byte of program code and, for arithmetic-heavy tasks at least, a marginal factor of 1.6-2% compared to [evm]{.smallcaps} execution, implying an asymptotic speedup of around 50-60x. For machine code 1[mb]{.smallcaps} in size expected to take of the order of a second to compute, the compilation cost becomes only 0.5% of the overall time. [^19] For code not inherently suited to the 256-bit [evm]{.smallcaps} [isa]{.smallcaps}, we would expect substantially improved relative execution times on [pvm]{.smallcaps}, though more work must be done in order to gain confidence that these speed-ups are broadly applicable.

If we allow for preprocessing to take up to the same component within execution as the marginal cost (owing to, for example, an extremely large but short-running program) and for the [pvm]{.smallcaps} metering to imply a safety overhead of 2x to execution speeds, then we can expect a JAM core to be able to process the equivalent of around 1,500 [evm]{.smallcaps} gas/µs. Owing to the crudeness of our analysis we might reasonably predict it to be somewhere within a factor of three either way---i.e. 500-5,000 [evm]{.smallcaps} gas/µs.

JAM cores are each capable of 2[mb]{.smallcaps}/s bandwidth, which must include any state [i/o]{.smallcaps} and data which must be newly introduced (e.g. transactions). While writes come at comparatively little cost to the core, only requiring hashing to determine an eventual updated Merkle root, reads must be witnessed, with each one costing around 640 bytes of witness conservatively assuming a one-million entry binary Merkle trie. This would result in a maximum of a little over 3k reads/second/core, with the exact amount dependent upon how much of the bandwidth is used for newly introduced input data.

Aggregating everything across JAM, excepting accumulation which could add further throughput, numbers can be multiplied by 341 (with the caveat that each one's computation cannot interfere with any of the others' except through state oraclization and accumulation). Unlike for *roll-up chain* designs such as Polkadot and Ethereum, there is no need to have persistently fragmented state. Smart-contract state may be held in a coherent format on the JAM chain so long as any updates are made through the 8[kb]{.smallcaps}/core/sec work-results, which would need to contain only the hashes of the altered contracts' state roots.

Under our modelling assumptions, we can therefore summarize:

::: center
                                       Eth. L1                          JAM Core                         JAM
  ------------------------------------ -------------------------------- -------------------------------- ----------------------------------
  Compute ([evm]{.smallcaps} gas/µs)   $1.25^\dagger$                   500-5,000                        0.15-1.5[m]{.smallcaps}
  State writes (s$^{-1}$)              $57^\dagger$                     n/a                              n/a
  State reads (s$^{-1}$)               $595^\dagger$                    4[k]{.smallcaps}${}^\ddagger$    1.4[m]{.smallcaps}${}^\ddagger$
  Input data (s$^{-1}$)                78[kb]{.smallcaps}${}^\dagger$   2[mb]{.smallcaps}${}^\ddagger$   682[mb]{.smallcaps}${}^\ddagger$
:::

What we can see is that JAM's overall predicted performance profile implies it could be comparable to many thousands of that of the basic Ethereum L1 chain. The large factor here is essentially due to three things: spacial parallelism, as JAM can host several hundred cores under its security apparatus; temporal parallelism, as JAM targets continuous execution for its cores and pipelines much of the computation between blocks to ensure a constant, optimal workload; and platform optimization by using a [vm]{.smallcaps} and gas model which closely fits modern hardware architectures.

It must however be understood that this is a provisional and crude estimation only. It is included only for the purpose of expressing JAM's performance in tangible terms. Specifically, it does not take into account:

-   that these numbers are based on real performance of Ethereum and performance modelling of JAM (though our models are based on real-world performance of the components);

-   any L2 scaling which may be possible with either JAM or Ethereum;

-   the state partitioning which uses of JAM would imply;

-   the as-yet unfixed gas model for the [pvm]{.smallcaps};

-   that [pvm]{.smallcaps}/[evm]{.smallcaps} comparisons are necessarily imprecise;

-   (${}^\dagger$) all figures for Ethereum L1 are drawn from the same resource: on average each figure will be only $\nicefrac{1}{4}$ of this maximum.

-   (${}^\ddagger$) the state reads and input data figures for JAM are drawn from the same resource: on average each figure will be only $\nicefrac{1}{2}$ of this maximum.

We leave it as further work for an empirical analysis of performance and an analysis and comparison between JAM and the aggregate of a hypothetical Ethereum ecosystem which included some maximal amount of L2 deployments together with full Dank-sharding and any other additional consensus elements which they would require. This, however, is out of scope for the present work.

# 21 Conclusion {#sec:conclusion}

We have introduced a novel computation model which is able to make use of pre-existing crypto-economic mechanisms in order to deliver major improvements in scalability without causing persistent state-fragmentation and thus sacrificing overall cohesion. We call this overall pattern collect-refine-join-accumulate. Furthermore, we have formally defined the on-chain portion of this logic, essentially the join-accumulate portion. We call this protocol the JAM chain.

We argue that the model of JAM provides a novel "sweet spot", allowing for massive amounts of computation to be done in secure, resilient consensus compared to fully-synchronous models, and yet still have strict guarantees about both timing and integration of the computation into some singleton state machine unlike persistently fragmented models.

## 21.1 Further Work

While we are able to estimate theoretical computation possible given some basic assumptions and even make broad comparisons to existing systems, practical numbers are invaluable. We believe the model warrants further empirical research in order to better understand how these theoretical limits translate into real-world performance. We feel a proper cost analysis and comparison to pre-existing protocols would also be an excellent topic for further work.

We can be reasonably confident that the design of JAM allows it to host a service under which Polkadot *parachains* could be validated, however further prototyping work is needed to understand the possible throughput which a [pvm]{.smallcaps}-powered metering system could support. We leave such a report as further work. Likewise, we have also intentionally omitted details of higher-level protocol elements including cryptocurrency, coretime sales, staking and regular smart-contract functionality.

A number of potential alterations to the protocol described here are being considered in order to make practical utilization of the protocol easier. These include:

-   Synchronous calls between services in accumulate.

-   Restrictions on the `transfer` function in order to allow for substantial parallelism over accumulation.

-   The possibility of reserving substantial additional computation capacity during accumulate under certain conditions.

-   Introducing Merklization into the Work Package format in order to obviate the need to have the whole package downloaded in order to evaluate its authorization.

The networking protocol is also left intentionally undefined at this stage and its description must be done in a follow-up proposal.

Validator performance is not presently tracked on-chain. We do expect this to be tracked on-chain in the final revision of the JAM protocol, but its specific format is not yet certain and it is therefore omitted at present.

# 22 Acknowledgements

Much of this present work is based in large part on the work of others. The Web3 Foundation research team and in particular Alistair Stewart and Jeff Burdges are responsible for [Elves]{.smallcaps}, the security apparatus of Polkadot which enables the possibility of in-core computation for JAM. The same team is responsible for Sassafras, [Grandpa]{.smallcaps} and [Beefy]{.smallcaps}.

Safrole is a mild simplification of Sassafras and was made under the careful review of Davide Galassi and Alistair Stewart.

The original CoreJam [rfc]{.smallcaps} was refined under the review of Bastian Köcher and Robert Habermeier and most of the key elements of that proposal have made their way into the present work.

The [pvm]{.smallcaps} is a formalization of a partially simplified *PolkaVM* software prototype, developed by Jan Bujak. Cyrill Leutwiler contributed to the empirical analysis of the [pvm]{.smallcaps} reported in the present work.

The *PolkaJam* team and in particular Arkadiy Paronyan, Emeric Chevalier and Dave Emett have been instrumental in the design of the lower-level aspects of the JAM protocol, especially concerning Merklization and [i/o]{.smallcaps}.

Numerous contributors to the repository since publication have helped correct errors. Thank you to all.

And, of course, thanks to the awesome Lemon Jelly, a.k.a. Fred Deakin and Nick Franglen, for three of the most beautiful albums ever produced, the cover art of the first of which was inspiration for this paper's background art.
:::

# A Polkadot Virtual Machine {#sec:virtualmachine}

## A.1 Basic Definition {#basic-definition}

We declare the general [pvm]{.smallcaps} function $\Psi$. We assume a single-step invocation function define $\Psi_1$ and define the full [pvm]{.smallcaps} recursively as a sequence of such mutations up until the single-step mutation results in a halting condition. We additionally define the function $\text{deblob}$ which extracts the instruction data, opcode bitmask and dynamic jump table from a [pvm]{.smallcaps} program blob, validates its structure, and verifies whether the given $\imath$ is a valid instruction counter location within the program: $$\begin{aligned}
  \Psi&\colon \abracegroup{
    \tuple{\blob, \pvmreg, \gas, \bool, \sequence[13]{\pvmreg}, \ram} &\to \tuple{\set{\halt, \panic, \oog} \cup \set{\fault, \host} \times \pvmreg, \pvmreg, \gas, \bool, \sequence[13]{\pvmreg}, \ram}\\
    \tup{\pvmNblob, \imath, \gascounter, \gaschargedflag, \registers, {\memory}} &\mapsto \begin{cases}
      \Psi(\pvmNblob, \imath', \gascounter', \gaschargedflag', \registers', {\memory}') &\when \varepsilon = \blacktriangleright\\
      \tup{\varepsilon, 0, \gascounter', \bot, \registers', {\memory}'} &\when \varepsilon \in \set{ \panic, \halt }\\
      \tup{\varepsilon, \imath, \gascounter', \gaschargedflag', \registers, {\memory}} &\otherwise
    \end{cases} \\
    \where \tup{\varepsilon, \imath', \gascounter', \gaschargedflag', \registers', {\memory}'} &= \begin{cases}
      \Psi_1(\mathbf{c}, \mathbf{k}, \mathbf{j}, \imath, \gascounter, \gaschargedflag, \registers, {\memory}) &\when \tup{\mathbf{c}, \mathbf{k}, \mathbf{j}} = \text{deblob}(\pvmNblob, \imath) \\
      \tup{\panic, \imath, \gascounter, \gaschargedflag, \registers, {\memory}} &\otherwise
    \end{cases}
  }\\
  \label{eq:deblob}
  \text{deblob}&\colon\abracegrouptwo{
    (\blob, \pvmreg) &\to \tuple{\blob, \bitstring, \sequence{\pvmreg}} \cup \error \\
    (\pvmNblob, \imath) &\mapsto \begin{cases}
      \tup{\mathbf{c}, \mathbf{k}, \mathbf{j}} &\when \exists!\,\mathbf{c} \in \blob[:\Cpvmmaxcodesize], \mathbf{k} \in \bitstring, \mathbf{j} \in \sequence[:\Cpvmmaxjumptableentries]{\pvmreg} :\\
      &\quad \pvmNblob = \encode{\len{\mathbf{j}}} \concat \encode[1]{z} \concat \encode{\len{\mathbf{c}}} \concat \encode[z]{\mathbf{j}} \concat \encode{\mathbf{c}} \concat \encode{\mathbf{k}}\,,\ z \le 4 \land \mathfrak{v}_{\text{blob}}(\mathbf{c}, \mathbf{k}, 0) \land \mathfrak{v}_{\text{inst}}(\mathbf{c}, \mathbf{k}, \imath) \\
      \error &\otherwise
    \end{cases} \\
  }{
    \\[0.2pt]
    \where \mathfrak{v}_{\text{blob}}\colon&\abracegroup{
      \tuple{\blob, \bitstring, \pvmreg} &\to \bool \\
      (\mathbf{c}, \mathbf{k}, \imath) &\mapsto \begin{cases}
        \top &\when \imath > 0 \land \imath = \len{\mathbf{k}}\\
        \bot &\otherwhen \imath + 1 + \text{skip}(\imath) = \len{\mathbf{k}} \land \mathbf{c}_\imath \not\in T\\
        \mathfrak{v}_{\text{blob}}(\mathbf{c}, \mathbf{k}, \imath + 1 + \text{skip}(\imath)) &\otherwhen \mathfrak{v}_{\text{inst}}(\mathbf{c}, \mathbf{k}, \imath)\\
        \bot &\otherwise
      \end{cases}
    }\\
    \mathfrak{v}_{\text{inst}}\colon&\abracegroup{
      \tuple{\blob, \bitstring, \pvmreg} &\to \bool \\
      (\mathbf{c}, \mathbf{k}, \imath) &\mapsto \len{\mathbf{k}} = \len{\mathbf{c}} \land \imath < \len{\mathbf{k}} \land \mathbf{k}_{\imath} = 1 \land \mathbf{c}_\imath \in U
    }\\
    \\[0.2pt]
    &U\text{ and }T\text{ are described in sec. \ref{sec:basicblocks}, and \emph{skip} in eq. \ref{eq:skip}}
  }\end{aligned}$$

The [pvm]{.smallcaps} exit reason $\varepsilon \in \set{\halt, \panic, \oog} \cup \set{\fault, \host} \times \pvmreg$ may be one of regular halt $\halt$, panic $\panic$ or out-of-gas $\oog$, or alternatively a host-call $\host$, in which the host-call identifier is associated, or page-fault $\fault$ in which case the address into [ram]{.smallcaps} is associated.

In the case of a final halt, either through panic or success, the instruction counter returned is zero. In all other cases, the return value of the instruction counter indexes the one *which caused the exit to happen* and the machine state represents the prior state of said instruction, thus ensuring *de facto* consistency. In order to continue beyond these exit cases, some environmental factor must be adjusted; for a page-fault, [ram]{.smallcaps} must be changed, for a gas-underflow, more gas must be supplied and for a host-call, the instruction-counter must be incremented and the relevant host-call state-transition performed.

## A.2 Instructions, Opcodes and Skip-distance {#sec:programdecoding}

The [pvm]{.smallcaps} program blob $\pvmNblob$ is split into a series of octets which make up the *instruction data* $\mathbf{c}$ and the *opcode bitmask* $\mathbf{k}$ as well as the *dynamic jump table*, $\mathbf{j}$. The former two imply an instruction sequence, and by extension a *basic-block sequence*, itself a sequence of indices of the instructions which follow a *block-termination* instruction.

The latter, dynamic jump table, is a sequence of indices into the instruction data blob and is indexed into when dynamically-computed jumps are taken. It is encoded as a sequence of natural numbers (i.e. non-negative integers) each encoded with the same length in octets. This length, term $z$ above, is itself encoded prior.

The [pvm]{.smallcaps} counts instructions in octet terms (rather than in terms of instructions) and it is thus necessary to define which octets represent the beginning of an instruction, i.e. the opcode octet, and which do not. This is the purpose of $\mathbf{k}$, the instruction-opcode bitmask. We assert that the length of the bitmask is equal to the length of the instruction blob.

We define the Skip function $\text{skip}$ which provides the number of octets, minus one, to the next instruction's opcode, given the index of instruction's opcode index into $\mathbf{c}$ (and by extension $\mathbf{k}$): $$\label{eq:skip}
  \text{skip}\colon\abracegroup{
    \N &\to \N\\
    i &\mapsto \min(24,\ j \in \N : \tup{\mathbf{k} \concat \sq{1, 1, \dots}}_{i + 1 + j} = 1)
  }$$

The Skip function appends $\mathbf{k}$ with a sequence of set bits in order to ensure a well-defined result for the final instruction $\text{skip}(\len{\mathbf{c}} - 1)$.

Given some instruction-index $i$, its opcode is readily expressed as $\mathbf{c}_i$ and the distance in octets to move forward to the next instruction is $1 + \text{skip}(i)$. However, each instruction's "length" (defined as the number of contiguous octets starting with the opcode which are needed to fully define the instruction's semantics) is left implicit though limited to being at most 16.

We define $\zeta$ as being equivalent to the instructions $\mathbf{c}$ except with an indefinite sequence of zeroes suffixed to ensure that no out-of-bounds access is possible. This effectively defines any otherwise-undefined arguments to the final instruction and ensures that a trap will occur if the program counter passes beyond the program code. Formally: $$\label{eq:instructions}
  \zeta\equiv \mathbf{c} \concat \sq{0, 0, \dots}$$

## A.3 Basic Blocks and Termination Instructions {#sec:basicblocks}

Instructions of the following opcodes are considered basic-block termination instructions; other than $\token{trap}$ & $\token{fallthrough}$, they correspond to instructions which may define the instruction-counter to be something other than its prior value plus the instruction's skip amount:

-   Trap and fallthrough: $\token{trap}$ , $\token{fallthrough}$

-   Jumps: $\token{jump}$ , $\token{jump\_ind}$

-   Load-and-Jumps: $\token{load\_imm\_jump}$ , $\token{load\_imm\_jump\_ind}$

-   Branches: $\token{branch\_eq}$ , $\token{branch\_ne}$ , $\token{branch\_ge\_u}$ , $\token{branch\_ge\_s}$ , $\token{branch\_lt\_u}$ , $\token{branch\_lt\_s}$ , $\token{branch\_eq\_imm}$ , $\token{branch\_ne\_imm}$

-   Immediate branches: $\token{branch\_lt\_u\_imm}$ , $\token{branch\_lt\_s\_imm}$ , $\token{branch\_le\_u\_imm}$ , $\token{branch\_le\_s\_imm}$ , $\token{branch\_ge\_u\_imm}$ , $\token{branch\_ge\_s\_imm}$ , $\token{branch\_gt\_u\_imm}$ , $\token{branch\_gt\_s\_imm}$

We denote this set, as opcode indices rather than names, as $T$, which is a subset of all valid opcode indices $U$. We define the instruction opcode indices denoting the beginning of basic-blocks as $\varpi$: $$\varpi\equiv \left(\set{0} \cup \set{\build{n + 1 + \text{skip}(n)}{n \in \Nmax{\len{\mathbf{c}}} \wedge \mathbf{k}\sub{n} = 1 \wedge \mathbf{c}\sub{n} \in T}}\right) \cap \set{\build{n}{\mathbf{k}\sub{n} = 1 \wedge \mathbf{c}\sub{n} \in U}}$$

For convenience we will define function $\mathfrak{L}$ which represents the start of a basic block for any $\imath$ within that basic block. Formally:

$$\mathfrak{L}\colon \abracegroup{
    \pvmreg &\to \pvmreg\\
    \imath &\mapsto \max(j \in \varpi: j \le \imath)
  }$$

## A.4 Single-Step State Transition {#single-step-state-transition}

We must now define the single-step [pvm]{.smallcaps} state-transition function $\Psi_1$: $$\Psi_1\colon \abracegroup{
    \tuple{\blob, \bitstring, \sequence{\pvmreg}, \pvmreg, \gas, \bool, \sequence[13]{\pvmreg}, \ram} &\to \tuple{\set{\panic, \halt, \blacktriangleright} \cup \set{\fault, \host} \times \pvmreg, \pvmreg, \gas, \bool, \sequence[13]{\pvmreg}, \ram}\\
    \tup{\pvmNblob, \mathbf{k}, \mathbf{j}, \imath, \gascounter, \gaschargedflag, \registers, {\memory}} &\mapsto \tup{\varepsilon^*, \imath^*, \gascounter^*, \gaschargedflag^*, \registers^*, {\memory}^*}
  }$$

On the very first step of execution, and every time the execution enters a new basic block or jumps back to the beginning of the current basic block, the gas counter of the machine is updated according to the gas cost function $\gascounter^{\Delta}$ ([\[eq:gascostforblock\]](#eq:gascostforblock){reference-type="ref" reference="eq:gascostforblock"}) of the target basic block. No instruction is allowed to execute within a basic block unless the gas cost for the entire basic block has been charged in advance. In case there's not enough gas remaining to cover the full gas cost, the execution is interrupted and the gas counter remains unchanged. Formally:

$$\tup{\varepsilon^{\gascounter}, \gascounter^*, \gaschargedflag'} = \begin{cases}
    \tup{\blacktriangleright, \gascounter, \top} &\when \gaschargedflag = \top \\
    \tup{\blacktriangleright, \gascounter - \gascounter^{\Delta}(\mathbf{c}, \mathbf{k}, \mathfrak{L}(\imath)), \top} &\otherwhen \gascounter \ge \gascounter^{\Delta}(\mathbf{c}, \mathbf{k}, \mathfrak{L}(\imath)) \\
    \tup{\oog, \gascounter, \bot} &\otherwise
  \end{cases}$$

During the course of executing instructions [ram]{.smallcaps} may be accessed. When an index of [ram]{.smallcaps} below $2^{16}$ is required, the machine always panics immediately without further changes to its state regardless of the apparent (in)accessibility of the value. Otherwise, should the given index of [ram]{.smallcaps} not be accessible then machine state remains unchanged and the exit reason is a fault with the lowest inaccessible *page address* to be read. Similarly, where [ram]{.smallcaps} must be mutated and yet mutable access is not possible, then machine state is unchanged, and the exit reason is a fault with the lowest page address to be written which is inaccessible.

Formally, let $\mathbf{r}$ and $\mathbf{w}$ be the set of indices by which ${\memory}$ must be subscripted for inspection and mutation respectively in order to calculate the result of $\Psi_1$. We define the memory-access exceptional execution state $\varepsilon^\mu$ as following: $$\begin{aligned}
    \varepsilon^{\mu} &= \begin{cases}
      \blacktriangleright&\when \mathbf{x} = \emptyset \\
      \panic &\when \min(\mathbf{x}) \bmod 2^{32} < 2^{16} \\
      \fault \times \Cpvmpagesize\floor{\min(\mathbf{x}) \bmod 2^{32} \div \Cpvmpagesize} &\otherwise
    \end{cases}\\
    \where \mathbf{x} &= \set{\build{x}{x \in \mathbf{r} \wedge x \bmod 2^{32} \not\in \readable{\memory}\ \vee\ x \in \mathbf{w} \wedge x \bmod 2^{32} \not\in \writable{\memory}}}
  \end{aligned}$$

We define the final execution state, the value of the instruction counter, the values of the registers and the memory as follows: $$\begin{aligned}
  \tup{\varepsilon^*, \imath^*, \registers^*, {\memory}^*} &= \begin{cases}
    \tup{\varepsilon^{\gascounter}, \imath, \registers, {\memory}} &\when \varepsilon^{\gascounter} \neq \blacktriangleright\\
    \tup{\varepsilon^{\mu}, \imath, \registers, {\memory}} &\otherwhen \varepsilon^{\mu} \neq \blacktriangleright\\
    \tup{\varepsilon, \imath', \registers', {\memory}'} &\otherwise
  \end{cases}\end{aligned}$$

We also have to adjust the state based on the executed instruction, to force a gas charge on the next step when necessary: $$\gaschargedflag^* = \begin{cases}
    \bot &\when \gaschargedflag' = \bot \lor (\mathbf{c}_\imath \in T \land \varepsilon^* \in \set{\blacktriangleright} \cup \set{\host} \times \pvmreg) \\
    \top &\otherwise
  \end{cases}$$

We define $\varepsilon$ together with the posterior values of regular execution (denoted as prime) of each of the items of the machine state as being in accordance with the table below. When transitioning machine state for an instruction, a number of conditions typically hold true and instructions are defined essentially by their exceptions to these rules. Specifically, the machine does not halt, the instruction counter increments by one and [ram]{.smallcaps} & registers are unchanged. Formally: $$\varepsilon = \blacktriangleright,\quad \imath' = \imath + 1 + \text{skip}(\imath),\quad \registers' = \registers,\quad{\memory}' = {\memory}\qquad\text{except as indicated}$$

We define signed/unsigned transitions for various octet widths: $$\begin{aligned}
  \label{eq:signedfunc}
  \signfunc{n \in \N}&\colon\abracegroup{
    \Nbits{8n} &\to \Z_{-2^{8n-1}\dots2^{8n-1}}\\
    a &\mapsto \begin{cases}
      a &\when a < 2^{8n-1} \\
      a -\ 2^{8n} &\otherwise
    \end{cases}
  }\\
  \unsignfunc{n \in \N}&\colon\abracegroup{
    \Z_{-2^{8n-1}\dots2^{8n-1}} &\to \Nbits{8n}\\
    a &\mapsto (2^{8n} + a) \bmod 2^{8n}
  }\\
  \label{eq:bitsfunc}
  \fnoctetstobits_{n\in\N}&\colon\abracegroup{
    \Nbits{8n} &\to \bitstring[8n]\\
    x &\mapsto \mathbf{y}: \forall i \in \Nmax{8n} : \mathbf{y}\subb{i} \Leftrightarrow \ffrac{x}{2^i}\bmod 2
  }\\
  \fnoctetstobits_{n\in\N}^{-1}&\colon\abracegroup{
    \bitstring[8n] &\to \Nbits{8n}\\
    \mathbf{x} &\mapsto y: \sum_{i \in \Nmax{8n}} \mathbf{x}\sub{i} \cdot 2^i
  }\\
  \label{eq:revbitsfunc}
  \overleftarrow{\fnoctetstobits}_{n\in\N}&\colon\abracegroup{
    \Nbits{8n} &\to \bitstring[8n]\\
    x &\mapsto \mathbf{y}: \forall i \in \Nmax{8n} : \mathbf{y}[8n - 1 - i] \Leftrightarrow \ffrac{x}{2^i}\bmod 2
  }\\
  \overleftarrow{\fnoctetstobits}_{n\in\N}^{-1}&\colon\abracegroup{
    \bitstring[8n] &\to \Nbits{8n}\\
    \mathbf{x} &\mapsto y: \sum_{i \in \Nmax{8n}} \mathbf{x}\sub{8n - 1 - i} \cdot 2^i
  }\end{aligned}$$

Immediate arguments are encoded in little-endian format with the most-significant bit being the sign bit. They may be compactly encoded by eliding more significant octets. Elided octets are assumed to be zero if the [msb]{.smallcaps} of the value is zero, and 255 otherwise. This allows for compact representation of both positive and negative encoded values. We thus define the signed extension function operating on an input of $n$ octets as $\fnsext{n}$: $$\begin{aligned}
\label{eq:signedextension}
  \fnsext{n \in \set{0, 1, 2, 3, 4, 8}}\colon\abracegroup{
    \Nbits{8n} &\to \pvmreg\\
    x &\mapsto x + \ffrac{x}{2^{8n-1}}(2^{64}-2^{8n})
  }\end{aligned}$$

Any alterations of the program counter stemming from an unconditional static jump must be to the start of a basic block or else a panic occurs. Formally: $$\token{sjump}(b) \implies \tup{\varepsilon, \imath'} = \begin{cases}
    \tup{\panic, \imath} &\when b \not\in \varpi\\
    \tup{\blacktriangleright, b} &\otherwise
  \end{cases}$$

Similarly, conditional jumps are valid if and only if both branches point to the start of a basic block (regardless of whether a branch is taken), otherwise a panic occurs: $$\token{branch}(b, C) \implies \tup{\varepsilon, \imath'} = \begin{cases}
    \tup{\panic, \imath} &\when b \not\in \varpi\lor \imath + 1 + \text{skip}(\imath) \not\in \varpi\\
    \tup{\blacktriangleright, \imath + 1 + \text{skip}(\imath)} &\otherwhen \lnot C \\
    \tup{\blacktriangleright, b} &\otherwise
  \end{cases}$$

Jumps whose next instruction is dynamically computed must use an address which may be indexed into the jump-table $\mathbf{j}$. Through a quirk of tooling[^20], we define the dynamic address required by the instructions as the jump table index incremented by one and then multiplied by our jump alignment factor $\Cpvmdynaddralign = 2$.

As with other irregular alterations to the program counter, target code index must be the start of a basic block or else a panic occurs. Formally: $$\label{eq:jumptablealignment}
  \token{djump}(a) \implies \tup{\varepsilon, \imath'} = \begin{cases}
    \tup{\halt, \imath} &\when a = 2^{32} - 2^{16}\\
    \tup{\panic, \imath} &\otherwhen a = 0 \vee a > \len{\mathbf{j}}\cdot\Cpvmdynaddralign \vee a \bmod \Cpvmdynaddralign \ne 0 \vee \mathbf{j}_{(\nicefrac{a}{\Cpvmdynaddralign}) - 1} \not\in \varpi\\
    (\blacktriangleright, \mathbf{j}_{(\nicefrac{a}{\Cpvmdynaddralign}) - 1}) &\otherwise
  \end{cases}$$

## A.5 Instruction Tables {#sec:instructiontables}

We assume the skip length $\ell$ is well-defined: $$\ell \equiv \text{skip}(\imath)$$

### A.5.1 Instructions without Arguments {#instructions-without-arguments}

  ----------- -- ---------------------------------------------------
  0              $\varepsilon = \panic$
  (lr)1-3 1      $\token{sjump}(\imath + 1 + \text{skip}(\imath))$
  (lr)1-3 2      
  ----------- -- ---------------------------------------------------

### A.5.2 Instructions with Arguments of One Immediate {#instructions-with-arguments-of-one-immediate}

$$\begin{aligned}
  \using l_X = \min(4, \ell) \,,\quad
  \nu_X \equiv \sext{l_X}{\decode[l_X]{\zeta\subrange{\imath+1}{l_X}}}
\end{aligned}$$

  ---- -- ------------------------------------
  10      $\varepsilon = \host \times \nu_X$
  ---- -- ------------------------------------

### A.5.3 Instructions with Arguments of One Register and One Extended Width Immediate {#instructions-with-arguments-of-one-register-and-one-extended-width-immediate}

$$\using r_A = \min(12, \zeta_{\imath+1} \bmod 16) \,,\quad
  {\registers}'_A \equiv {\registers}'_{r_A} \,,\quad
  \nu_X \equiv \decode[8]{\zeta\subrange{\imath+2}{8}}$$

  ---- -- ---------------------------
  20      ${\registers}'_A = \nu_X$
  ---- -- ---------------------------

### A.5.4 Instructions with Arguments of Two Immediates {#instructions-with-arguments-of-two-immediates}

$$\begin{aligned}
    \using l_X &= \min(4, \zeta_{\imath+1} \bmod 8) \,,\quad&
    \nu_X &\equiv \sext{l_X}{\decode[l_X]{\zeta\subrange{\imath+2}{l_X}}} \\
    \using l_Y &= \min(4, \max(0, \ell - l_X - 1)) \,,\quad&
    \nu_Y &\equiv \sext{l_Y}{\decode[l_Y]{\zeta\subrange{\imath+2+l_X}{l_Y}}}
\end{aligned}$$

  ------------ -- ---------------------------------------------------------------------------
  30              $\cyclic{{\memory}'}_{\nu_X} = \nu_Y \bmod 2^8$
  (lr)1-3 31      $\cyclic{{\memory}'}\subrange{\nu_X}{2} = \encode[2]{\nu_Y \bmod 2^{16}}$
  (lr)1-3 32      $\cyclic{{\memory}'}\subrange{\nu_X}{4} = \encode[4]{\nu_Y \bmod 2^{32}}$
  (lr)1-3 33      $\cyclic{{\memory}'}\subrange{\nu_X}{8} = \encode[8]{\nu_Y}$
  ------------ -- ---------------------------------------------------------------------------

### A.5.5 Instructions with Arguments of One Offset {#instructions-with-arguments-of-one-offset}

$$\begin{aligned}
  \using l_X = \min(4, \ell) \,,\quad
  \nu_X \equiv \imath + \signfunc{l_X}(\decode[l_X]{\zeta\subrange{\imath+1}{l_X}})
\end{aligned}$$

  ---- -- ------------------------
  40      $\token{sjump}(\nu_X)$
  ---- -- ------------------------

### A.5.6 Instructions with Arguments of One Register & One Immediate {#instructions-with-arguments-of-one-register-one-immediate}

$$\begin{aligned}
    \using r_A &= \min(12, \zeta_{\imath+1} \bmod 16) \,,\quad&
    {\registers}_A &\equiv {\registers}_{r_A} \,,\quad
    {\registers}'_A \equiv {\registers}'_{r_A} \\
    \using l_X &= \min(4, \max(0, \ell - 1)) \,,\quad&
    \nu_X &\equiv \sext{l_X}{\decode[l_X]{\zeta\subrange{\imath+2}{l_X}}}
\end{aligned}$$

  ------------ -- ------------------------------------------------------------------------------------
  50              $\token{djump}(({\registers}_A + \nu_X) \bmod 2^{32})$
  (lr)1-3 51      ${\registers}'_A = \nu_X$
  (lr)1-3 52      ${\registers}'_A = \cyclic{{\memory}}_{\nu_X}$
  (lr)1-3 53      ${\registers}'_A = \sext{1}{\cyclic{{\memory}}_{\nu_X}}$
  (lr)1-3 54      ${\registers}'_A = \decode[2]{\cyclic{{\memory}}\subrange{\nu_X}{2}}$
  (lr)1-3 55      ${\registers}'_A = \sext{2}{\decode[2]{\cyclic{{\memory}}\subrange{\nu_X}{2}}}$
  (lr)1-3 56      ${\registers}'_A = \decode[4]{\cyclic{{\memory}}\subrange{\nu_X}{4}}$
  (lr)1-3 57      ${\registers}'_A = \sext{4}{\decode[4]{\cyclic{{\memory}}\subrange{\nu_X}{4}}}$
  (lr)1-3 58      ${\registers}'_A = \decode[8]{\cyclic{{\memory}}\subrange{\nu_X}{8}}$
  (lr)1-3 59      $\cyclic{{\memory}'}_{\nu_X} = {\registers}_A \bmod 2^8$
  (lr)1-3 60      $\cyclic{{\memory}'}\subrange{\nu_X}{2} = \encode[2]{{\registers}_A \bmod 2^{16}}$
  (lr)1-3 61      $\cyclic{{\memory}'}\subrange{\nu_X}{4} = \encode[4]{{\registers}_A \bmod 2^{32}}$
  (lr)1-3 62      $\cyclic{{\memory}'}\subrange{\nu_X}{8} = \encode[8]{{\registers}_A}$
  ------------ -- ------------------------------------------------------------------------------------

### A.5.7 Instructions with Arguments of One Register & Two Immediates {#instructions-with-arguments-of-one-register-two-immediates}

$$\begin{aligned}
    \using r_A &= \min(12, \zeta_{\imath+1} \bmod 16) \,,\quad&
    {\registers}_A &\equiv {\registers}_{r_A} \,,\quad
    {\registers}'_A \equiv {\registers}'_{r_A} \\
    \using l_X &= \min(4, \ffrac{\zeta_{\imath+1}}{16} \bmod 8) \,,\quad&
    \nu_X &= \sext{l_X}{\decode[l_X]{\zeta\subrange{\imath+2}{l_X}}} \\
    \using l_Y &= \min(4, \max(0, \ell - l_X - 1)) \,,\quad&
    \nu_Y &= \sext{l_Y}{\decode[l_Y]{\zeta\subrange{\imath+2+l_X}{l_Y}}}
\end{aligned}$$

  ------------ -- --------------------------------------------------------------------------------------------
  70              $\cyclic{{\memory}'}_{{\registers}_A + \nu_X} = \nu_Y \bmod 2^8$
  (lr)1-3 71      $\cyclic{{\memory}'}\subrange{{\registers}_A + \nu_X}{2} = \encode[2]{\nu_Y \bmod 2^{16}}$
  (lr)1-3 72      $\cyclic{{\memory}'}\subrange{{\registers}_A + \nu_X}{4} = \encode[4]{\nu_Y \bmod 2^{32}}$
  (lr)1-3 73      $\cyclic{{\memory}'}\subrange{{\registers}_A + \nu_X}{8} = \encode[8]{\nu_Y}$
  ------------ -- --------------------------------------------------------------------------------------------

### A.5.8 Instructions with Arguments of One Register, One Immediate and One Offset {#instructions-with-arguments-of-one-register-one-immediate-and-one-offset}

$$\begin{aligned}
      \using r_A &= \min(12, \zeta_{\imath+1} \bmod 16) \,,\quad&
      {\registers}_A &\equiv {\registers}_{r_A} \,,\quad
      {\registers}'_A \equiv {\registers}'_{r_A} \\
      \using l_X &= \min(4, \ffrac{\zeta_{\imath+1}}{16} \bmod 8) \,,\quad&
      \nu_X &= \sext{l_X}{\decode[l_X]{\zeta\subrange{\imath+2}{l_X}}} \\
      \using l_Y &= \min(4, \max(0, \ell - l_X - 1)) \,,\quad&
      \nu_Y &= \imath + \signfunc{l_Y}(\decode[l_Y]{\zeta\subrange{\imath+2+l_X}{l_Y}})
  \end{aligned}$$

  ------------ -- ---------------------------------------------------------------------
  80              $\token{sjump}(\nu_Y)\ ,\qquad {\registers}_A' = \nu_X$
  (lr)1-3 81      $\token{branch}(\nu_Y, {\registers}_A = \nu_X)$
  (lr)1-3 82      $\token{branch}(\nu_Y, {\registers}_A \ne \nu_X)$
  (lr)1-3 83      $\token{branch}(\nu_Y, {\registers}_A < \nu_X)$
  (lr)1-3 84      $\token{branch}(\nu_Y, {\registers}_A \le \nu_X)$
  (lr)1-3 85      $\token{branch}(\nu_Y, {\registers}_A \ge \nu_X)$
  (lr)1-3 86      $\token{branch}(\nu_Y, {\registers}_A > \nu_X)$
  (lr)1-3 87      $\token{branch}(\nu_Y, \signed{{\registers}_A} < \signed{\nu_X})$
  (lr)1-3 88      $\token{branch}(\nu_Y, \signed{{\registers}_A} \le \signed{\nu_X})$
  (lr)1-3 89      $\token{branch}(\nu_Y, \signed{{\registers}_A} \ge \signed{\nu_X})$
  (lr)1-3 90      $\token{branch}(\nu_Y, \signed{{\registers}_A} > \signed{\nu_X})$
  ------------ -- ---------------------------------------------------------------------

### A.5.9 Instructions with Arguments of Two Registers {#instructions-with-arguments-of-two-registers}

$$\begin{aligned}
  \using r_D &= \min(12, (\zeta_{\imath+1}) \bmod 16) \,,\quad&
  {\registers}_D &\equiv {\registers}_{r_D} \,,\quad
  {\registers}'_D \equiv {\registers}'_{r_D} \\
  \using r_A &= \min(12, \ffrac{\zeta_{\imath+1}}{16}) \,,\quad&
  {\registers}_A &\equiv {\registers}_{r_A} \,,\quad
  {\registers}'_A \equiv {\registers}'_{r_A} \\
\end{aligned}$$

  ------------- -- -----------------------------------------------------------------------------------------------------------------------------------------------------------------
  100              ${\registers}'_D = {\registers}_A$
  (lr)1-3 101      $\displaystyle{\registers}'_D = \sum_{i = 0}^{63}\fnoctetstobits_{8}({\registers}_A)\sub{i}$
  (lr)1-3 102      $\displaystyle{\registers}'_D = \sum_{i = 0}^{31}\fnoctetstobits_{4}({\registers}_A \bmod 2^{32})\sub{i}$
  (lr)1-3 103      $\displaystyle{\registers}'_D = \max(n \in \Nmax{65})\ \where \sum_{i = 0}^{i < n} \overleftarrow{\fnoctetstobits}_{8}({\registers}_A)\sub{i} = 0$
  (lr)1-3 104      $\displaystyle{\registers}'_D = \max(n \in \Nmax{33})\ \where \sum_{i = 0}^{i < n} \overleftarrow{\fnoctetstobits}_{4}({\registers}_A \bmod 2^{32})\sub{i} = 0$
  (lr)1-3 105      $\displaystyle{\registers}'_D = \max(n \in \Nmax{65})\ \where \sum_{i = 0}^{i < n} \fnoctetstobits_{8}({\registers}_A)\sub{i} = 0$
  (lr)1-3 106      $\displaystyle{\registers}'_D = \max(n \in \Nmax{33})\ \where \sum_{i = 0}^{i < n} \fnoctetstobits_{4}({\registers}_A \bmod 2^{32})\sub{i} = 0$
  (lr)1-3 107      ${\registers}'_D = \unsigned{\signedn{1}{{\registers}_A \bmod 2^8}}$
  (lr)1-3 108      ${\registers}'_D = \unsigned{\signedn{2}{{\registers}_A \bmod 2^{16}}}$
  (lr)1-3 109      ${\registers}'_D = {\registers}_A \bmod 2^{16}$
  (lr)1-3 110      $\forall i \in \N_8 : \encode[8]{{\registers}'_D}\sub{i} = \encode[8]{{\registers}_A}_{7-i}$
  ------------- -- -----------------------------------------------------------------------------------------------------------------------------------------------------------------

### A.5.10 Instructions with Arguments of Two Registers & One Immediate {#instructions-with-arguments-of-two-registers-one-immediate}

$$\begin{aligned}
  \using r_A &= \min(12, (\zeta_{\imath+1}) \bmod 16) \,,\quad&
  {\registers}_A &\equiv {\registers}_{r_A} \,,\quad
  {\registers}'_A \equiv {\registers}'_{r_A} \\
  \using r_B &= \min(12, \ffrac{\zeta_{\imath+1}}{16}) \,,\quad&
  {\registers}_B &\equiv {\registers}_{r_B} \,,\quad
  {\registers}'_B \equiv {\registers}'_{r_B} \\
  \using l_X &= \min(4, \max(0, \ell - 1)) \,,\quad&
  \nu_X &\equiv \sext{l_X}{\decode[l_X]{\zeta\subrange{\imath+2}{l_X}}}
\end{aligned}$$

  ------------- -- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  120              $\cyclic{{\memory}'}_{{\registers}_B + \nu_X} = {\registers}_A \bmod 2^8$
  (lr)1-3 121      $\cyclic{{\memory}'}\subrange{{\registers}_B + \nu_X}{2} = \encode[2]{{\registers}_A \bmod 2^{16}}$
  (lr)1-3 122      $\cyclic{{\memory}'}\subrange{{\registers}_B + \nu_X}{4} = \encode[4]{{\registers}_A \bmod 2^{32}}$
  (lr)1-3 123      $\cyclic{{\memory}'}\subrange{{\registers}_B + \nu_X}{8} = \encode[8]{{\registers}_A}$
  (lr)1-3 124      ${\registers}'_A = \cyclic{{\memory}}_{{\registers}_B + \nu_X}$
  (lr)1-3 125      ${\registers}'_A = \unsigned{\signedn{1}{\cyclic{{\memory}}_{{\registers}_B + \nu_X}}}$
  (lr)1-3 126      ${\registers}'_A = \decode[2]{\cyclic{{\memory}}\subrange{{\registers}_B + \nu_X}{2}}$
  (lr)1-3 127      ${\registers}'_A = \unsigned{\signedn{2}{\decode[2]{\cyclic{{\memory}}\subrange{{\registers}_B + \nu_X}{2}}}}$
  (lr)1-3 128      ${\registers}'_A = \decode[4]{\cyclic{{\memory}}\subrange{{\registers}_B + \nu_X}{4}}$
  (lr)1-3 129      ${\registers}'_A = \unsigned{\signedn{4}{\decode[4]{\cyclic{{\memory}}\subrange{{\registers}_B + \nu_X}{4}}}}$
  (lr)1-3 130      ${\registers}'_A = \decode[8]{\cyclic{{\memory}}\subrange{{\registers}_B + \nu_X}{8}}$
  (lr)1-3 131      ${\registers}'_A = \sext{4}{({\registers}_B + \nu_X) \bmod 2^{32}}$
  (lr)1-3 132      $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_A)\sub{i} = \fnoctetstobits_{8}({\registers}_B)\sub{i} \wedge \fnoctetstobits_{8}(\nu_X)\sub{i}$
  (lr)1-3 133      $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_A)\sub{i} = \fnoctetstobits_{8}({\registers}_B)\sub{i} \oplus \fnoctetstobits_{8}(\nu_X)\sub{i}$
  (lr)1-3 134      $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_A)\sub{i} = \fnoctetstobits_{8}({\registers}_B)\sub{i} \vee \fnoctetstobits_{8}(\nu_X)\sub{i}$
  (lr)1-3 135      ${\registers}'_A = \sext{4}{({\registers}_B \cdot \nu_X) \bmod 2^{32}}$
  (lr)1-3 136      ${\registers}'_A = {\registers}_B < \nu_X$
  (lr)1-3 137      ${\registers}'_A = \signed{{\registers}_B} < \signed{\nu_X}$
  (lr)1-3 138      ${\registers}'_A = \sext{4}{({\registers}_B \cdot 2^{\nu_X \bmod 32}) \bmod 2^{32}}$
  (lr)1-3 139      ${\registers}'_A = \sext{4}{\floor{{\registers}_B \bmod 2^{32} \div 2^{\nu_X \bmod 32}}}$
  (lr)1-3 140      ${\registers}'_A = \unsigned{\floor{\signedn{4}{{\registers}_B \bmod 2^{32} } \div 2^{\nu_X \bmod 32}}}$
  (lr)1-3 141      ${\registers}'_A = \sext{4}{(\nu_X + 2^{32} - {\registers}_B) \bmod 2^{32}}$
  (lr)1-3 142      ${\registers}'_A = {\registers}_B > \nu_X$
  (lr)1-3 143      ${\registers}'_A = \signed{{\registers}_B} > \signed{\nu_X}$
  (lr)1-3 144      ${\registers}'_A = \sext{4}{(\nu_X \cdot 2^{{\registers}_B \bmod 32}) \bmod 2^{32}}$
  (lr)1-3 145      ${\registers}'_A = \sext{4}{\floor{\nu_X \bmod 2^{32} \div 2^{{\registers}_B \bmod 32}}}$
  (lr)1-3 146      ${\registers}'_A = \unsigned{\floor{\signedn{4}{\nu_X \bmod 2^{32}} \div 2^{{\registers}_B \bmod 32}}}$
  (lr)1-3 147      ${\registers}'_A = \begin{cases}
                       \nu_X &\when {\registers}_B = 0\\
                       {\registers}_A &\otherwise
                     \end{cases}$
  (lr)1-3 148      ${\registers}'_A = \begin{cases}
                       \nu_X &\when {\registers}_B \ne 0\\
                       {\registers}_A &\otherwise
                     \end{cases}$
  (lr)1-3 149      ${\registers}'_A = ({\registers}_B + \nu_X) \bmod 2^{64}$
  (lr)1-3 150      ${\registers}'_A = ({\registers}_B \cdot \nu_X) \bmod 2^{64}$
  (lr)1-3 151      ${\registers}'_A = \sext{8}{({\registers}_B \cdot 2^{\nu_X \bmod 64}) \bmod 2^{64}}$
  (lr)1-3 152      ${\registers}'_A = \sext{8}{\floor{{\registers}_B \div 2^{\nu_X \bmod 64}}}$
  (lr)1-3 153      ${\registers}'_A = \unsigned{\floor{\signed{{\registers}_B} \div 2^{\nu_X \bmod 64}}}$
  (lr)1-3 154      ${\registers}'_A = (\nu_X + 2^{64} - {\registers}_B) \bmod 2^{64}$
  (lr)1-3 155      ${\registers}'_A = (\nu_X \cdot 2^{{\registers}_B \bmod 64}) \bmod 2^{64}$
  (lr)1-3 156      ${\registers}'_A = \floor{\nu_X \div 2^{{\registers}_B \bmod 64}}$
  (lr)1-3 157      ${\registers}'_A = \unsigned{\floor{\signed{\nu_X} \div 2^{{\registers}_B \bmod 64}}}$
  (lr)1-3 158      $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_A)\sub{i} = \fnoctetstobits_{8}({\registers}_B)_{(i + \nu_X) \bmod 64}$
  (lr)1-3 159      $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_A)\sub{i} = \fnoctetstobits_{8}(\nu_X)_{(i + {\registers}_B) \bmod 64}$
  (lr)1-3 160      ${\registers}'_A = \sext{4}{x} \ \where x \in \Nbits{32}, \forall i \in \Nmax{32} : \fnoctetstobits_{4}(x)\sub{i} = \fnoctetstobits_{4}({\registers}_B)_{(i + \nu_X) \bmod 32}$
  (lr)1-3 161      ${\registers}'_A = \sext{4}{x} \ \where x \in \Nbits{32}, \forall i \in \Nmax{32} : \fnoctetstobits_{4}(x)\sub{i} = \fnoctetstobits_{4}(\nu_X)_{(i + {\registers}_B) \bmod 32}$
  ------------- -- ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### A.5.11 Instructions with Arguments of Two Registers & One Offset {#instructions-with-arguments-of-two-registers-one-offset}

$$\begin{aligned}
    \using r_A &= \min(12, (\zeta_{\imath+1}) \bmod 16) \,,\quad&
    {\registers}_A &\equiv {\registers}_{r_A} \,,\quad
    {\registers}'_A \equiv {\registers}'_{r_A} \\
    \using r_B &= \min(12, \ffrac{\zeta_{\imath+1}}{16}) \,,\quad&
    {\registers}_B &\equiv {\registers}_{r_B} \,,\quad
    {\registers}'_B \equiv {\registers}'_{r_B} \\
    \using l_X &= \min(4, \max(0, \ell - 1)) \,,\quad&
    \nu_X &\equiv \imath + \signfunc{l_X}(\decode[l_X]{\zeta\subrange{\imath+2}{l_X}})
  \end{aligned}$$

  ------------- -- ------------------------------------------------------------------------------
  170              $\token{branch}(\nu_X, {\registers}_A = {\registers}_B)$
  (lr)1-3 171      $\token{branch}(\nu_X, {\registers}_A \ne {\registers}_B)$
  (lr)1-3 172      $\token{branch}(\nu_X, {\registers}_A < {\registers}_B)$
  (lr)1-3 173      $\token{branch}(\nu_X, \signed{{\registers}_A} < \signed{{\registers}_B})$
  (lr)1-3 174      $\token{branch}(\nu_X, {\registers}_A \ge {\registers}_B)$
  (lr)1-3 175      $\token{branch}(\nu_X, \signed{{\registers}_A} \ge \signed{{\registers}_B})$
  ------------- -- ------------------------------------------------------------------------------

### A.5.12 Instruction with Arguments of Two Registers and Two Immediates {#instruction-with-arguments-of-two-registers-and-two-immediates}

$$\begin{aligned}
    \using r_A &= \min(12, (\zeta_{\imath+1}) \bmod 16) \,,\quad&
    {\registers}_A &\equiv {\registers}_{r_A} \,,\quad
    {\registers}'_A \equiv {\registers}'_{r_A} \\
    \using r_B &= \min(12, \ffrac{\zeta_{\imath+1}}{16}) \,,\quad&
    {\registers}_B &\equiv {\registers}_{r_B} \,,\quad
    {\registers}'_B \equiv {\registers}'_{r_B} \\
    \using l_X &= \min(4, \zeta_{\imath+2} \bmod 8) \,,\quad&
    \nu_X &= \sext{l_X}{\decode[l_X]{\zeta\subrange{\imath+3}{l_X}}} \\
    \using l_Y &= \min(4, \max(0, \ell - l_X - 2)) \,,\quad&
    \nu_Y &= \sext{l_Y}{\decode[l_Y]{\zeta\subrange{\imath+3+l_X}{l_Y}}}
  \end{aligned}$$

  ----- -- -----------------------------------------------------------------
  180      $\token{djump}(({\registers}_B + \nu_Y) \bmod 2^{32}) \ ,\qquad
               {\registers}_A' = \nu_X$
  ----- -- -----------------------------------------------------------------

### A.5.13 Instructions with Arguments of Three Registers {#instructions-with-arguments-of-three-registers}

$$\begin{aligned}
  \using r_A &= \min(12, (\zeta_{\imath+1}) \bmod 16) \,,\quad&
  {\registers}_A &\equiv {\registers}_{r_A} \,,\quad
  {\registers}'_A \equiv {\registers}'_{r_A} \\
  \using r_B &= \min(12, \ffrac{\zeta_{\imath+1}}{16}) \,,\quad&
  {\registers}_B &\equiv {\registers}_{r_B} \,,\quad
  {\registers}'_B \equiv {\registers}'_{r_B} \\
  \using r_D &= \min(12, (\zeta_{\imath+2}) \bmod 16) \,,\quad&
  {\registers}_D &\equiv {\registers}_{r_D} \,,\quad
  {\registers}'_D \equiv {\registers}'_{r_D} \\
\end{aligned}$$

+:------------+:--+:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| 190         |   | ${\registers}'_D = \sext{4}{({\registers}_A + {\registers}_B) \bmod 2^{32}}$                                                                                                            |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 191 |   | ${\registers}'_D = \sext{4}{({\registers}_A + 2^{32} - ({\registers}_B \bmod 2^{32})) \bmod 2^{32}}$                                                                                    |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 192 |   | ${\registers}'_D = \sext{4}{({\registers}_A \cdot {\registers}_B) \bmod 2^{32}}$                                                                                                        |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 193 |   | ${\registers}'_D = \begin{cases}                                                                                                                                                        |
|             |   |     2^{64} - 1 &\when {\registers}_B \bmod 2^{32} = 0\\                                                                                                                                 |
|             |   |     \sext{4}{\floor{({\registers}_A \bmod 2^{32}) \div ({\registers}_B \bmod 2^{32})}} &\otherwise                                                                                      |
|             |   |   \end{cases}$                                                                                                                                                                          |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 194 |   | ${\registers}'_D = \begin{cases}                                                                                                                                                        |
|             |   |     2^{64} - 1 &\when b = 0\\                                                                                                                                                           |
|             |   |     \unsigned{a} &\when a = -2^{31} \wedge b = -1\\                                                                                                                                     |
|             |   |     \unsigned{\text{rtz}(a \div b)} &\otherwise \\[2pt]                                                                                                                                 |
|             |   |     \multicolumn{2}{l}{\quad \where a = \signedn{4}{{\registers}_A \bmod 2^{32}}\,,\ b = \signedn{4}{{\registers}_B \bmod 2^{32}}}\\                                                    |
|             |   |   \end{cases}$                                                                                                                                                                          |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 195 |   | ${\registers}'_D = \begin{cases}                                                                                                                                                        |
|             |   |     \sext{4}{{\registers}_A \bmod 2^{32}} &\when {\registers}_B \bmod 2^{32} = 0\\                                                                                                      |
|             |   |     \sext{4}{({\registers}_A \bmod 2^{32}) \bmod ({\registers}_B \bmod 2^{32})} &\otherwise                                                                                             |
|             |   |   \end{cases}$                                                                                                                                                                          |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 196 |   | ${\registers}'_D = \begin{cases}                                                                                                                                                        |
|             |   |     0 &\when a = -2^{31} \wedge b = -1 \\                                                                                                                                               |
|             |   |     \unsigned{\text{smod}(a, b)} &\otherwise \\[2pt]                                                                                                                                    |
|             |   |     \multicolumn{2}{l}{\quad \where a = \signedn{4}{{\registers}_A \bmod 2^{32}}\,,\ b = \signedn{4}{{\registers}_B \bmod 2^{32}}}\\                                                    |
|             |   |   \end{cases}$                                                                                                                                                                          |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 197 |   | ${\registers}'_D = \sext{4}{({\registers}_A \cdot 2^{{\registers}_B \bmod 32}) \bmod 2^{32}}$                                                                                           |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 198 |   | ${\registers}'_D = \sext{4}{\floor{({\registers}_A \bmod 2^{32}) \div 2^{{\registers}_B \bmod 32}}}$                                                                                    |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 199 |   | ${\registers}'_D = \unsigned{\floor{\signedn{4}{{\registers}_A \bmod 2^{32}} \div 2^{{\registers}_B \bmod 32}}}$                                                                        |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3     |   | ${\registers}'_D = ({\registers}_A + {\registers}_B) \bmod 2^{64}$                                                                                                                      |
|             |   |                                                                                                                                                                                         |
| 200         |   |                                                                                                                                                                                         |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 201 |   | ${\registers}'_D = ({\registers}_A + 2^{64} - {\registers}_B) \bmod 2^{64}$                                                                                                             |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 202 |   | ${\registers}'_D = ({\registers}_A \cdot {\registers}_B) \bmod 2^{64}$                                                                                                                  |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 203 |   | ${\registers}'_D = \begin{cases}                                                                                                                                                        |
|             |   |     2^{64} - 1 &\when {\registers}_B = 0\\                                                                                                                                              |
|             |   |     \floor{{\registers}_A \div {\registers}_B} &\otherwise                                                                                                                              |
|             |   |   \end{cases}$                                                                                                                                                                          |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 204 |   | ${\registers}'_D = \begin{cases}                                                                                                                                                        |
|             |   |     2^{64} - 1 &\when {\registers}_B = 0\\                                                                                                                                              |
|             |   |     {\registers}_A &\when \signed{{\registers}_A} = -2^{63} \wedge \signed{{\registers}_B} = -1\\                                                                                       |
|             |   |     \unsigned{\text{rtz}(\signed{{\registers}_A} \div \signed{{\registers}_B})} &\otherwise                                                                                             |
|             |   |   \end{cases}$                                                                                                                                                                          |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 205 |   | ${\registers}'_D = \begin{cases}                                                                                                                                                        |
|             |   |     {\registers}_A &\when {\registers}_B = 0\\                                                                                                                                          |
|             |   |     {\registers}_A \bmod {\registers}_B &\otherwise                                                                                                                                     |
|             |   |   \end{cases}$                                                                                                                                                                          |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 206 |   | ${\registers}'_D = \begin{cases}                                                                                                                                                        |
|             |   |     0 &\when \signed{{\registers}_A} = -2^{63} \wedge \signed{{\registers}_B} = -1\\                                                                                                    |
|             |   |     \unsigned{\text{smod}(\signed{{\registers}_A}, \signed{{\registers}_B})} &\otherwise                                                                                                |
|             |   |   \end{cases}$                                                                                                                                                                          |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 207 |   | ${\registers}'_D = ({\registers}_A \cdot 2^{{\registers}_B \bmod 64}) \bmod 2^{64}$                                                                                                     |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 208 |   | ${\registers}'_D = \floor{{\registers}_A \div 2^{{\registers}_B \bmod 64}}$                                                                                                             |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 209 |   | ${\registers}'_D = \unsigned{\floor{\signed{{\registers}_A} \div 2^{{\registers}_B \bmod 64}}}$                                                                                         |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3     |   | $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_D)\sub{i} = \fnoctetstobits_{8}({\registers}_A)\sub{i} \wedge \fnoctetstobits_{8}({\registers}_B)\sub{i}$                  |
|             |   |                                                                                                                                                                                         |
| 210         |   |                                                                                                                                                                                         |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 211 |   | $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_D)\sub{i} = \fnoctetstobits_{8}({\registers}_A)\sub{i} \oplus \fnoctetstobits_{8}({\registers}_B)\sub{i}$                  |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 212 |   | $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_D)\sub{i} = \fnoctetstobits_{8}({\registers}_A)\sub{i} \vee \fnoctetstobits_{8}({\registers}_B)\sub{i}$                    |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 213 |   | ${\registers}'_D = \unsigned{\floor{(\signed{{\registers}_A} \cdot \signed{{\registers}_B}) \div 2^{64}}}$                                                                              |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 214 |   | ${\registers}'_D = \floor{({\registers}_A \cdot {\registers}_B) \div 2^{64}}$                                                                                                           |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 215 |   | ${\registers}'_D = \unsigned{\floor{(\signed{{\registers}_A} \cdot {\registers}_B) \div 2^{64}}}$                                                                                       |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 216 |   | ${\registers}'_D = {\registers}_A < {\registers}_B$                                                                                                                                     |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 217 |   | ${\registers}'_D = \signed{{\registers}_A} < \signed{{\registers}_B}$                                                                                                                   |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 218 |   | ${\registers}'_D = \begin{cases}                                                                                                                                                        |
|             |   |     {\registers}_A &\when {\registers}_B = 0\\                                                                                                                                          |
|             |   |     {\registers}_D &\otherwise                                                                                                                                                          |
|             |   |   \end{cases}$                                                                                                                                                                          |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 219 |   | ${\registers}'_D = \begin{cases}                                                                                                                                                        |
|             |   |     {\registers}_A &\when {\registers}_B \ne 0\\                                                                                                                                        |
|             |   |     {\registers}_D &\otherwise                                                                                                                                                          |
|             |   |   \end{cases}$                                                                                                                                                                          |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 220 |   | $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_D)_{(i + {\registers}_B) \bmod 64} = \fnoctetstobits_{8}({\registers}_A)\sub{i}$                                           |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 221 |   | ${\registers}'_D = \sext{4}{x}\ \where x \in \Nbits{32}, \forall i \in \Nmax{32} : \fnoctetstobits_{4}(x)_{(i + {\registers}_B) \bmod 32} = \fnoctetstobits_{4}({\registers}_A)\sub{i}$ |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 222 |   | $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_D)\sub{i} = \fnoctetstobits_{8}({\registers}_A)_{(i + {\registers}_B) \bmod 64}$                                           |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 223 |   | ${\registers}'_D = \sext{4}{x}\ \where x \in \Nbits{32}, \forall i \in \Nmax{32} : \fnoctetstobits_{4}(x)\sub{i} = \fnoctetstobits_{4}({\registers}_A)_{(i + {\registers}_B) \bmod 32}$ |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 224 |   | $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_D)\sub{i} = \fnoctetstobits_{8}({\registers}_A)\sub{i} \wedge \lnot \fnoctetstobits_{8}({\registers}_B)\sub{i}$            |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 225 |   | $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_D)\sub{i} = \fnoctetstobits_{8}({\registers}_A)\sub{i} \vee \lnot \fnoctetstobits_{8}({\registers}_B)\sub{i}$              |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 226 |   | $\forall i \in \Nmax{64} : \fnoctetstobits_{8}({\registers}'_D)\sub{i} = \lnot ( \fnoctetstobits_{8}({\registers}_A)\sub{i} \oplus \fnoctetstobits_{8}({\registers}_B)\sub{i} )$        |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 227 |   | ${\registers}'_D = \unsigned{\max \tup{ \signed{{\registers}_A}, \signed{{\registers}_B} }}$                                                                                            |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 228 |   | ${\registers}'_D = \max \tup{ {\registers}_A, {\registers}_B }$                                                                                                                         |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 229 |   | ${\registers}'_D = \unsigned{\min \tup{ \signed{{\registers}_A}, \signed{{\registers}_B} }}$                                                                                            |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+
| (lr)1-3 230 |   | ${\registers}'_D = \min \tup{ {\registers}_A, {\registers}_B }$                                                                                                                         |
+-------------+---+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------+

Note that the two signed modulo operations have an idiosyncratic definition, operating as the modulo of the absolute values, but with the sign of the numerator. Formally: $$\text{smod}\colon\abracegroup{
    \tuple{\Z, \Z} &\to \Z\\
    \tup{a, b} &\mapsto \begin{cases}
      a &\when b = 0\\
      \text{sgn}(a) \cdot (\len{a} \bmod \len{b}) &\otherwise \\
    \end{cases}
  }$$

Division operations always round their result towards zero. Formally: $$\text{rtz}\colon\abracegroup{
    \Z &\to \Z\\
    x &\mapsto \begin{cases}
      \ceil{x} &\when x < 0\\
      \floor{x} &\otherwise \\
    \end{cases}
  }$$

## A.6 Host Call Definition {#host-call-definition}

An extended version of the [pvm]{.smallcaps} invocation which is able to progress an inner *host-call* state-machine in the case of a host-call halt condition is defined as $\Psi_H$: $$\begin{aligned}
  &\Psi_H^*\colon \abracegroup{
    \tuple{\begin{aligned}
      &\blob, \pvmreg, \gas, \bool,\\&\sequence[13]{\pvmreg}, \ram, \contextmutator{X}, X
    \end{aligned}
    }
    &\to
    \tuple{\set{\panic, \oog, \halt} \cup \set{\fault} \times \pvmreg, \pvmreg, \gas, \bool, \sequence[13]{\pvmreg}, \ram, X}\\
    \tup{\pvmNblob, \imath, \gascounter, \gaschargedflag, \registers, {\memory}, f, \context} &\mapsto \begin{cases}
      \multicolumn{2}{l}{\text{let }(\varepsilon', \imath', \gascounter', \gaschargedflag', \registers', {\memory}') = \Psi(\pvmNblob, \imath, \gascounter, \gaschargedflag, \registers, {\memory}):} \\[8pt]
      \tup{\varepsilon', \imath', \gascounter', \gaschargedflag', \registers', {\memory}', \context} &\when \varepsilon' \in \set{ \halt, \panic, \oog } \cup \set{\fault} \times \pvmreg \\[4pt]
      \begin{aligned}
        &\Psi_H^*(\pvmNblob, \imath'', \gascounter'', \gaschargedflag', \registers'', {\memory}'', f, \context'')\\[2pt]
        &\quad \where \imath'' = \imath' + 1 + \text{skip}(\imath')
      \end{aligned}
       &\when \bigwedge\abracegroup[\;]{
        &\varepsilon' = \host \times h\\[2pt]
        &\tup{\blacktriangleright, \gascounter'', \registers'', {\memory}'', \context''} = f(h, \gascounter', \registers', {\memory}', \context)
      }\\[8pt]
      \tup{\varepsilon'', \imath', \gascounter'', \gaschargedflag', \registers'', {\memory}'', \context''} &\when  \bigwedge\abracegroup[\;]{
        &\varepsilon' = \host \times h\\[2pt]
        &\tup{\varepsilon'', \gascounter'', \registers'', {\memory}'', \context''} = f(h, \gascounter', \registers', {\memory}', \context)\\[2pt]
        &\varepsilon'' \in \set{\panic, \oog}
      }\\[8pt]
    \end{cases} \\
    }\!\!\!\!\!\!\!\!\\
    &\Psi_H(\pvmNblob, \imath, \gascounter, \registers, {\memory}, f, \context) \equiv \Psi_H^*(\pvmNblob, \imath, \gascounter, \bot, \registers, {\memory}, f, \context)\\
    &\contextmutator{X} \equiv \tuple{\N, \gas, \sequence[13]{\pvmreg}, \ram, X} \to \tuple{\set{\blacktriangleright, \panic, \oog}, \gas, \sequence[13]{\pvmreg}, \ram, X}\end{aligned}$$

As with $\Psi$, on exit the instruction counter references the instruction *which caused the exit* and the machine state is that prior to this instruction. Should the machine be invoked again using this instruction counter and code, then the same instruction which caused the exit would be executed on the proper (prior) machine state.

With $\Psi_H$, host-calls (i.e. instructions) are in effect handled internally with the state-mutator function provided as an argument, preventing the possibility of the result being a host-call fault. Note that in the case of a successful host-call transition, we must provide the new instruction counter value $\imath''$ explicitly alongside the fresh posterior state for said instruction.

## A.7 Standard Program Initialization {#sec:standardprograminit}

The software programs which will run in each of the three instances where the [pvm]{.smallcaps} is utilized in the main document have a very typical setup pattern characteristic of an output of a compiler and linker. This means that [ram]{.smallcaps} has sections for program-specific read-only data, read-write (heap) data and the stack. An adjunct to this, very typical of our usage patterns is an extra read-only section via which invocation-specific data may be passed (i.e. arguments). It thus makes sense to define this properly in a single initializer function. These sections are quantized into *major zones*, and one major zone is always left unallocated between sections in order to reduce accidental overrun. Sections are padded with zeroes to the nearest [pvm]{.smallcaps} memory page boundary.

We thus define the standard JAM program blob format $\jamNblob$, which includes not only the raw [pvm]{.smallcaps} program blob $\pvmNblob$, but also information on the state of the [ram]{.smallcaps} at program start. Given JAM program blob $\jamNblob$ and argument data $\mathbf{a}$, we can decode the [pvm]{.smallcaps} program blob $\pvmNblob$, registers $\registers$, and [ram]{.smallcaps} ${\memory}$ by invoking the standard initialization function $Y(\jamNblob, \mathbf{a})$: $$Y\colon\abracegroup{
  \tuple{\blob, \blob[:\Cpvminitinputsize]} &\to \tuple{\blob, \sequence[13]{\pvmreg}, \ram}? \\
  \tup{\jamNblob, \mathbf{a}} &\mapsto \begin{cases}
    \tup{\pvmNblob, \registers, {\memory}} &\when \exists! \tup{\pvmNblob, \mathbf{o}, \mathbf{w}, z, s} \text{ which satisfy equations \ref{eq:jamblobformat} and \ref{eq:ramlayoutfits}}\\
    \none &\otherwise
  \end{cases}
}$$ With conditions: $$\begin{aligned}
\label{eq:jamblobformat}
  &\using \encode{\var{\mathbf{m}}} \concat \mathcal{E}_3(\len{\mathbf{o}}) \concat \mathcal{E}_3(\len{\mathbf{w}}) \concat \mathcal{E}_2(z) \concat \mathcal{E}_3(s) \concat \mathbf{o} \concat \mathbf{w} \concat \mathcal{E}_4(\len{\pvmNblob}) \concat \pvmNblob = \jamNblob\\
  &\Cpvminitzonesize = 2^{16}\ ,\quad\Cpvminitinputsize = 2^{24}\\
  &\using \rnp{x \in \N} \equiv \Cpvmpagesize\ceil{ \frac{x}{\Cpvmpagesize} }\quad,\qquad\rnq{x \in \N} \equiv \Cpvminitzonesize\ceil{ \frac{x}{\Cpvminitzonesize} }\\
  \label{eq:ramlayoutfits}
  &5\Cpvminitzonesize + \rnq{\len{\mathbf{o}}} + \rnq{\len{\mathbf{w}} + z\Cpvmpagesize} + \rnq{s} + \Cpvminitinputsize \leq 2^{32}\end{aligned}$$ Thus, if the above conditions cannot be satisfied with unique values, then the result is $\none$, otherwise it is a tuple of $\pvmNblob$ as above and ${\memory}$, $\registers$ such that: $$\label{eq:memlayout}
  \forall i \in \Nbits{32} : (({\memory}_\ramNvalue)\sub{i}, ({\memory}_\ramNaccess)_{\floor{\nicefrac{i}{\Cpvmpagesize}}}) = \bracegroup{\begin{alignedat}{5}
    &\tup{\is{\ramNvalue}{\mathbf{o}_{i - \Cpvminitzonesize}},\,\is{\ramNaccess}{R}} &&\ \when
        \Cpvminitzonesize
            &\ \leq i < \ &&
                \Cpvminitzonesize + \len{\mathbf{o}}\\
    &\tup{0, R} &&\ \when
        \Cpvminitzonesize + \len{\mathbf{o}}
            &\ \leq i < \ &&
                \Cpvminitzonesize + \rnp{\len{\mathbf{o}}} \\
    &(\mathbf{w}_{i - (2\Cpvminitzonesize + \rnq{\len{\mathbf{o}}})}, W) &&\ \when
        2\Cpvminitzonesize + \rnq{\len{\mathbf{o}}}
            &\ \leq i < \ &&
                2\Cpvminitzonesize + \rnq{\len{\mathbf{o}}} + \len{\mathbf{w}}\\
    &\tup{0, W} &&\ \when
        2\Cpvminitzonesize + \rnq{\len{\mathbf{o}}} + \len{\mathbf{w}}
            &\ \leq i < \ &&
                2\Cpvminitzonesize + \rnq{\len{\mathbf{o}}} + \rnp{\len{\mathbf{w}}} + z\Cpvmpagesize\\
    &\tup{0, W} &&\ \when
        2^{32} - 2\Cpvminitzonesize - \Cpvminitinputsize - \rnp{s}
            &\ \leq i < \ &&
                2^{32} - 2\Cpvminitzonesize - \Cpvminitinputsize\\
    &(\mathbf{a}_{i - (2^{32} - \Cpvminitzonesize - \Cpvminitinputsize)}, R) &&\ \when
        2^{32} - \Cpvminitzonesize - \Cpvminitinputsize
            &\ \leq i < \ &&
                2^{32} - \Cpvminitzonesize - \Cpvminitinputsize + \len{\mathbf{a}}\\
    &\tup{0, R} &&\ \when
        2^{32} - \Cpvminitzonesize - \Cpvminitinputsize + \len{\mathbf{a}}
            &\ \leq i < \ &&
                2^{32} - \Cpvminitzonesize - \Cpvminitinputsize + \rnp{\len{\mathbf{a}}}\\
    &\tup{0, \none} &&\otherwise&&&
  \end{alignedat}}\\$$ $$\label{eq:registers}
  \forall i \in \Nmax{13} : \registers\sub{i} = \begin{cases}
      2^{32} - 2^{16} &\when i = 0\\
      2^{32} - 2\Cpvminitzonesize - \Cpvminitinputsize &\when i = 1\\
      2^{32} - \Cpvminitzonesize - \Cpvminitinputsize &\when i = 7\\
      \len{\mathbf{a}}&\when i = 8\\
      0 &\otherwise
    \end{cases}$$ Note that the JAM program blob format includes an opaque metadata section at the start, denoted by $\mathbf{m}$ in equation [\[eq:jamblobformat\]](#eq:jamblobformat){reference-type="ref" reference="eq:jamblobformat"}. The metadata is ignored by the core JAM protocol and so $\mathbf{m}$ is not returned by $Y$.

## A.8 Argument Invocation Definition {#argument-invocation-definition}

The three instances where the [pvm]{.smallcaps} is utilized each expect to be able to pass argument data in and receive some return data back. We thus define the common [pvm]{.smallcaps} program-argument invocation function $\Psi_M$: $$\Psi_M\colon \abracegroup{
    \tuple{
      \blob, \pvmreg, \gas, \blob[:\Cpvminitinputsize], \contextmutator{X}, X
    } &\to \tuple{\gas, \blob \cup \set{\panic, \oog}, X}\\
    \tup{\jamNblob, \imath, \gascounter, \mathbf{a}, f, \context} &\mapsto \begin{cases}
      \tup{0, \panic, \context} &\when Y(\jamNblob, \mathbf{a}) = \none\\
      R(\gascounter, \Psi_H(\pvmNblob, \imath, \gascounter, \registers, {\memory}, f, \context)) &\when Y(\jamNblob, \mathbf{a}) = \tup{\pvmNblob, \registers, {\memory}}\\
      \multicolumn{2}{l}{
        \quad \where R \colon \tup{\gascounter, \tup{\begin{alignedat}{5}
          &\varepsilon,\, &&\imath',\, &&\gascounter',\\
          &\registers',\, &&{\memory}',\, &&\context'
        \end{alignedat}
        }} \mapsto \begin{cases}
          \tup{u, \oog, \context'} &\when \varepsilon = \oog \\
          \tup{u, \memory'_{\registers'_{7}\dots+\registers'_{8}}, \context'} &\when \varepsilon = \halt \wedge \Nrange{\registers'_{7}}{\registers'_{8}} \subseteq \readable{{\memory}'} \\
          \tup{u, \sq{}, \context'} &\when \varepsilon = \halt \wedge \Nrange{\registers'_{7}}{\registers'_{8}} \not\subseteq \readable{{\memory}'} \\
          \tup{u, \panic, \context'} &\otherwise \\
          \multicolumn{2}{l}{\quad \where u = \gascounter - \gascounter'}
        \end{cases}
      }\!\!\!\!\!\!\!\!
    \end{cases}
  }$$

Note that the first tuple item is the amount of gas consumed by the operation, but never greater than the amount of gas provided for the operation.

## A.9 Gas Cost Model {#sec:gascostmodel}

The gas cost model for the [pvm]{.smallcaps} is a simplified model of a modern CPU microarchitecture, heavily inspired by what's used by production-grade compilers to predict how much time a given piece of code will take. For each basic block in the program the model simulates its execution flow and computes the required number of virtual CPU cycles that would be needed to execute it.

A gas simulation state, of set $\mathbb{S}$, contains the current instruction counter $\imath$, a cycle counter $c$, the number of decode slots $d$ remaining in the current cycle, the maximum number of instructions $e$ which are still allowed to start execution in the current cycle, the remaining available execution units $t$, and the reorder buffer $\mathbf{r}$. Formally:

$$\mathbb{S}\equiv \tuple{
    \isa{\imath}{\pvmreg \cup \set{\none}},
    \isa{c}{\N},
    \isa{d}{\N},
    \isa{e}{\N},
    \isa{t}{\mathbb{E}},
    \isa{\mathbf{r}}{\sequence{\mathbb{R}}}
  }\\$$

A reorder buffer entry, of set $\mathbb{R}$, contains its current state $s$, the number of cycles left $c$, a set of reorder buffer indices considered its dependencies $p$, a set of clobbered registers $r$, and the execution units used $t$. Formally:

$$\mathbb{R}\equiv \tuple{
    \isa{s}{\set{\text{DEC}, \text{WAIT}, \text{EXE}, \text{FIN}, \none}},
    \isa{c}{\N},
    p\subseteq \N,
    r\subseteq \Nmax{13},
    \isa{t}{\mathbb{E}}
  }\\$$

A tuple of the set $\mathbb{E}$ maps each execution unit kind (${\text{A}, \text{L}, \text{S}, \text{M}, \text{D}}$) into a number:

$$\mathbb{E}\equiv \tuple{
    \isa{\text{A}}{\N},
    \isa{\text{L}}{\N},
    \isa{\text{S}}{\N},
    \isa{\text{M}}{\N},
    \isa{\text{D}}{\N}
  }$$

For convenience we define addition and subtraction of two tuples of the set $\mathbb{E}$ to be equivalent to the memberwise operation of the same kind; formally:

$$\begin{aligned}
  \forall a,b \in \mathbb{E};\forall \oplus \in \set{+, -}&: a \oplus b \equiv c\\
  \where c \in \mathbb{E}, \forall k \in \set{\text{A}, \text{L}, \text{S}, \text{M}, \text{D}}&:c_k \equiv a_k \oplus b_k\\
\end{aligned}$$

Similarly, a comparison between two tuples of the set $\mathbb{E}$ is true if and only if the chosen comparison holds for all corresponding members:

$$\begin{aligned}
  &\forall a,b \in \mathbb{E};\forall \oplus \in \set{<, >, \le, \ge}: \\
  &\quad a \oplus b \equiv \bigwedge_{k \in \set{\text{A}, \text{L}, \text{S}, \text{M}, \text{D}}} a_k \oplus b_k
\end{aligned}$$

We define the function $\check{s}(\mathbf{c}, \mathbf{k}, \imath)$ which returns the set of source registers read by the instruction at $\imath$, and the function $\check{r}(\mathbf{c}, \mathbf{k}, \imath)$ which returns the set of destination registers written by the instruction at $\imath$, as described by the equations in [24.5](#sec:instructiontables){reference-type="ref" reference="sec:instructiontables"}. This is regardless of whether those registers would actually have been modified by that instruction when executed at runtime. is assumed to neither read nor write to any registers in this model. The destination register of the , , and instructions is also counted as a source register.

We also define the function $\check{c}(\mathbf{c}, \mathbf{k}, \imath)$ which returns the number of cycles the instruction at $\imath$ needs to finish execution, $\check{d}(\mathbf{c}, \mathbf{k}, \imath)$ which returns the number of decoding slots necessary to decode it, and $\check{x}(\mathbf{c}, \mathbf{k}, \imath)$ which returns the number of virtual CPU execution units required to start its execution. These simply return the values as specified in [24.10](#sec:gascosttables){reference-type="ref" reference="sec:gascosttables"}.

The gas cost of a given basic block starting at instruction opcode index $\imath \in \varpi$ and given the instruction data $\mathbf{c}$ and the opcode bitmask $\mathbf{k}$ is defined by the number of virtual CPU cycles as determined by the gas cost model transition function, up until every instruction of the basic block it has ingested has been retired and the simulation has converged. Formally:

$$\label{eq:gascostforblock}
  \gascounter^{\Delta}\colon \abracegrouptwo{
    \tup{\blob, \bitstring, \pvmreg} &\to \N\\
    \tup{\mathbf{c}, \mathbf{k}, \imath} &\mapsto \max(\mathbf{x}^{\text{final}}_{c} - 3, 1)\\
  }{
    \where &\mathbf{x}^{\text{final}} &=&\text{ }\mathfrak{X}(\mathbf{c}, \mathbf{k}, \mathbf{x}^{\text{init}})\\
      &\mathbf{x}^{\text{init}} &=&\text{ }\tup{\imath, 0, 4, 5, \tup{4, 4, 4, 1, 1}, \sq{}}
  }$$

The gas cost model simulation function $\mathfrak{X}$ is defined as follows:

$$\mathfrak{X}\colon \abracegroup{
    \tup{\blob, \bitstring, \mathbb{S}} &\to \mathbb{S}\\
    \tup{\mathbf{c}, \mathbf{k}, \mathbf{x}} &\mapsto \begin{cases}
      \mathfrak{X}(\mathbf{c}, \mathbf{k}, \mathfrak{X}'(\mathbf{c}, \mathbf{k}, \mathbf{x})) &\when \mathbf{x}_{\imath} \neq \none \land \check{d}(\mathbf{c}, \mathbf{k}, \mathbf{x}_{\imath}) \leq \mathbf{x}_{d} \land l < 32 \\
      \mathfrak{X}(\mathbf{c}, \mathbf{k}, \mathfrak{X}''(\mathbf{x})) &\otherwhen \mathfrak{S}(\mathbf{x}) \neq \none \land \mathbf{x}_{e} > 0 \\
      \mathbf{x}&\otherwhen \mathbf{x}_{\imath} = \none \land l = 0 \\
      \mathfrak{X}(\mathbf{c}, \mathbf{k}, \mathfrak{X}'''(\mathbf{x})) &\otherwise \\
    \end{cases}\\
    \where l &= \len{\sq{\build{r}{ r \orderedin {\mathbf{x}_{\mathbf{r}}}, r_{s} \neq \none }}}
  }$$

The state transition function $\mathfrak{X}'$ which decodes the instructions without triggering the virtual CPU pipeline simulation is defined as follows:

$$\mathfrak{X}'\colon \abracegroup{
    \tup{\blob, \bitstring, \mathbb{S}} &\to \mathbb{S}\\
    \tup{\mathbf{c}, \mathbf{k}, \mathbf{x}} &\mapsto \begin{cases}
      \mathfrak{X}^{\text{mov}}(\mathbf{c}, \mathbf{k}, \mathbf{x}) &\when \imath < \len{\mathbf{c}} \land \mathbf{c}_{\imath} = \token{move\_reg} \\
      \mathfrak{X}^{\text{dec}}(\mathbf{c}, \mathbf{k}, \mathbf{x}) &\otherwise
    \end{cases}
  }$$

The instruction is special-cased to be handled by the frontend of our virtual CPU, without being added to the reorder buffer:

$$\mathfrak{X}^{\text{mov}}\colon \abracegrouptwo{
    \tup{\blob, \bitstring, \mathbb{S}} &\to \mathbb{S}\\
    \tup{\mathbf{c}, \mathbf{k}, \mathbf{x}} &\mapsto \mathbf{x}'
  }{
    \where \mathbf{x}' &= \mathbf{x}\text{ except:}\\
      \mathbf{x}'_{\imath} &= \mathbf{x}_{\imath} + 1 + \text{skip}(\mathbf{x}_{\imath}) \\
      \mathbf{x}'_{d} &= \mathbf{x}_{d} - 1 \\
      \mathbf{x}'_{\mathbf{r}} &= {\mathbf{x}_{\mathbf{r}}}\text{ except:}\\
      &\begin{aligned}
        \forall j &\in \N_{\len{{\mathbf{x}_{\mathbf{r}}}}}: \mathbf{x}'_{\mathbf{r}}\subb{j}_{r} &= \begin{cases}
          {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{r} \cup \check{r}(\mathbf{c}, \mathbf{k}, \mathbf{x}_{\imath}) &\when {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{r} \cap \check{s}(\mathbf{c}, \mathbf{k}, \mathbf{x}_{\imath}) \neq \emptyset \\
          {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{r} \setminus \check{r}(\mathbf{c}, \mathbf{k}, \mathbf{x}_{\imath}) &\otherwise
        \end{cases} \\
      \end{aligned}
  }$$

Every other instruction is fully decoded and added to the reorder buffer as follows:

$$\mathfrak{X}^{\text{dec}}\colon \abracegrouptwo{
    \tup{\blob, \bitstring, \mathbb{S}} &\to \mathbb{S}\\
    \tup{\mathbf{c}, \mathbf{k}, \mathbf{x}} &\mapsto \mathbf{x}'
  }{
    \where \mathbf{x}' &= \mathbf{x}\text{ except:}\\
    \mathbf{x}'_{\imath} &= \begin{cases}
      \none &\when \zeta_{\imath} \in T \\
      \mathbf{x}_{\imath} + 1 + \text{skip}(\mathbf{x}_{\imath}) &\otherwise
    \end{cases}\\
    \mathbf{c} &\mapsto \zeta\text{ according to \ref{eq:instructions}}\\
    \mathbf{x}'_{d} &= \mathbf{x}_{d} - \check{d}(\mathbf{c}, \mathbf{k}, \mathbf{x}_{\imath}) \\
    \mathbf{r}&= {\mathbf{x}_{\mathbf{r}}}\text{ except: } \forall j \in \N_{\len{{\mathbf{x}_{\mathbf{r}}}}}: \mathbf{r}\subb{j}_{r} = {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{r} \setminus r\\
    r&= \check{r}(\mathbf{c}, \mathbf{k}, \mathbf{x}_{\imath}) \\
    c&= \check{c}(\mathbf{c}, \mathbf{k}, \mathbf{x}_{\imath}) \\
    t&= \check{x}(\mathbf{c}, \mathbf{k}, \mathbf{x}_{\imath}) \\
    p&= \set{\build{i}{ i \in \N_{\len{{\mathbf{x}_{\mathbf{r}}}}}, \check{s}(\mathbf{c}, \mathbf{k}, \mathbf{x}_{\imath}) \cap {{\mathbf{x}_{\mathbf{r}}}\subb{i}}_{r} \neq \emptyset }} \\
    \mathbf{x}'_{\mathbf{r}} &= \mathbf{r}\append \tuple{\text{DEC}, c, p, r, t} \\
  }$$

The state transition function $\mathfrak{X}''$ which starts the execution of the next pending instruction is defined as follows:

$$\mathfrak{X}''\colon \abracegrouptwo{
    \mathbb{S}&\to \mathbb{S}\\
    \mathbf{x}&\mapsto \mathbf{x}'\\
  }{
    \where \mathbf{x}' &= \mathbf{x}\text{ except:}\\
    \mathbf{x}'_{e} &= \mathbf{x}_{e} - 1\\
    n &= \mathfrak{S}(\mathbf{x})\\
    \mathbf{x}'_{t} &= \mathbf{x}_{t} - {{\mathbf{x}_{\mathbf{r}}}\subb{n}}_{t}\\
    \mathbf{x}'_{\mathbf{r}} &= {\mathbf{x}_{\mathbf{r}}}\text{ except: } \mathbf{x}'_{\mathbf{r}}\subb{n}_{s} = \text{EXE}
  }$$

The function $\mathfrak{S}$ which checks which instruction inside of the reorder buffer is ready to start executing (and whether such an instruction even exists) is defined as follows:

$$\mathfrak{S}\colon \abracegrouptwo{
    \mathbb{S}&\to \N \cup \set{\none}\\
    \mathbf{x}&\mapsto \begin{cases}
      \none &\when s = \none\\
      \min(s) &\otherwise
    \end{cases}\\
  }{
    \\[0.2pt]
    \where s &= \set{\build{j \in \N_{\len{{\mathbf{x}_{\mathbf{r}}}}}}{{{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{s} = \text{WAIT}\land {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{t} \leq \mathbf{x}_{t} \land (\forall k \in {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{p} : {{\mathbf{x}_{\mathbf{r}}}\subb{k}}_{c} = 0)}}
  }$$

The state transition function $\mathfrak{X}'''$ which simulates the rest of the virtual CPU pipeline is defined as follows:

$$\mathfrak{X}'''\colon \abracegrouptwo{
    \mathbb{S}&\to \mathbb{S}\\
    \mathbf{x}&\mapsto \mathbf{x}'\\
  }{
    \where \mathbf{x}' &= \mathbf{x}\text{ except:}\\
    \mathbf{x}'_{d} &= 4, \mathbf{x}'_{e} = 5, \mathbf{x}'_{c} = \mathbf{x}_{c} + 1\\
    \mathbf{x}'_{t} &= \mathbf{x}_{t} + \sum_{n \in \N_{\len{{\mathbf{x}_{\mathbf{r}}}}}, {{\mathbf{x}_{\mathbf{r}}}\subb{n}}_{s} = \text{EXE}\land {{\mathbf{x}_{\mathbf{r}}}\subb{n}}_{c} = 1} {{\mathbf{x}_{\mathbf{r}}}\subb{n}}_{t} \\
    \mathbf{x}'_{\mathbf{r}} &= {\mathbf{x}_{\mathbf{r}}}\text{ except } \forall j \in \N_{\len{{\mathbf{x}_{\mathbf{r}}}}}: \\
    &\begin{aligned}
      \mathbf{x}'_{\mathbf{r}}\subb{j}_{s} &= \begin{cases}
        \none &\when \forall k \in \N_{j+1} : {{\mathbf{x}_{\mathbf{r}}}\subb{k}}_{s} \in \set{\text{FIN}, \none} \\
        \text{WAIT}&\when {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{s} = \text{DEC}\\
        \text{FIN}&\when {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{s} = \text{EXE}\land {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{c} = 0 \\
        {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{s} &\otherwise \\
      \end{cases} \\
      \mathbf{x}'_{\mathbf{r}}\subb{j}_{c} &= \begin{cases}
        {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{c} - 1 &\when {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{s} = \text{EXE}\land {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{c} > 0 \\
        {{\mathbf{x}_{\mathbf{r}}}\subb{j}}_{c} &\otherwise \\
      \end{cases} \\
    \end{aligned}
  }$$

## A.10 Gas Cost Tables {#sec:gascosttables}

For some of the instructions their cost depends on whether the destination register overlaps with any of the source registers:

$$\mathfrak{P}\colon \abracegroup{
    (\N, \N, \blob, \bitstring, \pvmreg) &\to \N\\
    (a, b, \mathbf{c}, \mathbf{k}, \imath) &\mapsto \begin{cases}
      a &\when \check{s}(\mathbf{c}, \mathbf{k}, \imath) \cap \check{r}(\mathbf{c}, \mathbf{k}, \imath) \neq \emptyset \\
      b &\otherwise
    \end{cases}
  }$$

For non-immediate shift and rotate instructions only the first source register matters:

$$\mathfrak{P}_{S}\colon \abracegrouptwo{
    (\N, \N, \blob, \bitstring, \pvmreg) &\to \N\\
    (a, b, \mathbf{c}, \mathbf{k}, \imath) &\mapsto \begin{cases}
      a &\when r_A = r_D \\
      b &\otherwise
    \end{cases}\\
  }{
    \\[0.2pt]
    &\where (\mathbf{c}, \mathbf{k}, \imath) \mapsto (r_A, r_D) \text{ according to \ref{sec:programdecoding} and \ref{sec:instructiontables}} \\
  }$$

The cost of memory accesses is defined as follows:

$$\mathfrak{m} \equiv 25$$

The cost of a branch depends on whether any of its targets (either the jump target or the implicit fallthrough) point to an instruction byte which is equal to the opcode for the or the instruction, or whether the jump target lies before the start of the code; formally:

$$\mathfrak{b}\colon \abracegrouptwo{
    (\blob, \pvmreg) &\to \N\\
    (\mathbf{c}, \imath) &\mapsto \begin{cases}
      1 &\when \imath_{\text{target}} < 0 \lor \{ \zeta_{\imath + 1 + \text{skip}(\imath)}, \zeta_{\imath_{\text{target}}} \} \cap \{ \token{unlikely}, \token{trap} \} \neq \emptyset \\
      20 &\otherwise
    \end{cases}
  }{
    \\[0.2pt]
    \where &\mathbf{c} \mapsto \zeta\text{ according to \ref{eq:instructions}}\\
      &\imath_{\text{target}} \text{ is the target of the branch according to \ref{sec:instructiontables}, i.e. the first argument passed to $\token{branch}$}
  }$$

In the following table the $\mathbf{c}$, $\mathbf{k}$, and $\imath$ arguments are omitted for clarity.

  --------- ---------------- -------------------------- --- --- --- --- ---
            0                1                          0   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}(1, 2)$       1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   1                1                          1   0   0   0   0
  (lr)1-8   1                1                          1   0   0   0   0
  (lr)1-8   1                1                          1   0   0   0   0
  (lr)1-8   1                1                          1   0   0   0   0
  (lr)1-8   1                1                          1   0   0   0   0
  (lr)1-8   1                1                          1   0   0   0   0
  (lr)1-8   1                1                          1   0   0   0   0
  (lr)1-8   2                1                          2   0   0   0   0
  (lr)1-8   2                1                          2   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}_{S}(2, 3)$   1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}_{S}(2, 3)$   1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}_{S}(2, 3)$   1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}_{S}(2, 3)$   1   0   0   0   0
  (lr)1-8   1                $\mathfrak{P}_{S}(2, 3)$   1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}_{S}(3, 4)$   1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}_{S}(3, 4)$   1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}_{S}(3, 4)$   1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}_{S}(3, 4)$   1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}_{S}(3, 4)$   1   0   0   0   0
  (lr)1-8   1                3                          1   0   0   0   0
  (lr)1-8   1                3                          1   0   0   0   0
  (lr)1-8   1                3                          1   0   0   0   0
  (lr)1-8   1                3                          1   0   0   0   0
  (lr)1-8   2                4                          1   0   0   0   0
  (lr)1-8   2                4                          1   0   0   0   0
  (lr)1-8   2                4                          1   0   0   0   0
  (lr)1-8   2                4                          1   0   0   0   0
  (lr)1-8   3                3                          1   0   0   0   0
  (lr)1-8   3                3                          1   0   0   0   0
  (lr)1-8   3                3                          1   0   0   0   0
  (lr)1-8   3                3                          1   0   0   0   0
  (lr)1-8   3                3                          1   0   0   0   0
  (lr)1-8   3                3                          1   0   0   0   0
  (lr)1-8   2                2                          1   0   0   0   0
  (lr)1-8   2                2                          1   0   0   0   0
  (lr)1-8   2                3                          1   0   0   0   0
  (lr)1-8   2                3                          1   0   0   0   0
  (lr)1-8   3                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   3                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   3                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   3                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   $\mathfrak{m}$   1                          1   1   0   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   25               1                          1   0   1   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   $\mathfrak{b}$   1                          1   0   0   0   0
  (lr)1-8   60               4                          1   0   0   0   1
  (lr)1-8   60               4                          1   0   0   0   1
  (lr)1-8   60               4                          1   0   0   0   1
  (lr)1-8   60               4                          1   0   0   0   1
  (lr)1-8   60               4                          1   0   0   0   1
  (lr)1-8   60               4                          1   0   0   0   1
  (lr)1-8   60               4                          1   0   0   0   1
  (lr)1-8   60               4                          1   0   0   0   1
  (lr)1-8   2                3                          1   0   0   0   0
  (lr)1-8   2                3                          1   0   0   0   0
  (lr)1-8   2                $\mathfrak{P}(2, 3)$       1   0   0   0   0
  (lr)1-8   2                3                          1   0   0   0   0
  (lr)1-8   3                4                          1   0   0   0   0
  (lr)1-8   1                1                          0   0   0   0   0
  (lr)1-8   1                2                          0   0   0   0   0
  (lr)1-8   3                $\mathfrak{P}(1, 2)$       1   0   0   1   0
  (lr)1-8   4                $\mathfrak{P}(2, 3)$       1   0   0   1   0
  (lr)1-8   3                $\mathfrak{P}(1, 2)$       1   0   0   1   0
  (lr)1-8   4                $\mathfrak{P}(2, 3)$       1   0   0   1   0
  (lr)1-8   4                4                          1   0   0   1   0
  (lr)1-8   4                4                          1   0   0   1   0
  (lr)1-8   6                4                          1   0   0   1   0
  (lr)1-8   2                1                          0   0   0   0   0
  (lr)1-8   2                1                          0   0   0   0   0
  (lr)1-8   40               1                          0   0   0   0   0
  (lr)1-8   15               1                          0   0   0   0   0
  (lr)1-8   15               1                          0   0   0   0   0
  (lr)1-8   22               1                          0   0   0   0   0
  (lr)1-8   22               1                          0   0   0   0   0
  (lr)1-8   100              4                          1   0   0   0   0
  --------- ---------------- -------------------------- --- --- --- --- ---

# B Virtual Machine Invocations {#sec:virtualmachineinvocations}

We now define the three practical instances where we wish to invoke a [pvm]{.smallcaps} instance as part of the protocol. In general, we avoid introducing unbounded data as part of the basic invocation arguments in order to minimize the chance of an unexpectedly large [ram]{.smallcaps} allocation, which could lead to gas inflation and unavoidable underflow. This makes for a more cumbersome interface, but one which is more predictable and easier to reason about.

## B.1 Host-Call Result Constants {#host-call-result-constants}

$\mathtt{NONE} = 2^{64} - 1$

:   The return value indicating an item does not exist.

$\mathtt{WHAT} = 2^{64} - 2$

:   Name unknown.

$\mathtt{OOB} = 2^{64} - 3$

:   The inner [pvm]{.smallcaps} memory index provided for reading/writing is not accessible.

$\mathtt{WHO} = 2^{64} - 4$

:   Index unknown.

$\mathtt{FULL} = 2^{64} - 5$

:   Storage full or resource already allocated.

$\mathtt{CORE} = 2^{64} - 6$

:   Core index unknown.

$\mathtt{CASH} = 2^{64} - 7$

:   Insufficient funds.

$\mathtt{LOW} = 2^{64} - 8$

:   Gas limit too low.

$\mathtt{HUH} = 2^{64} - 9$

:   The operation is invalid. For example, the item is already solicited, cannot be forgotten, or the service is insufficiently privileged.

$\mathtt{OK} = 0$

:   The return value indicating general success.

Inner [pvm]{.smallcaps} invocations have their own set of result codes:

$\mathtt{HALT} = 0$

:   The invocation completed and halted normally.

$\mathtt{PANIC} = 1$

:   The invocation completed with a panic.

$\mathtt{FAULT} = 2$

:   The invocation completed with a page fault.

$\mathtt{HOST} = 3$

:   The invocation completed with a host-call fault.

$\mathtt{OOG} = 4$

:   The invocation completed by running out of gas.

Note return codes for a host-call-request exit are any non-zero value less than $2^{64} - 13$.

## B.2 Is-Authorized Invocation {#sec:isauthorizedinvocation}

The Is-Authorized invocation is the first and simplest of the three, being totally stateless. It provides only host-call functions for inspecting its environment and parameters. It accepts as arguments only the work-package $\wpX$ and the core on which it should be executed, $c$. Formally, it is defined as $\Psi_I$: $$\begin{aligned}
  \label{eq:isauthinvocation}
  \Psi_I &\colon \abracegroup{
    \tuple{\workpackage, \coreindex} &\to \tuple{\blob \cup \workerror, \gas} \\
    \tup{\wpX, c} &\mapsto \begin{cases}
      \tup{\token{BAD}, 0} &\when \wpX_\wpNauthcode = \none \\
      \tup{\token{BIG}, 0} &\otherwhen \len{\wpX_\wpNauthcode} > \Cmaxauthcodesize \\
      \tup{\mathbf{r}, u} &\otherwise \\
      \multicolumn{2}{l}{\where \tup{u, \mathbf{r}, \none} = \Psi_M(\wpX_\wpNauthcode, 0, \Cpackageauthgas, \encode[2]{c}, F, \none)}\\
    \end{cases}\\
  } \\
  \label{eq:isauthorizedmutator}F \in \contextmutator{\set{\none}} &\colon
    \tup{n, \gascounter, \registers, \memory, \none} \mapsto \begin{cases}
      \Omega_G(\gascounter, \registers, \memory, \none) &\when n = \mathtt{gas} \\
      \Omega_\Gemini(\gascounter, \registers, \memory, \none, \wpX_\wpNauthcode) &\when n = \mathtt{grow\_heap} \\
      \Omega_Y(\gascounter, \registers, \memory, \none, \wpX, \none, \none, \none, \none, \none, \none) &\when n = \mathtt{fetch} \\
      \tup{\oog, 0, \registers', \memory, \none} &\otherwhen \gascounter < \Cgasunknown \\
      \tup{\blacktriangleright, \gascounter - \Cgasunknown, \registers', \memory, \none} &\otherwise \\
      \multicolumn{2}{l}{\where \registers' = \registers \exc \registers'_7 = \mathtt{WHAT}}
    \end{cases}\end{aligned}$$

## B.3 Refine Invocation {#sec:refineinvocation}

We define the Refine service-account invocation function as $\Psi_R$. It has no general access to the state of the JAM chain, with the slight exception being the ability to make a historical lookup. Beyond this it is able to create inner instances of the [pvm]{.smallcaps} and dictate pieces of data to export.

The historical-lookup host-call function, $\Omega_H$, is designed to give the same result regardless of the state of the chain for any time when auditing may occur (which we bound to be less than two epochs from being accumulated). The lookup anchor may be up to $\Cmaxlookupanchorage$ timeslots before the recent history and therefore adds to the potential age at the time of audit. We therefore set $\Cexpungeperiod$ to have a safety margin of eight hours: $$\Cexpungeperiod \equiv \Cmaxlookupanchorage + 4,800 = 19,200$$

The inner [pvm]{.smallcaps} invocation host-calls, meanwhile, depend on an integrated [pvm]{.smallcaps} type, which we shall denote $\pvmNinstance$. It holds a [pvm]{.smallcaps} program blob, instruction counter, [ram]{.smallcaps}, a flag denoting whether gas was already charged for the currently executing basic block, and the handle of the compiled program module from which it was instantiated: $$\label{eq:innerpvm}
  \pvmNinstance \equiv \tuple{\isa{\pgNcode}{\blob}, \isa{\pgNram}{\ram}, \isa{\pgNpc}{\pvmreg}, \isa{\pgNgaschargedflag}{\bool}, \isa{\pgNhandle}{\N}}$$

The Export host-call depends on two pieces of context; one sequence of segments (blobs of length $\Csegmentsize$) to which it may append, and the other an argument passed to the invocation function to dictate the number of segments prior which may be assumed to have already been appended. The latter value ensures that an accurate segment index can be provided to the caller.

Unlike the other invocation functions, the Refine invocation function implicitly draws upon some recent service account state item $\accounts$. The specific block from which this comes is not important, as long as it is no earlier than its work-package's lookup-anchor block. It explicitly accepts the work-package $p$ and the index of the work item to be refined, $i$ together with the core which is doing the refining $c$. Additionally, the authorizer trace $\mathbf{r}$ is provided together with all work items' import segments $\overline{\mathbf{i}}$ and an export segment offset $\segoff$. It results in a tuple of some error $\workerror$ or the refinement output blob (signalling success), the export sequence in the case of success and the gas used in evaluation. Formally: $$\begin{aligned}
  &\Psi_R \colon \abracegroup{
    \label{eq:refinvocation}
    \tuple{\coreindex, \N, \workpackage, \blob, \sequence{\sequence{\segment}}, \N} &\to \tuple{\blob \cup \workerror, \sequence{\segment}, \gas} \\
    \tup{c, i, p, \mathbf{r}, \overline{\mathbf{i}}, \segoff} &\mapsto \begin{cases}
      \tup{\token{BAD}, \sq{}, 0} &\when w_\wiNserviceindex \not\in \keys{\accounts} \vee \jamNblob = \none \\
      \tup{\token{BIG}, \sq{}, 0} &\otherwhen \len{\jamNblob} > \Cmaxservicecodesize \\
      &\otherwise: \\
      &\quad\using \mathbf{a} = \encode{c, i, w_\wiNserviceindex, \var{w_\wiNpayload}, \blake{p}}\\
      &\quad\also \tup{u, \mathbf{o}, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}} = \Psi_M(\jamNblob, 0, w_\wiNrefgaslimit, \mathbf{a}, F, \tup{\emptyset, \emptyset, \sq{}})\ \colon\\
      \tup{\mathbf{o}, \sq{}, u} &\quad\when \mathbf{o} \in \set{ \oog, \panic }  \\
      \tup{\mathbf{o}, \mathbf{e}, u} &\quad\otherwise \\
      \multicolumn{2}{l}{\where w = p_\wpNworkitems\subb{i}\;,\ \jamNblob = \histlookup(\accounts\subb{w_\wiNserviceindex}, (p_\wpNcontext)_\wcNlookupanchortime, w_\wiNcodehash)}
    \end{cases} \\
  } \\
  \label{eq:refinemutator}
  &F \in \contextmutator{\tuple{\dictionary{\N}{\pvmNinstance}, \dictionary{\N}{\pvmNmodule}, \sequence{\segment}}} \colon
    (n, \gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}) \mapsto \begin{cases}
      \Omega_G(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}) &\when n = \mathtt{gas} \\
      \Omega_\Gemini(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}, \jamNblob) &\when n = \mathtt{grow\_heap} \\
      \Omega_Y(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}, p, \zerohash, \mathbf{r}, i, \overline{\mathbf{i}}, \overline{\mathbf{x}}, \none) &\when n = \mathtt{fetch}\\
      \Omega_H(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}, w_\wiNserviceindex, \accounts, (p_\wpNcontext)_\wcNlookupanchortime) &\when n = \mathtt{historical\_lookup}\\
      \Omega_E(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}, \segoff) &\when n = \mathtt{export}\\
      \Omega_\Gamma(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}, w_\wiNserviceindex, \accounts, (p_\wpNcontext)_\wcNlookupanchortime) &\when n = \mathtt{compile}\\
      \Omega_M(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}) &\when n = \mathtt{machine}\\
      \Omega_P(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}) &\when n = \mathtt{peek}\\
      \Omega_O(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}) &\when n = \mathtt{poke}\\
      \Omega_Z(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}) &\when n = \mathtt{pages}\\
      \Omega_K(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}) &\when n = \mathtt{invoke}\\
      \Omega_X(\gascounter, \registers, \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}) &\when n = \mathtt{expunge}\\
      \tup{\oog, 0, \registers', \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}} &\otherwhen \gascounter < \Cgasunknown\\
      \tup{\blacktriangleright, \gascounter - \Cgasunknown, \registers', \memory, \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}} &\otherwise\\
      \multicolumn{2}{l}{\where \registers' = \registers \exc \registers'_7 = \mathtt{WHAT}} \\
      \multicolumn{2}{l}{\also \overline{\mathbf{x}} = \sq{\build{
        \sq{\build{
          \mathbf{x}
        }{
          \tup{\blake{\mathbf{x}}, \len{\mathbf{x}}} \orderedin \wiX_\wiNextrinsics
        }}
      }{
        \wiX \orderedin p_\wpNworkitems
      }}}
    \end{cases}\end{aligned}$$

## B.4 Accumulate Invocation {#sec:accumulateinvocation}

Since this is a transition which can directly affect a substantial amount of on-chain state, our invocation context is accordingly complex. It is a tuple with elements for each of the aspects of state which can be altered through this invocation and beyond the account of the service itself includes the deferred transfer list and several dictionaries for alterations to preimage lookup state, core assignments, validator key assignments, newly created accounts and alterations to account privilege levels.

Formally, we define our result context to be $\implications$, and our invocation context to be a pair of these contexts, $\implications \times \implications$ (and thus for any value $\imX \in \implications$ there exists $\imX^2 \in \implications \times \implications$), with one dimension being the regular dimension and generally named $\imX$ and the other being the exceptional dimension and being named $\imY$. The only function which actually alters this second dimension is $\mathtt{checkpoint}$, $\Omega_C$ and so it is rarely seen. $$\begin{aligned}
\label{eq:implications}
  \implications &\equiv \tuple{
    \isa{\imNid}{\serviceid},
    \isa{\imNstate}{\partialstate},
    \isa{\imNmodifiedaccounts}{\protoset{\serviceid}},
    \isa{\imNnextfreeid}{\serviceid},
    \isa{\imNxfers}{\defxfers},
    \isa{\imNyield}{\optional{\hash}},
    \isa{\imNprovisions}{\protoset{\tuple{\serviceid, \blob}}}
  }\\
  \forall \imX \in \implications :
    \imX_\imNself &\equiv (\imX_\imNstate)_\psNaccounts\subb{\imX_\imNid}\end{aligned}$$

We define a convenience equivalence $\imX_\imNself$ to easily denote the accumulating service account.

We track both regular and exceptional dimensions within our context mutator, but collapse the result of the invocation to one or the other depending on whether the termination was regular or exceptional (i.e. out-of-gas or panic).

We define $\Psi_A$, the Accumulation invocation function as: $$\begin{gathered}
  \label{eq:accinvocation}
  \Psi_A \colon\abracegroup{
    \tuple{
      \partialstate, \timeslot, \serviceid, \gas, \sequence{\operandtuple \cup \defxfer}
    }
    &\to \acconeout \\
    \tup{\aoNpoststate, t, s, g, \mathbf{i}} &\mapsto \begin{cases}
      \tup{
        \aoNpoststate,
        \is{\aoNmodifiedaccounts}{\emset},
        \is{\aoNdefxfers}{\sq{}},
        \is{\aoNyield}{\none},
        \is{\aoNgasused}{0},
        \is{\aoNprovisions}{\sq{}}
      }
        &\when s \not\in \keys{\aoNpoststate_\psNaccounts} \\
      \tup{
        \is{\aoNpoststate}{\mathbf{s}},
        \aoNmodifiedaccounts,
        \is{\aoNdefxfers}{\sq{}},
        \is{\aoNyield}{\none},
        \is{\aoNgasused}{0},
        \is{\aoNprovisions}{\sq{}}
      }
        &\otherwhen \jamNblob = \none \vee \len{\jamNblob} > \Cmaxservicecodesize \\
      C(\Psi_M(\jamNblob, 5, g, \encode{t, s, \len{\mathbf{i}}}, F, I(\mathbf{s}, \aoNmodifiedaccounts, s)^2))
        &\otherwise
    \end{cases} \\
    &\phantom{{}\mapsto{}} \where \jamNblob = \aoNpoststate_\psNaccounts\subb{s}_\saNcode \\
    &\phantom{{}\mapsto{}} \also \mathbf{s}= \aoNpoststate\exc \abracegroup{
      \mathbf{s}_\psNaccounts\subb{s}_\saNbalance &= \aoNpoststate_\psNaccounts\subb{s}_\saNbalance + \!\!\!\!\!\sum_{r \orderedin \mathbf{x}, r_\dxNdestsupervisor = \bot}\!\!\!\!\!r_\dxNamount \\
      \mathbf{s}_\psNaccounts\subb{s}_\saNsupervisorbalance &= \aoNpoststate_\psNaccounts\subb{s}_\saNsupervisorbalance + \!\!\!\!\!\sum_{r \orderedin \mathbf{x}, r_\dxNdestsupervisor = \top}\!\!\!\!\!r_\dxNamount
    } \\
    &\phantom{{}\mapsto{}} \also \aoNmodifiedaccounts = \set{\build{s}{r \in \mathbf{x}}} \\
    &\phantom{{}\mapsto{}} \also \mathbf{x} = \sq{\build{i}{
      i \orderedin \mathbf{i} ,
      i \in \defxfer
    }}
  }\\
  I\colon\abracegroup{
    \tuple{\partialstate, \protoset{\serviceid}, \serviceid} &\to \implications\\
    \tup{\imNstate, \imNmodifiedaccounts, \imNid} &\mapsto \tup{
      \imNid,
      \imNstate,
      \imNmodifiedaccounts,
      \imNnextfreeid,
      \is{\imNxfers}{\sq{}},
      \is{\imNyield}{\none},
      \is{\imNprovisions}{\sq{}}
    }\\
    &\qquad\where \imNnextfreeid = \text{check}((\decode[4]{\blake{\encode{\imNid, \entropyaccumulator', \H_\Ntimeslot}}} \bmod (2^{32}-\Cminpublicindex-2^8)) + \Cminpublicindex) \\
  }\\
  F \in \contextmutator{\implicationspair} \colon \tup{n, \gascounter, \registers, \memory, \imXY} \mapsto \begin{cases}
    \Omega_G(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{gas} \\
    \Omega_\Gemini(\gascounter, \registers, \memory, \imXY, \jamNblob) &\when n = \mathtt{grow\_heap} \\
    \Omega_Y(\gascounter, \registers, \memory, \imXY, \none, \entropyaccumulator', \none, \none, \none, \none, \mathbf{i}) &\when n = \mathtt{fetch}\\
    \Omega_R(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{read} \\
    \Omega_W(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{write} \\
    \Omega_L(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{lookup} \\
    \Omega_I(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{info} \\
    \Omega_B(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{bless}\\
    \Omega_A(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{assign}\\
    \Omega_D(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{designate}\\
    \Omega_C(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{checkpoint} \\
    \Omega_N(\gascounter, \registers, \memory, \imXY, \H_\Ntimeslot) &\when n = \mathtt{new} \\
    \Omega_V(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{supervisor} \\
    \Omega_U(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{upgrade} \\
    \Omega_T(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{transfer} \\
    \Omega_J(\gascounter, \registers, \memory, \imXY, \H_\Ntimeslot) &\when n = \mathtt{eject} \\
    \Omega_Q(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{query} \\
    \Omega_S(\gascounter, \registers, \memory, \imXY, \H_\Ntimeslot) &\when n = \mathtt{solicit} \\
    \Omega_F(\gascounter, \registers, \memory, \imXY, \H_\Ntimeslot) &\when n = \mathtt{forget} \\
    \Omega_\Taurus(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{yield} \\
    \Omega_\Aries(\gascounter, \registers, \memory, \imXY) &\when n = \mathtt{provide} \\
    \tup{\oog, 0, \registers', \memory, \imXY} &\otherwhen \gascounter < \Cgasunknown\\
    \tup{\blacktriangleright, \gascounter - \Cgasunknown, \registers', \memory, \imXY} &\otherwise\\
    \multicolumn{2}{l}{\where \registers' = \registers \exc \registers'_7 = \mathtt{WHAT}}
  \end{cases} \\
  C\colon\abracegroup{
    \tuple{\gas, \blob \cup \set{\oog, \panic}, \implicationspair} &\to \acconeout \\
    \tup{\aoNgasused, \mathbf{o}, \imXY} &\mapsto \begin{cases}
      \tup{
        \is{\aoNpoststate}{\imY_\imNstate},
        \is{\aoNmodifiedaccounts}{\imY_\imNmodifiedaccounts},
        \is{\aoNdefxfers}{\imY_\imNxfers},
        \is{\aoNyield}{\imY_\imNyield},
        \aoNgasused,
        \is{\aoNprovisions}{\imY_\imNprovisions}
      } & \when \mathbf{o} \in \set{\oog, \panic} \\
      \tup{
        \is{\aoNpoststate}{\imX_\imNstate},
        \is{\aoNmodifiedaccounts}{\imX_\imNmodifiedaccounts},
        \is{\aoNdefxfers}{\imX_\imNxfers},
        \is{\aoNyield}{\mathbf{o}},
        \aoNgasused,
        \is{\aoNprovisions}{\imX_\imNprovisions}
      } & \otherwhen \mathbf{o} \in \hash \\
      \tup{
        \is{\aoNpoststate}{\imX_\imNstate},
        \is{\aoNmodifiedaccounts}{\imX_\imNmodifiedaccounts},
        \is{\aoNdefxfers}{\imX_\imNxfers},
        \is{\aoNyield}{\imX_\imNyield},
        \aoNgasused,
        \is{\aoNprovisions}{\imX_\imNprovisions}
      } & \otherwise \\
    \end{cases}
  }\end{gathered}$$

The mutator $F$ governs how this context will alter for any given parameterization, and the collapse function $C$ selects one of the two dimensions of context depending on whether the virtual machine's halt was regular or exceptional.

The initializer function $I$ maps some partial state, a set identifying modified services, and a service account index to yield a mutator context such that no further alterations to the given state are implied in either exit scenario. Note that the component $\imNnextfreeid$ utilizes the random accumulator $\entropyaccumulator'$ and the block's timeslot $\H_\Ntimeslot$ to create a deterministic sequence of identifiers which are extremely likely to be unique.

Concretely, we create the identifier from the Blake2 hash of the identifier of the creating service, the current random accumulator $\entropyaccumulator'$ and the block's timeslot. Thus, within a service's accumulation it is almost certainly unique, but it is not necessarily unique across all services, nor at all times in the past. We utilize a *check* function to find the first such index in this sequence which does not already represent a service: $$\label{eq:newserviceindex}
  \text{check}(i \in \serviceid) \equiv \begin{cases}
    i &\when i \not\in \keys{\aoNpoststate_\psNaccounts} \\
    \text{check}((i - \Cminpublicindex + 1) \bmod (2^{32}-2^8-\Cminpublicindex) + \Cminpublicindex)&\otherwise
  \end{cases}$$

n.b. In the highly unlikely event that a block executes to find that a single service index has inadvertently been attached to two different services, then the block is considered invalid. Since no service can predict the identifier sequence ahead of time, they cannot intentionally disadvantage the block author.

## B.5 Host Functions {#host-functions}

We come now to defining the host functions which are utilized by the [pvm]{.smallcaps} invocations. These map some [pvm]{.smallcaps} state, including invocation context $\context$, possibly together with some additional parameters, to a new [pvm]{.smallcaps} state.

All host functions are of the form $\tup{\execst^* \in \set{\blacktriangleright, \panic, \oog}, \gascounter^* \in \gas, \registers^* \in \sequence[13]{\pvmreg}, \memory^* \in \ram, \context^*} = \Omega_\square(\gascounter \in \gas, \registers \in \sequence[13]{\pvmreg}, \memory \in \ram, \context, \dots)$. The gas cost of a host-call is given by $g$, defined in the tables below; should there be insufficient gas to cover this cost, $\execst^* = \oog$ is returned, all remaining gas is consumed, and registers, memory and context are left unchanged. Formally: $$\begin{aligned}
  \gascounter^* &\equiv \max(\gascounter - g, 0)\quad\text{unless $\gascounter^*$ is explicitly defined below} \\
  \tup{\execst^*, \registers^*, \memory^*, \context^*} &\equiv \begin{cases}
    \tup{\oog, \registers, \memory, \context} &\when \gascounter < g \\
    \tup{\execst', \registers', \memory', \context'} &\otherwise
  \end{cases}\end{aligned}$$

Memory-sized gas for host-calls is given by a rate $L$ (gas per 1024 octets) and size $\ell$ (octets). The following defines the gas cost for such a size: $$\label{eq:fnmemgas}
  \fnmemgas(L, \ell) \equiv \ceil{\frac{L \cdot \ell}{1024}}$$ With base cost $c$, total gas is $c + \fnmemgas(L, \ell)$. The host-call tables below use this formula for all memory-sized terms.

When transitioning [pvm]{.smallcaps} state for a host-call, a number of conditions typically hold true and host functions are defined essentially by their exceptions to these rules. Specifically, the machine does not halt, and [ram]{.smallcaps}, registers and context are unchanged. Formally: $$\execst' \equiv \blacktriangleright,\quad \registers' \equiv \registers,\quad \memory' \equiv \memory,\quad \context' \equiv \context\qquad\text{except as indicated below}$$

### B.5.1 General Functions {#sec:generalfunctions}

These make no assumptions about the context $\context$; it is always passed through untouched, i.e. $\context' = \context$.

= 1.5mm = 2mm

  ------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                            
  **Identifier**            
  **Gas usage (**$g$**)**   
  (lr)1-1(lr)2-2            
  `gas` = 0                 $\begin{aligned}
                                \registers'_7 &\equiv \gascounter^* \\
                                g &\equiv \CgasG
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `grow_heap` = 1           $\begin{aligned}
                                % This hostcall can be used to expand the RW data region of memory, or to query its size.
                                %
                                % It takes a single argument: the index of last writable page (plus one) the user would like
                                % to be able to access within the RW data region of the address space.
                                %
                                % It returns the index (plus one) of the last writable page in the RW data region, regardless
                                % of whether anything has changed.
                                %
                                % Extract the RO data size and the stack size from the JAM program blob.
                                \using (\mathbf{o}, s) &\mapsto \jamNblob \text{ according to eq. \ref{eq:jamblobformat}} \\
                                % Page index of the start of the RW data region.
                                \using a &= \frac{2\Cpvminitzonesize + \rnq{\len{\mathbf{o}}}}{\Cpvmpagesize} \\
                                % Page index plus one of the last possible RW data region page.
                                \using b &= \frac{2^{32} - 3\Cpvminitzonesize - \Cpvminitinputsize - \rnq{s}}{\Cpvmpagesize} \\
                                % Current writable page count of the RW data region.
                                \using c &= |\set{\build{p \in \Nclamp{a}{b}}{\memory_\ramNaccess\subb{p} = \mathrm{W}}}| \\
                                % Current heap pointer.
                                \using h &= a + c \\
                                \registers'_7 &\equiv \begin{cases}
                                  % Do nothing if the heap is large enough already, or if the requested size was too large.
                                  h &\when \registers_7 \leq h \lor \registers_7 > b \\
                                  % Expand the accessible RW data region.
                                  \registers_7 &\otherwise
                                \end{cases}\\
                                (\memory'_\ramNaccess)\interval{a}{\registers_7'} &\equiv \sq{\mathrm{W}, \dots, \mathrm{W}} \\
                                g &\equiv \CgasGeminiconst + (\registers_7' - h) \cdot \CgasGeminilinear
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `fetch` = 2               $\begin{aligned}
                                \using \mathbf{v} &= \begin{cases}
                                  \mathbf{c} &\when \registers_{10} = 0 \\
                                  \multicolumn{2}{l}{\where \mathbf{c} = \encode{
                                    \begin{aligned}
                                      &\encode[8]{\Citemdeposit},
                                      \encode[8]{\Cbytedeposit},
                                      \encode[8]{\Cbasedeposit},
                                      \encode[2]{\Ccorecount},
                                      \encode[4]{\Cexpungeperiod},
                                      \encode[4]{\Cepochlen},
                                      \encode[8]{\Creportaccgas},\\
                                      &\encode[8]{\Cpackageauthgas},
                                      \encode[8]{\Cpackagerefgas},
                                      \encode[8]{\Cblockaccgas},
                                      \encode[2]{\Crecenthistorylen},
                                      \encode[2]{\Cmaxpackageitems},
                                      \encode[2]{\Cmaxreportdeps},
                                      \encode[2]{\Cmaxblocktickets},\\
                                      &\encode[4]{\Cmaxlookupanchorage},
                                      \encode[2]{\Cauthpoolsize},
                                      \encode[2]{\Cslotseconds},
                                      \encode[2]{\Cauthqueuesize},
                                      \encode[2]{\Crotationperiod},
                                      \encode[2]{\Cmaxpackagexts},
                                      \encode[2]{\Cassurancetimeoutperiod},\\
                                      &\encode[4]{\Cmaxauthcodesize},
                                      \encode[4]{\Cmaxinputsize},
                                      \encode[4]{\Cmaxservicecodesize},
                                      \encode[4]{\Cmaxpackageimports},
                                      \encode[4]{\Cmaxreportvarsize},\\
                                      &\encode[4]{\Cmemosize},
                                      \encode[4]{\Cmaxpackageexports},
                                      \encode[4]{\Cepochtailstart}
                                    \end{aligned}
                                  }}\\
                                  n &\when n \ne \none \wedge \registers_{10} = 1 \\
                                  \mathbf{r} &\when \mathbf{r} \ne \none \wedge \registers_{10} = 2 \\
                                  \overline{\mathbf{x}}[\registers_{11}]_{\registers_{12}} &\when \overline{\mathbf{x}} \ne \none \wedge \registers_{10} = 3 \wedge \registers_{11} < \len{\overline{\mathbf{x}}} \wedge \registers_{12} < \len{\overline{\mathbf{x}}[\registers_{11}]} \\
                                  \overline{\mathbf{x}}\subb{i}_{\registers_{11}} &\when \overline{\mathbf{x}} \ne \none \wedge i \ne \none \wedge \registers_{10} = 4 \wedge \registers_{11} < \len{\overline{\mathbf{x}}\subb{i}} \\
                                  \overline{\mathbf{i}}[\registers_{11}]_{\registers_{12}} &\when \overline{\mathbf{i}} \ne \none \wedge \registers_{10} = 5 \wedge \registers_{11} < \len{\overline{\mathbf{i}}} \wedge \registers_{12} < \len{\overline{\mathbf{i}}[\registers_{11}]} \\
                                  \overline{\mathbf{i}}\subb{i}_{\registers_{11}} &\when \overline{\mathbf{i}} \ne \none \wedge i \ne \none \wedge \registers_{10} = 6 \wedge \registers_{11} < \len{\overline{\mathbf{i}}\subb{i}} \\
                                  \encode{p} &\when p \ne \none \wedge \registers_{10} = 7 \\
                                  p_\wpNauthconfig &\when p \ne \none \wedge \registers_{10} = 8 \\
                                  p_\wpNauthtoken &\when p \ne \none \wedge \registers_{10} = 9 \\
                                  \encode{p_\wpNcontext} &\when p \ne \none \wedge \registers_{10} = 10 \\
                                  \encode{\var{\sq{\build{S(w)}{w \orderedin p_\wpNworkitems}}}} &\when p \ne \none \wedge \registers_{10} = 11 \\
                                  S(p_\wpNworkitems[\registers_{11}]) &\when p \ne \none \wedge \registers_{10} = 12 \wedge \registers_{11} < \len{p_\wpNworkitems} \\
                                  \multicolumn{2}{l}{\where S(w) \equiv \encode{\encode[4]{w_\wiNserviceindex}, w_\wiNcodehash, \encode[8]{w_\wiNrefgaslimit, w_\wiNaccgaslimit}, \encode[2]{w_\wiNexportcount, \len{w_\wiNimportsegments}, \len{w_\wiNextrinsics}}, \encode[4]{\len{w_\wiNpayload}}}} \\
                                  p_\wpNworkitems[\registers_{11}]_\wiNpayload &\when p \ne \none \wedge \registers_{10} = 13 \wedge \registers_{11} < \len{p_\wpNworkitems} \\
                                  \encode{\var{\mathbf{i}}} &\when \mathbf{i} \ne \none \wedge \registers_{10} = 14 \\
                                  \encode{\mathbf{i}[\registers_{11}]} &\when \mathbf{i} \ne \none \wedge \registers_{10} = 15 \wedge \registers_{11} < \len{\mathbf{i}} \\
                                  \none &\otherwise
                                \end{cases} \\
                                \using \sq{o, f_0, z} &= \registers\subrange{7}{3} \\
                                \using f &= \min(f_0, \len{\mathbf{v}}) \\
                                \using l &= \min(z, \len{\mathbf{v}} - f) \\
                                \tup{\execst', \registers'_7, \memory'\subrange{o}{l}} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \memory\subrange{o}{l}} &\when \Nrange{o}{l} \not\subseteq \writable{\memory} \\
                                  \tup{\blacktriangleright, \mathtt{NONE}, \memory\subrange{o}{l}} &\otherwhen \mathbf{v} = \none \\
                                  \tup{\blacktriangleright, \len{\mathbf{v}}, \mathbf{v}\subrange{f}{l}} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \begin{cases}
                                  \CgasYc{\registers_{10}} + \fnmemgas(\CgasYl{\registers_{10}}, z) &\when \registers_{10} < 16 \\
                                  \CgasYunknown &\otherwise
                                \end{cases}
                              \end{aligned}$
  ------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### B.5.2 Refine Functions {#sec:refinefunctions}

These assume some refine context triple $\tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}} \in \tuple{\dictionary{\N}{\pvmNinstance}, \dictionary{\N}{\pvmNmodule}, \sequence{\segment}}$, which are all initially empty. $$\context \equiv \tup{\mathbf{m}, \pvmNmoduleNmap, \mathbf{e}}\ ,\qquad \context' \equiv \tup{\mathbf{m}', \pvmNmoduleNmap', \mathbf{e}'}$$

  ------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                            
  **Identifier**            
  **Gas usage (**$g$**)**   
  (lr)1-1(lr)2-2            
  `historical_lookup` = 7   $\begin{aligned}
                                \using \mathbf{a} &= \begin{cases}
                                  \mathbf{d}\subb{s} &\when \registers_7 = 2^{64} - 1 \\
                                  \mathbf{d}[\registers_7] &\otherwise
                                \end{cases} \\
                                \using \sq{h, o} &= \registers\subrange{8}{2} \\
                                \using z &= \registers_{11} \\
                                \using \mathbf{v} &= \begin{cases}
                                  \error &\when \Nrange{h}{32} \not\subseteq \readable{\memory} \\
                                  \none &\otherwhen \mathbf{a} = \none \\
                                  \histlookup(\mathbf{a}, t, \memory\subrange{h}{32}) &\otherwise \\
                                \end{cases} \\
                                \using f &= \min(\registers_{10}, \len{\mathbf{v}}) \\
                                \using l &= \min(z, \len{\mathbf{v}} - f) \\
                                \tup{\execst', \registers'_7, \memory'\subrange{o}{l}} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \memory\subrange{o}{l}} &\when \mathbf{v} = \error \vee \Nrange{o}{l} \not\subseteq \writable{\memory}\\
                                  \tup{\blacktriangleright, \mathtt{NONE}, \memory\subrange{o}{l}} &\otherwhen \mathbf{v} = \none \\
                                  \tup{\blacktriangleright, \len{\mathbf{v}}, \mathbf{v}\subrange{f}{l}} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasHconst + \fnmemgas(\CgasHlinear, z)
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `export` = 8              $\begin{aligned}
                                \using p &= \registers_7 \\
                                \using z &= \min(\registers_8, \Csegmentsize) \\
                                \using \mathbf{x} &= \begin{cases}
                                  \zeropad{\Csegmentsize}{{\memory}\subrange{p}{z}} &\when \Nrange{p}{z} \subseteq \readable{\memory}\\
                                  \error &\otherwise
                                \end{cases}\\
                                \tup{\execst', \registers'_7, \mathbf{e}'} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \mathbf{e}} &\when \mathbf{x} = \error \\
                                  \tup{\blacktriangleright, \mathtt{FULL}, \mathbf{e}} &\otherwhen \segoff+\len{\mathbf{e}} \ge \Cmaxpackageexports \\
                                  \tup{\blacktriangleright, \segoff + \len{\mathbf{e}}, \mathbf{e} \append \mathbf{x}} &\otherwise
                                \end{cases} \\
                                g &\equiv \CgasE
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `compile` = 9             $\begin{aligned}
                                \using \sq{m, p, l, f, i} &= \registers\subrange{7}{5} \\
                                \using \mathbf{a} &= \begin{cases}
                                  \mathbf{d}\subb{s} &\when i = 2^{64} - 1 \\
                                  \mathbf{d}\subb{i} &\otherwise
                                \end{cases} \\
                                \using \mathbf{p} &= \begin{cases}
                                  \memory\subrange{p}{l} &\when m = 0 \wedge \Nrange{p}{l} \subseteq \readable{\memory} \\
                                  \error &\otherwhen m = 0 \vee (m = 1 \wedge \Nrange{p}{32} \not\subseteq \readable{\memory}) \\
                                  \mathbf{h}\subrange{f^*}{l^*} &\otherwhen m = 1 \wedge \mathbf{a} \ne \none \wedge \mathbf{h} \ne \none \\
                                  \multicolumn{2}{l}{\where \mathbf{h} = \histlookup(\mathbf{a}, t, \memory\subrange{p}{32}),\ f^* = \min(f, \len{\mathbf{h}}),\ l^* = \min(l, \len{\mathbf{h}} - f^*)} \\
                                  \none &\otherwise
                                \end{cases} \\
                                \using \mathbf{H} &= \keys{\pvmNmoduleNmap} \cup \set{\mathbf{m}\subb{n}_\pgNhandle : n \in \keys{\mathbf{m}}} \\
                                \using k &= \min(n \in \N : n \not\in \mathbf{H}) \\
                                \tup{\execst', \registers'_7, \pvmNmoduleNmap'} &\equiv \begin{cases}
                                  \tup{\blacktriangleright, \mathtt{FULL}, \pvmNmoduleNmap} &\when \len{\mathbf{H}} \ge 128 \\
                                  \tup{\panic, \registers_7, \pvmNmoduleNmap} &\otherwhen \mathbf{p} = \error \\
                                  \tup{\blacktriangleright, \mathtt{NONE}, \pvmNmoduleNmap} &\otherwhen m = 1 \wedge \mathbf{p} = \none \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \pvmNmoduleNmap} &\otherwhen \mathbf{p} = \none \vee \text{deblob}(\mathbf{p}, 0) = \error \\
                                  \tup{\blacktriangleright, k, \pvmNmoduleNmap \cup \set{\kv{k}{\mathbf{p}}} } &\otherwise \\
                                \end{cases} \\
                                g &\equiv \begin{cases}
                                  \CgasGammamemconst + \fnmemgas(\CgasGammamemlinear, l) &\when m = 0 \\
                                  \CgasGammadbconst + \fnmemgas(\CgasGammadblinear, l) &\when m = 1 \\
                                  \CgasGammamemconst &\otherwise
                                \end{cases}
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `machine` = 10            $\begin{aligned}
                                \using \sq{h, i} &= \registers\subrange{7}{2} \\
                                \using n &= \min(n \in \N : n \not\in \keys{\mathbf{m}}) \\
                                \using \mathbf{u} &= \tup{\is{\ramNvalue}{[0, 0, \dots]},\is{\ramNaccess}{[\none, \none, \dots]}} \\
                                \tup{\execst', \registers'_7, \mathbf{m}'} &\equiv \begin{cases}
                                  \tup{\blacktriangleright, \mathtt{FULL}, \mathbf{m}} &\when \len{\mathbf{m}} \ge 63 \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \mathbf{m}} &\otherwhen h \not\in \keys{\pvmNmoduleNmap} \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \mathbf{m}} &\otherwhen \text{deblob}(\pvmNmoduleNmap\subb{h}, i) = \error \\
                                  \tup{\blacktriangleright, n, \mathbf{m} \cup \set{\kv{n}{\tup{\pvmNmoduleNmap\subb{h}, \mathbf{u}, i, \bot, h}}} } &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasM
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `peek` = 11               $\begin{aligned}
                                \using \sq{n, o, s, z} &= \registers\subrange{7}{4} \\
                                \tup{\execst', \registers'_7, {\memory}'} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, {\memory}} &\when \Nrange{o}{z} \not\subseteq \writable{\memory} \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, {\memory}} &\otherwhen n \not\in \keys{\mathbf{m}} \\
                                  \tup{\blacktriangleright, \mathtt{OOB}, {\memory}} &\otherwhen \Nrange{s}{z} \not\subseteq \readable{\mathbf{m}\subb{n}_\pgNram} \\
                                  \tup{\blacktriangleright, \mathtt{OK}, {\memory}'} &\otherwise \\
                                  \multicolumn{2}{l}{\where {\memory}' = {\memory}\exc {\memory}\subrange{o}{z} = (\mathbf{m}\subb{n}_\pgNram)\subrange{s}{z}}
                                \end{cases} \\
                                g &\equiv \CgasPconst + \fnmemgas(\CgasPlinear, z)
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `poke` = 12               $\begin{aligned}
                                \using \sq{n, s, o, z} &= \registers\subrange{7}{4} \\
                                \tup{\execst', \registers'_7, \mathbf{m}'} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \mathbf{m}} &\when \Nrange{s}{z} \not\subseteq \readable{\memory} \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \mathbf{m}} &\otherwhen n \not\in \keys{\mathbf{m}} \\
                                  \tup{\blacktriangleright, \mathtt{OOB}, \mathbf{m}} &\otherwhen \Nrange{o}{z} \not\subseteq \writable{\mathbf{m}\subb{n}_\pgNram} \\
                                  \tup{\blacktriangleright, \mathtt{OK}, \mathbf{m}'}  &\otherwise \\
                                  \multicolumn{2}{l}{\where \mathbf{m}' = \mathbf{m} \exc (\mathbf{m}'\subb{n}_\pgNram)\subrange{o}{z} = {\memory}\subrange{s}{z}}
                                \end{cases} \\
                                g &\equiv \CgasOconst + \fnmemgas(\CgasOlinear, z)
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `pages` = 13              $\begin{aligned}
                                \using \sq{n, p, c, r} &= \registers\subrange{7}{4} \\
                                \using \mathbf{u} &= \begin{cases}
                                  \mathbf{m}\subb{n}_\pgNram &\when n \in \keys{\mathbf{m}} \\
                                  \error &\otherwise\\
                                \end{cases} \\
                                \using \mathbf{u}' &= \mathbf{u} \exc \begin{cases}
                                  (\mathbf{u}'_\ramNvalue)_{p\Cpvmpagesize\dots+c\Cpvmpagesize} = \begin{cases}
                                   \sq{0, 0, \dots} &\when r < 3 \\
                                    (\mathbf{u}_\ramNvalue)_{p\Cpvmpagesize\dots+c\Cpvmpagesize} &\otherwise
                                  \end{cases} \\
                                  (\mathbf{u}'_\ramNaccess)\subrange{p}{c} = \begin{cases}
                                    \sq{\none, \none, \dots} &\when r = 0 \\
                                    \sq{\mathrm{R}, \mathrm{R}, \dots} &\when r \in \set{1, 3} \\
                                    \sq{\mathrm{W}, \mathrm{W}, \dots} &\when r \in \set{2, 4} \\
                                  \end{cases}
                                \end{cases}\\
                                \tup{\registers'_7, \mathbf{m}'} &\equiv \begin{cases}
                                  \tup{\mathtt{WHO}, \mathbf{m}} &\when \mathbf{u} = \error \\
                                  \tup{\mathtt{HUH}, \mathbf{m}} &\otherwhen r > 4 \vee p < 16 \vee p+c \ge \nicefrac{2^{32}}{\Cpvmpagesize} \\
                                  \tup{\mathtt{HUH}, \mathbf{m}} &\otherwhen r > 2 \wedge (\mathbf{u}_\ramNaccess)\subrange{p}{c} \ni \none \\
                                  \tup{\mathtt{OK}, \mathbf{m}'} &\otherwise\,,\ \where \mathbf{m}' = \mathbf{m} \exc \mathbf{m}'\subb{n}_\pgNram = \mathbf{u}' \\
                                \end{cases} \\
                                g &\equiv \begin{cases}
                                  \CgasZfreeconst + c \cdot \CgasZfreelinear &\when r = 0 \\
                                  \CgasZallocconst + c \cdot \CgasZalloclinear &\when r \in \set{1, 2} \\
                                  \CgasZsetmodeconst + c \cdot \CgasZsetmodelinear &\when r \in \set{3, 4} \\
                                  \CgasZinvalid &\otherwise
                                \end{cases}
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `invoke` = 14             $\begin{aligned}
                                \using \sq{n, o} &= \registers_{7, 8} \\
                                \using \tup{g_R, \mathbf{w}} &= \begin{cases}
                                  \tup{g_R, \mathbf{w}}: \encode[8]{g_R} \concat \encode[8]{\mathbf{w}} = {\memory}\subrange{o}{112} &\when \Nrange{o}{112} \subseteq \writable{{\memory}} \\
                                  %\tup{\decode[8]{\memr\subrange{o}{8}}, \sq{\build{\decode[4]{\memr\subrange{o+8+8x}{8}}}{x \orderedin \Nmax{13}}}} &\when \Nrange{o}{60} \subset \writable_\mem} \\
                                  \tup{0, \error} &\otherwise
                                \end{cases} \\
                                \using \tup{c, i', g_R', \pgNgaschargedflag', \mathbf{w}', \mathbf{u}'} &= \Psi(\mathbf{m}\subb{n}_\pgNcode, \mathbf{m}\subb{n}_\pgNpc, g_R, \mathbf{m}\subb{n}_{\pgNgaschargedflag}, \mathbf{w}, \mathbf{m}\subb{n}_\pgNram)\\
                                \using {\memory}^* &= {\memory}\exc {\memory}^*\subrange{o}{112} = \encode[8]{g_R'} \concat \encode[8]{\mathbf{w}'}\\
                                \using \mathbf{m}^* &= \mathbf{m} \exc \begin{cases}
                                  \mathbf{m}^*\subb{n}_\pgNram = \mathbf{u}'\\
                                  \mathbf{m}^*\subb{n}_\pgNpc = \begin{cases}
                                    i' + \text{skip}(i') + 1 &\when c \in \set{ \host } \times \pvmreg\\
                                    i' &\otherwise
                                  \end{cases}\\
                                  \mathbf{m}^*\subb{n}_{\pgNgaschargedflag} = \pgNgaschargedflag'\\
                                \end{cases}\\
                                \tup{\execst', \registers'_7, \registers'_8, {\memory}', \mathbf{m}'} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \registers_8, {\memory}, \mathbf{m}} &\when \mathbf{w} = \error \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \registers_8, {\memory}, \mathbf{m}} &\otherwhen n \not\in \keys{\mathbf{m}} \\
                                  \tup{\blacktriangleright, \mathtt{HOST}, h, {\memory}^*, \mathbf{m}^*} &\otherwhen c = \host \times h \\
                                  \tup{\blacktriangleright, \mathtt{FAULT}, x, {\memory}^*, \mathbf{m}^*} &\otherwhen c = \fault \times x \\
                                  \tup{\blacktriangleright, \mathtt{OOG}, \registers_8, {\memory}^*, \mathbf{m}^*} &\otherwhen c = \oog \\
                                  \tup{\blacktriangleright, \mathtt{PANIC}, \registers_8, {\memory}^*, \mathbf{m}^*} &\otherwhen c = \panic \\
                                  \tup{\blacktriangleright, \mathtt{HALT}, \registers_8, {\memory}^*, \mathbf{m}^*} &\otherwhen c = \halt \\
                                \end{cases} \\
                                g &\equiv \CgasK + g_R \\
                                \gascounter^* &\equiv \max(\gascounter - g, 0) + \begin{cases}
                                  0 &\when \mathbf{w} = \error \vee n \not\in \keys{\mathbf{m}} \vee \gascounter < g \\
                                  g_R' &\otherwise
                                \end{cases}
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `expunge` = 15            $\begin{aligned}
                                \using \sq{m, n} &= \registers_{7, 8} \\
                                \tup{\registers'_7, \mathbf{m}', \pvmNmoduleNmap'} &\equiv \begin{cases}
                                  \tup{\mathtt{WHO}, \mathbf{m}, \pvmNmoduleNmap} &\when (m = 0 \wedge n \not\in \keys{\mathbf{m}}) \vee (m = 1 \wedge n \not\in \keys{\pvmNmoduleNmap}) \\
                                  \tup{\mathbf{m}\subb{n}_\pgNpc, \mathbf{m} \setminus \set{n}, \pvmNmoduleNmap} &\otherwhen m = 0 \\
                                  \tup{\mathtt{OK}, \mathbf{m}, \pvmNmoduleNmap \setminus \set{n}} &\otherwhen m = 1 \\
                                  \tup{\mathtt{HUH}, \mathbf{m}, \pvmNmoduleNmap} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasX
                              \end{aligned}$
  ------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### B.5.3 Accumulate Functions {#sec:accumulatefunctions}

These assume a context $\imXY \in \implications^2$; see equation [\[eq:implications\]](#eq:implications){reference-type="ref" reference="eq:implications"}. $$\context \equiv \imXY\ ,\qquad \context' \equiv \tup{\imX', \imY'}$$

  ------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
                            
  **Identifier**            
  **Gas usage (**$g$**)**   
  (lr)1-1(lr)2-2            
  `lookup` = 3              $\begin{aligned}
                                \using \mathbf{a} &= \begin{cases}
                                  \imX_\imNself &\when \registers_7 = 2^{64} - 1 \\
                                  (\imX_\imNstate)_\psNaccounts[\registers_7] &\otherwise
                                \end{cases} \\
                                \using \sq{h, o} &= \registers\subrange{8}{2} \\
                                \using z &= \registers_{11} \\
                                \using \mathbf{v} &= \begin{cases}
                                  \error &\when \Nrange{h}{32} \not\subseteq \readable{\memory} \\
                                  \none &\otherwhen \mathbf{a} = \none \\
                                  \mathbf{a}_\saNpreimages[\memory\subrange{h}{32}] &\otherwise \\
                                \end{cases} \\
                                \using f &= \min(\registers_{10}, \len{\mathbf{v}}) \\
                                \using l &= \min(z, \len{\mathbf{v}} - f) \\
                                \tup{\execst', \registers'_7, \memory'\subrange{o}{l}} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \memory\subrange{o}{l}} &\when \mathbf{v} = \error \vee \Nrange{o}{l} \not\subseteq \writable{\memory}\\
                                  \tup{\blacktriangleright, \mathtt{NONE}, \memory\subrange{o}{l}} &\otherwhen \mathbf{v} = \none \\
                                  \tup{\blacktriangleright, \len{\mathbf{v}}, \mathbf{v}\subrange{f}{l}} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasLconst + \fnmemgas(\CgasLlinear, z)
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `read` = 4                $\begin{aligned}
                                \using \mathbf{a} &= \begin{cases}
                                  \imX_\imNself &\when \registers_7 = 2^{64} - 1 \\
                                  (\imX_\imNstate)_\psNaccounts[\registers_7] &\otherwise
                                \end{cases} \\
                                \using \sq{k_O, k_Z, o} &= \registers\subrange{8}{3} \\
                                \using v_Z &= \registers_{12} \\
                                \using \mathbf{v} &= \begin{cases}
                                  \error &\when \Nrange{k_O}{k_Z} \not\subseteq \readable{\memory} \\
                                  \none &\otherwhen \mathbf{a} = \none \\
                                  \mathbf{a}_\saNstorage\subb{\memory\subrange{k_O}{k_Z}} &\otherwise
                                \end{cases} \\
                                \using f &= \min(\registers_{11}, \len{\mathbf{v}}) \\
                                \using l &= \min(v_Z, \len{\mathbf{v}} - f) \\
                                \tup{\execst', \registers'_7, \memory'\subrange{o}{l}} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \memory\subrange{o}{l}} &\when \mathbf{v} = \error \vee \Nrange{o}{l} \not\subseteq \writable{\memory}\\
                                  \tup{\blacktriangleright, \mathtt{NONE}, \memory\subrange{o}{l}} &\otherwhen \mathbf{v} = \none \\
                                  \tup{\blacktriangleright, \len{\mathbf{v}}, \mathbf{v}\subrange{f}{l}} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasRconst + \fnmemgas(\CgasRkeylinear, k_Z) + \fnmemgas(\CgasRvallinear, v_Z)
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `write` = 5               $\begin{aligned}
                                \using d &= \begin{cases}
                                  \imX_\imNid &\when \registers_7 = 2^{64} - 1 \\
                                  \registers_7 &\otherwise
                                \end{cases} \\
                                \using \sq{k_O, k_Z, v_O, v_Z} &= \registers\subrange{8}{4} \\
                                \using \mathbf{k} &= \begin{cases}
                                  \memory\subrange{k_O}{k_Z} &\when \Nrange{k_O}{k_Z} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \using \mathbf{v} &= \begin{cases}
                                  \memory\subrange{v_O}{v_Z} &\when \Nrange{v_O}{v_Z} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \using \mathbf{d} &= (\imX_\imNstate)_\psNaccounts \\
                                \using \mathbf{d}' &= \mathbf{d} \exc \begin{cases}
                                  \mathbf{k} \not\in \keys{\mathbf{d}'\subb{d}_\saNstorage} & \when \len{\mathbf{v}} = 0 \\
                                  \mathbf{d}'\subb{d}_\saNstorage\subb{\mathbf{k}} = \mathbf{v} &\otherwise
                                \end{cases} \\
                                \using l &= \begin{cases}
                                  \len{\mathbf{d}\subb{d}_\saNstorage\subb{\mathbf{k}}} &\when \mathbf{k} \in \keys{\mathbf{d}\subb{d}_\saNstorage} \\
                                  \mathtt{NONE} &\otherwise
                                \end{cases} \\
                                \tup{\execst', \registers'_7, (\imX_\imNstate')_\psNaccounts, \imX_\imNmodifiedaccounts'} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \mathbf{d}, \imX_\imNmodifiedaccounts} &\when \mathbf{k} = \error \vee \mathbf{v} = \error\\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen d \not\in \keys{\mathbf{d}} \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen \imX_\imNid \not\in \set{d, \effectivesupervisor{\mathbf{d}}{d}} \\
                                  \tup{\blacktriangleright, \mathtt{FULL}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen \mathbf{d}'\subb{d}_\saNminbalance > \mathbf{d}'\subb{d}_\saNbalance + \mathbf{d}'\subb{d}_\saNsupervisorbalance \lor {} \\
                                  &\phantom{\otherwhen} \mathbf{d}'\subb{d}_\saNitems \not\in \Nbits{32} \vee \mathbf{d}'\subb{d}_\saNoctets \not\in \Nbits{64} \\
                                  \tup{\blacktriangleright, l, \mathbf{d}', \imX_\imNmodifiedaccounts \cup \set{d}} &\otherwise\\
                                \end{cases} \\
                                g &\equiv \CgasWconst + \fnmemgas(\CgasWkeylinear, k_Z) + \fnmemgas(\CgasWvallinear, v_Z)
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `info` = 6                $\begin{aligned}
                                \using \mathbf{a} &= \begin{cases}
                                  \imX_\imNself &\when \registers_7 = 2^{64} - 1 \\
                                  (\imX_\imNstate)_\psNaccounts\subb{\registers_7} &\otherwise
                                \end{cases} \\
                                \using o &= \registers_8 \\
                                \using \mathbf{v} &= \begin{cases}
                                  \begin{aligned}
                                    &\fnencode(
                                      \mathbf{a}_\saNcodehash,
                                      \encode[4]{\mathbf{a}_\saNsupervisor, \mathbf{a}_\saNsupervisorcreated},
                                      \encode[8]{\mathbf{a}_\saNbalance, \mathbf{a}_\saNsupervisorbalance, \mathbf{a}_\saNminbalance, \mathbf{a}_\saNminaccgas, \mathbf{a}_\saNminmemogas, \mathbf{a}_\saNoctets}, \\
                                    &\phantom{\fnencode(}
                                      \encode[4]{\mathbf{a}_\saNitems},
                                      \encode[8]{\mathbf{a}_\saNgratis},
                                      \encode[4]{\mathbf{a}_\saNcreated, \mathbf{a}_\saNlastacc, \mathbf{a}_\saNparent})
                                  \end{aligned} &\when \mathbf{a} \ne \none \\
                                  \none &\otherwise
                                \end{cases} \\
                                \using f &= \min(\registers_{9}, \len{\mathbf{v}}) \\
                                \using l &= \min(\registers_{10}, \len{\mathbf{v}} - f) \\
                                \tup{\execst', \registers'_7, \memory'\subrange{o}{l}} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \memory\subrange{o}{l}} &\when \Nrange{o}{l} \not\subseteq \writable{\memory}\\
                                  \tup{\blacktriangleright, \mathtt{NONE}, \memory\subrange{o}{l}} &\otherwhen \mathbf{v} = \none \\
                                  \tup{\blacktriangleright, \len{\mathbf{v}}, \mathbf{v}\subrange{f}{l}} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasI
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `bless` = 16              $\begin{aligned}
                                \using \sq{m, a, v, r, o, n} &= \registers\subrange{7}{6} \\
                                \using \mathbf{p} &= (\imX_\imNstate)_\psNprivileges \\
                                \using D(x, y) &\equiv \begin{cases} y &\when x = 2^{64} - 1 \\ x &\otherwise \end{cases} \\
                                \using D_{32}(x, y) &\equiv \begin{cases} y &\when x = 2^{32} - 1 \\ x &\otherwise \end{cases} \\
                                \using \tup{m', v', r'} &= \tup{D(m, \mathbf{p}_\prNmanager), D(v, \mathbf{p}_\prNdelegator), D(r, \mathbf{p}_\prNregistrar)} \\
                                \using \prNassigners &= \begin{cases}
                                  \mathbf{p}_\prNassigners &\when a = 2^{64} - 1 \\
                                  \sq{\build{D_{32}(\decode[4]{\memory\subrange{a + 4c}{4}}, \mathbf{p}_\prNassigners\subb{c})}{c \orderedin \coreindex}} &\otherwhen \Nrange{a}{4\Ccorecount} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \using \mathbf{z}^* &= \set{\build{\tup{s, g} \ \where \encode[4]{s} \concat \encode[8]{g} = \memory\subrange{o+12i}{12}}{i \in \Nmax{n}}} \\
                                \using \prNalwaysaccers &= \begin{cases}
                                  \mathbf{p}_\prNalwaysaccers &\when o = 2^{64} - 1 \\
                                  \mathbf{z}^* &\otherwhen \Nrange{o}{12n} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \using p &= (\imX_\imNid = \mathbf{p}_\prNmanager) \vee \bigwedge \abracegroup{
                                  m' &= \mathbf{p}_\prNmanager \\
                                  \forall c \in \coreindex : \prNassigners\subb{c} &= \mathbf{p}_\prNassigners\subb{c} \vee \imX_\imNid = \mathbf{p}_\prNassigners\subb{c} \\
                                  v' &= \mathbf{p}_\prNdelegator \vee \imX_\imNid = \mathbf{p}_\prNdelegator \\
                                  r' &= \mathbf{p}_\prNregistrar \vee \imX_\imNid = \mathbf{p}_\prNregistrar \\
                                  \prNalwaysaccers &= \mathbf{p}_\prNalwaysaccers
                                } \\
                                \using \mathbf{p}' &= \tup{\is{\prNmanager}{m'}, \is{\prNdelegator}{v'}, \is{\prNregistrar}{r'}, \prNassigners, \prNalwaysaccers} \\
                                \tup{\execst', \registers'_7, (\imX'_\imNstate)_\psNprivileges} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \mathbf{p}} &\when \set{\prNassigners, \prNalwaysaccers} \ni \error \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \mathbf{p}} &\otherwhen \neg p \vee (o \ne 2^{64} - 1 \wedge \len{\set{\build{s}{\tup{s, g} \in \prNalwaysaccers}}} \ne n) \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \mathbf{p}} &\otherwhen \tup{m', v', r'} \not\in \serviceid^3 \\
                                  \tup{\blacktriangleright, \mathtt{OK}, \mathbf{p}'} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasBconst + n \cdot \CgasBlinear
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `assign` = 17             $\begin{aligned}
                                \using \sq{c, o} &= \registers\subrange{7}{2} \\
                                \using a &= \begin{cases}
                                  \imX_\imNid &\when \registers_9 = 2^{64} - 1 \\
                                  \registers_9 &\otherwise
                                \end{cases} \\
                                \using \mathbf{q} &= (\imX_\imNstate)_\psNauthqueue \\
                                \using \mathbf{q}' &= \mathbf{q} \exc \mathbf{q}'\subb{c} = \sq{\build{\memory\subrange{o + 32i}{32}}{i \orderedin \N_\Cauthqueuesize}} \\
                                \using \mathbf{a} &= ((\imX_\imNstate)_\psNprivileges)_\prNassigners \\
                                \using \mathbf{a}' &= \mathbf{a} \exc \mathbf{a}'\subb{c} = a \\
                                \tup{\execst', \registers'_7, (\imX'_\imNstate)_\psNauthqueue, ((\imX'_\imNstate)_\psNprivileges)_\prNassigners} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \mathbf{q}, \mathbf{a}} &\when \Nrange{o}{32\Cauthqueuesize} \not\subseteq \readable{\memory} \\
                                  \tup{\blacktriangleright, \mathtt{CORE}, \mathbf{q}, \mathbf{a}} &\otherwhen c \ge \Ccorecount \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \mathbf{q}, \mathbf{a}} &\otherwhen \imX_\imNid \ne \mathbf{a}\subb{c}\\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \mathbf{q}, \mathbf{a}} &\otherwhen a \not\in \serviceid \\
                                  \tup{\blacktriangleright, \mathtt{OK}, \mathbf{q}', \mathbf{a}'} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasA
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `designate` = 18          $\begin{aligned}
                                \using \sq{o, z} &= \registers\subrange{7}{2} \\
                                \using \mathbf{v} &= \begin{cases}
                                  \sq{\build{\memory\subrange{o + 336i}{336}}{i \orderedin \N_z}} &\when \Nrange{o}{336z} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \tup{\execst', \registers'_7, (\imX'_\imNstate)_\psNstagingset} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, (\imX_\imNstate)_\psNstagingset} &\when \mathbf{v} = \error\\
                                  \tup{\blacktriangleright, \mathtt{HUH}, (\imX_\imNstate)_\psNstagingset} &\otherwhen z \not\in \valcount \vee \imX_\imNid \ne ((\imX_\imNstate)_\psNprivileges)_\prNdelegator\\
                                  \tup{\blacktriangleright, \mathtt{OK}, \mathbf{v}} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasDconst + z \cdot \CgasDlinear
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `checkpoint` = 19         $\begin{aligned}
                                \imY' &\equiv \imX \\
                                \registers'_7 &\equiv \gascounter^* \\
                                g &\equiv \CgasC
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `new` = 20                $\begin{aligned}
                                \using s &= \begin{cases}
                                  \imX_\imNid &\when \registers_7 = 2^{64} - 1 \\
                                  \registers_7 &\otherwise
                                \end{cases} \\
                                \using \sq{i, x, o} &= \registers\subrange{8}{3} \\
                                \using \mathbf{p} &= (\imX_\imNstate)_\psNprivileges \\
                                \using &\encode{\saNcodehash, \encode[4]{l}, \encode[8]{\saNminaccgas, \saNminmemogas, \saNgratis}} = \memory\subrange{o}{60} \\
                                \using \tup{i', i^*} &= \begin{cases}
                                  \tup{i, \imX_\imNnextfreeid} &\when \imX_\imNid = \mathbf{p}_\prNregistrar \wedge i< \Cminpublicindex \\
                                  \tup{\imX_\imNnextfreeid, \text{check}(\Cminpublicindex + (\imX_\imNnextfreeid - \Cminpublicindex + 42) \bmod (2^{32} - \Cminpublicindex - 2^8))} &\otherwise
                                \end{cases}\\
                                \using \mathbf{a} \in \serviceaccount &= \tup{\begin{aligned}
                                  &\saNcodehash,
                                  \is{\mathbf{\saNstorage}}{\emset},
                                  \is{\mathbf{\saNrequests}}{\set{\kv{\tup{\saNcodehash, l}}{\sq{}}}},
                                  \saNbalance,
                                  \is{\saNsupervisor}{\imX_\imNid},
                                  \is{\saNsupervisorcreated}{(\imX_\imNself)_\saNcreated},
                                  \is{\saNsupervisorbalance}{\mathbf{a}_\saNminbalance - \saNbalance}, \\
                                  &\saNminaccgas,
                                  \saNminmemogas,
                                  \is{\mathbf{\saNpreimages}}{\emset},
                                  \is{\saNcreated}{t},
                                  \saNgratis,
                                  \is{\saNlastacc}{0},
                                  \is{\saNparent}{\imX_\imNid}
                                \end{aligned}} \\
                                &\phantom{{}={}} \where \saNbalance = \begin{cases}
                                  \mathbf{a}_\saNminbalance &\when x \in \set{0, 1} \\
                                  0 &\otherwise
                                \end{cases} \\
                                \using \mathbf{d} &= (\imX_\imNstate)_\psNaccounts \\
                                \using \mathbf{d}' &= \mathbf{d} \exc \begin{cases}
                                  \mathbf{d}'\subb{i'} = \mathbf{a} &\text{always} \\
                                  \mathbf{d}'\subb{s}_\saNbalance = \mathbf{d}\subb{s}_\saNbalance - \mathbf{a}_\saNminbalance &\when x \in \set{0, 2} \\
                                  \mathbf{d}'\subb{s}_\saNsupervisorbalance = \mathbf{d}\subb{s}_\saNsupervisorbalance - \mathbf{a}_\saNminbalance &\otherwise
                                \end{cases} \\
                                \using p &= \begin{cases}
                                  \imX_\imNid \in \set{s, \effectivesupervisor{\mathbf{d}}{s}} &\when x \in \set{0, 2} \\
                                  \imX_\imNid = \effectivesupervisor{\mathbf{d}}{s} &\otherwise
                                \end{cases} \\
                                \tup{\execst', \registers'_7, \imX'_\imNnextfreeid, (\imX'_\imNstate)_\psNaccounts, \imX'_\imNmodifiedaccounts} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \imX_\imNnextfreeid, \mathbf{d}, \imX_\imNmodifiedaccounts} &\when \Nrange{o}{60} \not\subseteq \readable{\memory} \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \imX_\imNnextfreeid, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen l \not\in \preimagelen \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \imX_\imNnextfreeid, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen s \not\in \keys{\mathbf{d}} \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \imX_\imNnextfreeid, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen x > 3 \lor \neg p \lor (\saNgratis \ne 0 \wedge \imX_\imNid \ne \mathbf{p}_\prNmanager) \\
                                  \tup{\blacktriangleright, \mathtt{CASH}, \imX_\imNnextfreeid, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen \mathbf{d}'\subb{s}_\saNbalance < 0 \lor \mathbf{d}'\subb{s}_\saNsupervisorbalance < 0 \lor {} \\
                                  &\phantom{\otherwhen} \mathbf{d}'\subb{s}_\saNbalance + \mathbf{d}'\subb{s}_\saNsupervisorbalance < \mathbf{d}'\subb{s}_\saNminbalance \\
                                  \tup{\blacktriangleright, \mathtt{FULL}, \imX_\imNnextfreeid, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen \imX_\imNid = \mathbf{p}_\prNregistrar \wedge i< \Cminpublicindex \wedge i\in \keys{\mathbf{d}} \\
                                  \tup{\blacktriangleright, i', i^*, \mathbf{d}', \imX_\imNmodifiedaccounts \cup \set{s}} &\otherwise
                                \end{cases} \\
                                g &\equiv \CgasN
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `supervisor` = 29         $\begin{aligned}
                                \using d &= \begin{cases}
                                  \imX_\imNid &\when \registers_7 = 2^{64} - 1 \\
                                  \registers_7 &\otherwise
                                \end{cases} \\
                                \using u &= \begin{cases}
                                  \imX_\imNid &\when \registers_8 = 2^{64} - 1 \\
                                  \registers_8 &\otherwise
                                \end{cases} \\
                                \using \mathbf{d} &= (\imX_\imNstate)_\psNaccounts \\
                                \using \mathbf{d}' &= \mathbf{d} \exc \abracegroup{
                                  \mathbf{d}'\subb{d}_\saNsupervisor &= u \\
                                  \mathbf{d}'\subb{d}_\saNsupervisorcreated &= \mathbf{d}\subb{u}_\saNcreated
                                } \\
                                \tup{\registers'_7, (\imX'_\imNstate)_\psNaccounts, \imX'_\imNmodifiedaccounts} &\equiv \begin{cases}
                                  \tup{\mathtt{WHO}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\when d \not\in \keys{\mathbf{d}} \lor u \not\in \keys{\mathbf{d}} \\
                                  \tup{\mathtt{HUH}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen \imX_\imNid \ne \effectivesupervisor{\mathbf{d}}{d} \\
                                  \tup{\mathtt{OK}, \mathbf{d}', \imX_\imNmodifiedaccounts \cup \set{d}} &\otherwise
                                \end{cases} \\
                                g &\equiv \CgasV
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `upgrade` = 21            $\begin{aligned}
                                \using d &= \begin{cases}
                                  \imX_\imNid &\when \registers_7 = 2^{64} - 1 \\
                                  \registers_7 &\otherwise
                                \end{cases} \\
                                \using \sq{o, a, m} &= \registers\subrange{8}{3} \\
                                \using c &= \begin{cases}
                                  \memory\subrange{o}{32} &\when \Nrange{o}{32} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \using \mathbf{d} &= (\imX_\imNstate)_\psNaccounts \\
                                \using \mathbf{d}' &= \mathbf{d} \exc \abracegroup{
                                  \mathbf{d}'\subb{d}_\saNcodehash &= c \\
                                  \mathbf{d}'\subb{d}_\saNminaccgas &= a \\
                                  \mathbf{d}'\subb{d}_\saNminmemogas &= m
                                } \\
                                \tup{\execst', \registers'_7, (\imX'_\imNstate)_\psNaccounts, \imX'_\imNmodifiedaccounts} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \mathbf{d}, \imX_\imNmodifiedaccounts} &\when c = \error \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen d \not\in \keys{\mathbf{d}} \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen \imX_\imNid \not\in \set{d, \effectivesupervisor{\mathbf{d}}{d}} \\
                                  \tup{\blacktriangleright, \mathtt{OK}, \mathbf{d}', \imX_\imNmodifiedaccounts \cup \set{d}} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasU
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `transfer` = 22           $\begin{aligned}
                                \using \dxNsource &= \begin{cases}
                                  \imX_\imNid &\when \registers_7 = 2^{64} - 1 \\
                                  \registers_7 &\otherwise
                                \end{cases} \\
                                \using \dxNdest &= \begin{cases}
                                  \imX_\imNid &\when \registers_8 = 2^{64} - 1 \\
                                  \registers_8 &\otherwise
                                \end{cases} \\
                                \using \sq{x, \dxNamount, l, o} &= \registers\subrange{9}{4} \\
                                \using \mathbf{t} \in \sequence{\defxfer} \cup \set{\error} &= \begin{cases}
                                  \sq{} &\when o = 0 \\
                                  \sq{\tup{
                                    \dxNsource,
                                    \dxNdest,
                                    \is{\dxNdestsupervisor}{x \in \set{2, 3}},
                                    \dxNamount,
                                    \is{\dxNmemo}{\memory\subrange{o}{\Cmemosize}},
                                    \is{\dxNgas}{l}
                                  }} &\otherwhen \Nrange{o}{\Cmemosize} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \using \mathbf{d} &= (\imX_\imNstate)_\psNaccounts \\
                                \using \mathbf{d}' &= \mathbf{d} \exc \begin{cases}
                                  \mathbf{d}'\subb{\dxNsource}_\saNbalance = \mathbf{d}\subb{\dxNsource}_\saNbalance - \dxNamount &\when x \in \set{0, 2} \\
                                  \mathbf{d}'\subb{\dxNsource}_\saNsupervisorbalance = \mathbf{d}\subb{\dxNsource}_\saNsupervisorbalance - \dxNamount &\when x \in \set{1, 3} \\
                                  \mathbf{d}'\subb{\dxNdest}_\saNbalance = \mathbf{d}\subb{\dxNdest}_\saNbalance + \dxNamount &\when o = 0 \land x \in \set{0, 1} \\
                                  \mathbf{d}'\subb{\dxNdest}_\saNsupervisorbalance = \mathbf{d}\subb{\dxNdest}_\saNsupervisorbalance + \dxNamount &\when o = 0 \land x \in \set{2, 3}
                                \end{cases} \\
                                \using \mathbf{w} &= \begin{cases}
                                  \set{\dxNsource, \dxNdest} &\when o = 0 \\
                                  \set{\dxNsource} &\otherwise
                                \end{cases} \\
                                \using p_s &= \begin{cases}
                                  \imX_\imNid \in \set{\dxNsource, \effectivesupervisor{\mathbf{d}}{\dxNsource}} &\when x \in \set{0, 2} \\
                                  \imX_\imNid = \effectivesupervisor{\mathbf{d}}{\dxNsource} &\otherwise
                                \end{cases} \\
                                \using p_d &= o \ne 0 \lor (\imX_\imNid \in \set{\dxNdest, \effectivesupervisor{\mathbf{d}}{\dxNdest}} \land (x \in \set{1, 2} \lor \dxNsource \ne \dxNdest)) \\
                                \using \tup{c, t} &= \begin{cases}
                                  \tup{\panic, 0} &\when \mathbf{t} = \error \\
                                  \tup{\mathtt{WHO}, 0} &\otherwhen \dxNsource \not\in \keys{\mathbf{d}} \lor \dxNdest \not\in \keys{\mathbf{d}} \\
                                  \tup{\mathtt{HUH}, 0} &\otherwhen x > 3 \lor \neg p_s \lor \neg p_d \\
                                  \tup{\mathtt{LOW}, 0} &\otherwhen o \ne 0 \land l < \mathbf{d}\subb{\dxNdest}_\saNminmemogas \\
                                  \tup{\mathtt{CASH}, 0} &\otherwhen \mathbf{d}'\subb{\dxNsource}_\saNbalance < 0 \lor \mathbf{d}'\subb{\dxNsource}_\saNsupervisorbalance < 0 \lor \mathbf{d}'\subb{\dxNsource}_\saNbalance + \mathbf{d}'\subb{\dxNsource}_\saNsupervisorbalance < \mathbf{d}'\subb{\dxNsource}_\saNminbalance \\
                                  \tup{\mathtt{OK}, 0} &\otherwhen o = 0 \\
                                  \tup{\mathtt{OK}, l} &\otherwise
                                \end{cases} \\
                                \tup{\execst', \registers'_7, \imX'_\imNxfers, (\imX'_\imNstate)_\psNaccounts, \imX'_\imNmodifiedaccounts} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \imX_\imNxfers, \mathbf{d}, \imX_\imNmodifiedaccounts} &\when c = \panic \\
                                  \tup{\blacktriangleright, c, \imX_\imNxfers, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen c \ne \mathtt{OK} \\
                                  \tup{\blacktriangleright, \mathtt{OK}, \imX_\imNxfers \concat \mathbf{t}, \mathbf{d}', \imX_\imNmodifiedaccounts \cup \mathbf{w}} &\otherwise
                                \end{cases} \\
                                g &\equiv \CgasT + t
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `eject` = 23              $\begin{aligned}
                                \using d &= \registers_7 \\
                                \using \mathbf{d} &= (\imX_\imNstate)_\psNaccounts \\
                                \using \mathbf{d}' &= \mathbf{d} \exc \abracegroup{
                                  &d \not\in \keys{\mathbf{d}'} \\
                                  &\mathbf{d}'\subb{\imX_\imNid}_\saNbalance = (\imX_\imNself)_\saNbalance + \mathbf{d}\subb{d}_\saNbalance + \mathbf{d}\subb{d}_\saNsupervisorbalance \\
                                } \\
                                \tup{\registers'_7, (\imX'_\imNstate)_\psNaccounts, \imX'_\imNmodifiedaccounts} &\equiv \begin{cases}
                                  \tup{\mathtt{WHO}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\when d \not\in \keys{\mathbf{d}} \\
                                  \tup{\mathtt{HUH}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen d = \imX_\imNid \vee \imX_\imNid \ne \effectivesupervisor{\mathbf{d}}{d} \vee {} \\
                                  &\phantom{\otherwhen} \mathbf{d}\subb{d}_\saNcreated = t \vee \mathbf{d}\subb{d}_\saNitems \ne 0 \\
                                  \tup{\mathtt{OK}, \mathbf{d}', \imX_\imNmodifiedaccounts \cup \set{d, \imX_\imNid}} &\otherwise
                                \end{cases} \\
                                g &\equiv \CgasJ
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `query` = 24              $\begin{aligned}
                                \using \mathbf{s} &= \begin{cases}
                                  \imX_\imNself &\when \registers_7 = 2^{64} - 1 \\
                                  (\imX_\imNstate)_\psNaccounts\subb{\registers_7} &\otherwise
                                \end{cases} \\
                                \using \sq{o, z} &= \registers_{8, 9} \\
                                \using h &= \begin{cases}
                                  \memory\subrange{o}{32} &\when \Nrange{o}{32} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \using \mathbf{a} &= \mathbf{s}_\saNrequests\subb{\tup{h, z}} \\
                                \tup{\execst', \registers'_7, \registers'_8} &\equiv \begin{cases}
                                  \tup{\blacktriangleright, \mathtt{HUH}, \registers_8} &\when z \not\in \preimagelen \\
                                  \tup{\panic, \registers_7, \registers_8} &\otherwhen h = \error \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \registers_8} &\otherwhen \mathbf{s} = \none \\
                                  \tup{\blacktriangleright, \mathtt{NONE}, 0} &\otherwhen \mathbf{a} = \none \\
                                  \tup{\blacktriangleright, 0, 0} &\otherwhen \mathbf{a} = \sq{} \\
                                  \tup{\blacktriangleright, 1 + 2^{32}x, 0} &\otherwhen \mathbf{a} = \sq{x} \\
                                  \tup{\blacktriangleright, 2 + 2^{32}x, y} &\otherwhen \mathbf{a} = \sq{x, y} \\
                                  \tup{\blacktriangleright, 3 + 2^{32}x, y + 2^{32}z} &\otherwhen \mathbf{a} = \sq{x, y, z} \\
                                \end{cases} \\
                                g &\equiv \CgasQ
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `solicit` = 25            $\begin{aligned}
                                \using d &= \begin{cases}
                                  \imX_\imNid &\when \registers_7 = 2^{64} - 1 \\
                                  \registers_7 &\otherwise
                                \end{cases} \\
                                \using \sq{o, z} &= \registers_{8, 9} \\
                                \using h &= \begin{cases}
                                  \memory\subrange{o}{32} &\when \Nrange{o}{32} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \using \mathbf{d} &= (\imX_\imNstate)_\psNaccounts \\
                                \using \mathbf{d}' &= \begin{cases}
                                  \mathbf{d} \text{ except: } &\\
                                  \quad \mathbf{d}'\subb{d}_\saNrequests\subb{\tup{h, z}} = \sq{} &\when \tup{h, z} \not\in \keys{\mathbf{d}\subb{d}_\saNrequests} \\
                                  \quad \mathbf{d}'\subb{d}_\saNrequests\subb{\tup{h, z}} = \sq{x, y, t} &\when \mathbf{d}\subb{d}_\saNrequests\subb{\tup{h, z}} = \sq{x, y} \\
                                  \error &\otherwise\\
                                \end{cases} \\
                                \tup{\execst', \registers'_7, (\imX'_\imNstate)_\psNaccounts, \imX'_\imNmodifiedaccounts} &\equiv \begin{cases}
                                  \tup{\blacktriangleright, \mathtt{HUH}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\when z \not \in \preimagelen \\
                                  \tup{\panic, \registers_7, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen h = \error \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen d \not\in \keys{\mathbf{d}} \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen \imX_\imNid \not\in \set{d, \effectivesupervisor{\mathbf{d}}{d}} \lor \mathbf{d}' = \error \\
                                  \tup{\blacktriangleright, \mathtt{FULL}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen \mathbf{d}'\subb{d}_\saNbalance + \mathbf{d}'\subb{d}_\saNsupervisorbalance < \mathbf{d}'\subb{d}_\saNminbalance \lor {} \\
                                  &\phantom{\otherwhen} \mathbf{d}'\subb{d}_\saNitems \not\in \Nbits{32} \vee \mathbf{d}'\subb{d}_\saNoctets \not\in \Nbits{64} \\
                                  \tup{\blacktriangleright, \mathtt{OK}, \mathbf{d}', \imX_\imNmodifiedaccounts \cup \set{d}} &\otherwise
                                \end{cases} \\
                                g &\equiv \CgasS
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `forget` = 26             $\begin{aligned}
                                \using d &= \begin{cases}
                                  \imX_\imNid &\when \registers_7 = 2^{64} - 1 \\
                                  \registers_7 &\otherwise
                                \end{cases} \\
                                \using \sq{o, z} &= \registers_{8, 9} \\
                                \using h &= \begin{cases}
                                  \memory\subrange{o}{32} &\when \Nrange{o}{32} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \using \mathbf{d} &= (\imX_\imNstate)_\psNaccounts \\
                                \using \mathbf{d}' &= \begin{cases}
                                  \mathbf{d} \text{ except:} &\\
                                  \quad \tup{h, z} \not\in \keys{\mathbf{d}'\subb{d}_\saNrequests} &\when \mathbf{d}\subb{d}_\saNrequests\subb{\tup{h, z}} = \sq{} \\
                                  \quad \left.
                                    \begin{aligned}
                                      \tup{h, z} &\not\in \keys{\mathbf{d}'\subb{d}_\saNrequests}\ ,\\[2pt]
                                      h &\not\in \keys{\mathbf{d}'\subb{d}_\saNpreimages}
                                    \end{aligned}
                                  \ \right\} &\when \mathbf{d}\subb{d}_\saNrequests\subb{\tup{h, z}} = \sq{x, y},\ y < t - \Cexpungeperiod \\
                                  \quad \mathbf{d}'\subb{d}_\saNrequests\subb{\tup{h, z}} = \sq{x, t} &\when \mathbf{d}\subb{d}_\saNrequests\subb{\tup{h, z}} = \sq{x} \\
                                  \quad \mathbf{d}'\subb{d}_\saNrequests\subb{\tup{h, z}} = \sq{w, t} &\when \mathbf{d}\subb{d}_\saNrequests\subb{\tup{h, z}} = \sq{x, y, w},\ y < t - \Cexpungeperiod \\
                                  \error &\otherwise\\
                                \end{cases} \\
                                \tup{\execst', \registers'_7, (\imX'_\imNstate)_\psNaccounts, \imX'_\imNmodifiedaccounts} &\equiv \begin{cases}
                                  \tup{\blacktriangleright, \mathtt{HUH}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\when z \not \in \preimagelen \\
                                  \tup{\panic, \registers_7, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen h = \error \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen d \not\in \keys{\mathbf{d}} \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \mathbf{d}, \imX_\imNmodifiedaccounts} &\otherwhen \imX_\imNid \not\in \set{d, \effectivesupervisor{\mathbf{d}}{d}} \lor \mathbf{d}' = \error \\
                                  \tup{\blacktriangleright, \mathtt{OK}, \mathbf{d}', \imX_\imNmodifiedaccounts \cup \set{d}} &\otherwise
                                \end{cases} \\
                                g &\equiv \CgasF
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `yield` = 27              $\begin{aligned}
                                \using o &= \registers_7 \\
                                \using h &= \begin{cases}
                                  \memory\subrange{o}{32} &\when \Nrange{o}{32} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \tup{\execst', \registers'_7, \imX'_\imNyield} &\equiv \begin{cases}
                                  \tup{\panic, \registers_7, \imX_\imNyield} &\when h = \error \\
                                  \tup{\blacktriangleright, \mathtt{OK}, h} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasTaurus
                              \end{aligned}$
  (lr)1-1(lr)2-2            
  `provide` = 28            $\begin{aligned}
                                \using \sq{o, z} &= \registers_{8, 9} \\
                                \using \mathbf{d} &= (\imX_\imNstate)_\psNaccounts\\
                                \using s &= \begin{cases}
                                  \imX_\imNid &\when \registers_7 = 2^{64} - 1 \\
                                  \registers_7 &\otherwise
                                \end{cases} \\
                                \using \mathbf{i} &= \begin{cases}
                                  \memory\subrange{o}{z} &\when \Nrange{o}{z} \subseteq \readable{\memory} \\
                                  \error &\otherwise
                                \end{cases} \\
                                \using \mathbf{a} &= \begin{cases}
                                  \mathbf{d}[s] &\when s \in \keys{\mathbf{d}} \\
                                  \none &\otherwise
                                \end{cases} \\
                                \tup{\execst', \registers'_7, \imX'_\imNprovisions} &\equiv \begin{cases}
                                  \tup{\blacktriangleright, \mathtt{HUH}, \imX_\imNprovisions} &\when z \not \in \preimagelen \\
                                  \tup{\panic, \registers_7, \imX_\imNprovisions} &\otherwhen \mathbf{i} = \error \\
                                  \tup{\blacktriangleright, \mathtt{WHO}, \imX_\imNprovisions} &\otherwhen \mathbf{a} = \none \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \imX_\imNprovisions} &\otherwhen \mathbf{a}_\saNrequests[\tup{\blake{\mathbf{i}}, z}] \ne \sq{} \\
                                  \tup{\blacktriangleright, \mathtt{HUH}, \imX_\imNprovisions} &\otherwhen \tup{s, \mathbf{i}} \in \imX_\imNprovisions \\
                                  \tup{\blacktriangleright, \mathtt{OK}, \imX_\imNprovisions \cup \set{\tup{s, \mathbf{i}}}} &\otherwise \\
                                \end{cases} \\
                                g &\equiv \CgasAriesconst + \fnmemgas(\CgasArieslinear, z)
                              \end{aligned}$
  ------------------------- -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# C Serialization Codec {#sec:serialization}

## C.1 Common Terms {#common-terms}

Our codec function $\mathcal{E}$ is used to serialize some term into a sequence of octets. We define the deserialization function $\fndecode$ as the inverse of $\mathcal{E}$ and able to decode some sequence into the original value. The codec is designed such that exactly one value is encoded into any given sequence of octets, and in cases where this is not desirable then we use special codec functions.

### C.1.1 Trivial Encodings {#trivial-encodings}

We define the serialization of $\none$ as the empty sequence: $$\encode{\none} \equiv \sq{}$$

We also define the serialization of an octet-sequence as itself: $$\encode{x \in \blob} \equiv x$$

We define the serialization of $\bot$ and $\top$ as a single 0 and 1 octet respectively: $$\encode{\bot} \equiv \sq{0},\qquad\encode{\top} \equiv \sq{1}$$

We define anonymous tuples to be encoded as the concatenation of their encoded elements: $$\encode{\tup{a, b, \dots}} \equiv \encode{a} \concat \encode{b} \concat \dots$$

Passing multiple arguments to the serialization functions is equivalent to passing a tuple of those arguments. Formally: $$\begin{aligned}
  \encode{a, b, \dots} &\equiv \encode{\tup{a, b, \dots}}\end{aligned}$$

We define general natural number serialization, able to encode naturals of up to $2^{64}$, as: $$\fnencode\colon\abracegroup{
    \Nbits{64} &\to \blob[1:9] \\
    x &\mapsto \begin{cases}
     \sq{0} &\when x = 0 \\
      \sq{2^8-2^{8-l} + \ffrac{x}{2^{8l}}} \concat \encode[l]{x \bmod 2^{8l}} &\when \exists l \in \N_8 : 2^{7l} \le x < 2^{7(l+1)} \\
     \sq{2^8-1} \concat \encode[8]{x} &\otherwhen x < 2^{64} \\
    \end{cases}
  }$$

### C.1.2 Sequence Encoding {#sequence-encoding}

We define the sequence serialization function $\encode{\sequence{T}}$ for any $T$ which is itself a subset of the domain of $\fnencode$. We simply concatenate the serializations of each element in the sequence in turn: $$\encode{[\mathbf{i}_0, \mathbf{i}_1, ...]} \equiv \encode{\mathbf{i}_0} \concat \encode{\mathbf{i}_1} \concat \dots$$

Thus, conveniently, fixed length octet sequences (e.g. hashes $\hash$ and its variants) have an identity serialization.

### C.1.3 Discriminator Encoding {#discriminator-encoding}

When we have sets of heterogeneous items such as a union of different kinds of tuples or sequences of different length, we require a discriminator to determine the nature of the encoded item for successful deserialization. Discriminators are encoded as a natural and are encoded immediately prior to the item.

We generally use a *length discriminator* when serializing sequence terms which have variable length (e.g. general blobs $\blob$ or unbound numeric sequences $\sequence{\N}$) (though this is omitted in the case of fixed-length terms such as hashes $\hash$).[^21] In this case, we simply prefix the term its length prior to encoding. Thus, for some term $y \in \tup{x \in \blob, \dots}$, we would generally define its serialized form to be $\encode{\len{x}}\concat\encode{x}\concat\dots$. To avoid repetition of the term in such cases, we define the notation $\var{x}$ to mean that the term of value $x$ is variable in size and requires a length discriminator. Formally: $$\var{x} \equiv \tup{\len{x}, x}\text{ thus }\encode{\var{x}} \equiv \encode{\len{x}}\concat\encode{x}$$

We also define a convenient discriminator operator $\maybe{x}$ specifically for terms defined by some serializable set in union with $\none$ (generally denoted for some set $S$ as $\optional{S}$): $$\begin{aligned}
  \maybe{x} \equiv \begin{cases}
    0 &\when x = \none \\
    \tup{1, x} &\otherwise
  \end{cases}\end{aligned}$$

### C.1.4 Bit Sequence Encoding {#bit-sequence-encoding}

A sequence of bits $b \in \bitstring$ is a special case since encoding each individual bit as an octet would be very wasteful. We instead pack the bits into octets in order of least significant to most, and arrange into an octet stream. In the case of a variable length sequence, then the length is prefixed as in the general case. $$\begin{aligned}
  \encode{b \in \bitstring} &\equiv \begin{cases}
    \sq{} &\when b = \sq{} \\
    \sq{
      \sum\limits_{i=0}^{i < \min(8, \len{b})}
      b\sub{i} \cdot 2^i
    } \concat \encode{b\interval{8}{}} &\otherwise\\
  \end{cases}\end{aligned}$$

### C.1.5 Dictionary Encoding {#dictionary-encoding}

In general, dictionaries are placed in the Merkle trie directly (see appendix [28](#sec:merklization){reference-type="ref" reference="sec:merklization"} for details). However, small dictionaries may reasonably be encoded as a sequence of pairs ordered by the key. Formally: $$\forall K, V: \encode{d \in \dictionary{K}{V}} \equiv
    \encode{
      \var{\sq{
        \orderby{k}{
          \build{
            \tup{\encode{k}, \encode{d\subb{k}}}
          }{
            k \in \keys{d}
          }
        }
      }}
    }$$

### C.1.6 Set Encoding {#set-encoding}

For any values which are sets and don't already have a defined encoding above, we define the serialization of a set as the serialization of the set's elements in proper order. Formally: $$\encode{\set{a, b, c, \dots}} \equiv \encode{a} \concat \encode{b} \concat \encode{c} \concat \dots \where a < b < c < \dots$$

### C.1.7 Fixed-length Integer Encoding {#fixed-length-integer-encoding}

We first define the trivial natural number serialization functions which are subscripted by the number of octets of the final sequence. Values are encoded in a regular little-endian fashion. This is utilized for almost all integer encoding across the protocol. Formally: $$\fnencode[l \in \N]\colon\abracegroup{
    \Nbits{8l} &\to \blob[l] \\
    x &\mapsto \begin{cases}
      \sq{} &\when l = 0 \\
      \sq{x \bmod 256} \concat \encode[l - 1]{\floor{\frac{x}{256}}} &\otherwise
    \end{cases}
  }$$

For non-natural arguments, $\fnencode[l \in \N]$ corresponds to the definitions of $\fnencode$, except that recursive elements are made as $\fnencode[l]$ rather than $\fnencode$. Thus: $$\begin{aligned}
  \encode[l \in \N]{a, b, \dots} &\equiv \encode[l]{\tup{a, b, \dots}}\\
  \encode[l \in \N]{\tup{a, b, \dots}} &\equiv \encode[l]{a} \concat \encode[l]{b} \concat \dots\\
  \encode[l \in \N]{\sq{\mathbf{i}_0, \mathbf{i}_1, \dots}} &\equiv \encode[l]{\mathbf{i}_0} \concat \encode[l]{\mathbf{i}_1} \concat \dots\end{aligned}$$

And so on.

## C.2 Block Serialization {#block-serialization}

A block $\block$ is serialized as a tuple of its elements in regular order, as implied in equations [\[eq:block\]](#eq:block){reference-type="ref" reference="eq:block"}, [\[eq:extrinsic\]](#eq:extrinsic){reference-type="ref" reference="eq:extrinsic"} and [\[eq:header\]](#eq:header){reference-type="ref" reference="eq:header"}. For the header, we define both the regular serialization and the unsigned serialization $\fnencodeunsignedheader$. Formally:

$$\begin{aligned}
  \encode{\block} &= \encode{
    \header,
    \encodetickets{\xttickets},
    \encodepreimages{\xtpreimages},
    \encodeguarantees{\xtguarantees},
    \encodeassurances{\xtassurances},
    \encodedisputes{\xtdisputes}
  }
  \\
  \encodetickets{\xttickets} &= \encode{
    \var{\sq{\build{
      \tup{\encode[1]{\xtNentryindex}, \xtNproof}
    }{
      \tup{\xtNentryindex, \xtNproof} \orderedin \xttickets}
    }}}
  \\
  \encodepreimages{\xtpreimages} &= \encode{
    \var{\sq{\build{
      \tup{\encode[4]{\xpNserviceindex}, \var{\xpNdata}}
    }{
      \tup{\xpNserviceindex, \xpNdata} \orderedin \xtpreimages}
    }}}
  \\
  \encodeguarantees{\xtguarantees} &= \encode{\var{\xtguarantees}}
  \\
  \encodeassurances{\xtassurances} &= \encode{
    \var{\sq{\build{
      \tup{\xaNavailabilities, \encode[2]{\xaNassurer}, \xaNsignature}
    }{
      \tup{\xaNavailabilities, \xaNassurer, \xaNsignature} \orderedin \xtassurances}
    }}}
  \\
  \encodedisputes{\tup{\mathbf{v}, \mathbf{c}, \mathbf{f}}} &= \encode{
    \var{\sq{\build{
      \tup{\xvNreporthash, \encode[4]{\xvNepochindex},
        \var{\sq{\build{
          \tup{\xvjNvalidity, \encode[2]{\xvjNjudgeindex}, \xvjNsignature}
        }{
          \tup{\xvjNvalidity, \xvjNjudgeindex, \xvjNsignature} \orderedin \xvNjudgments
        }}
      }}
    }{
      \tup{\xvNreporthash, \xvNepochindex, \xvNjudgments} \orderedin \mathbf{v}
    }}},
    \var{\mathbf{c}},
    \var{\mathbf{f}}
  }
  \\
  \encode{\header} &= \encode{
    \encodeunsignedheader{\header},
    \H_\Nsealsig
  }
  \\
  \encodeunsignedheader{\header} &= \encode{
    \H_\Nparent,
    \H_\Npriorstateroot,
    \H_\Nextrinsichash,
    \encode[4]{\H_\Ntimeslot},
    \encodeepochmark{\H_\Nepochmark},
    \maybe{\H_\Nwinnersmark},
    \encode[2]{\H_\Nauthorindex},
    \H_\Nvrfsig,
    \var{\H_\Noffendersmark}
  }
  \\
  \encodeepochmark{\none} &= \encode{0}
  \\
  \encodeepochmark{\tup{\entropyaccumulator, \entropy_1, \mathbf{k}}} &= \encode{1, \entropyaccumulator, \entropy_1, \var{\mathbf{k}}}
  \\
  \encode{\wcX \in \workcontext} &\equiv \encode{
    \wcX_\wcNanchorhash,
    \encode[4]{\wcX_\wcNanchortime},
    \wcX_\wcNanchorpoststate,
    \wcX_\wcNanchoraccoutlog,
    \wcX_\wcNlookupanchorhash,
    \encode[4]{\wcX_\wcNlookupanchortime},
    \wcX_\wcNlookupanchorpoststate,
    \var{\wcX_\wcNprerequisites}
  }
  \\
  \encode{\asX \in \avspec} &\equiv \encode{
    \asX_\asNpackagehash,
    \encode[4]{\asX_\asNbundlelen},
    \asX_\asNerasureroot,
    \encode[2]{\asX_\asNerasureshards},
    \asX_\asNsegroot,
    \encode[2]{\asX_\asNsegcount}
  }
  \\
  \encode{\wdX \in \workdigest} &\equiv \encode{
    \encode[4]{\wdX_\wdNserviceindex},
    \wdX_\wdNcodehash,
    \wdX_\wdNpayloadhash,
    \encode[8]{\wdX_\wdNgaslimit},
    O\left(\wdX_\wdNresult\right),
    % These are variable length, since we never access them individually, digests
    % are never accessed directly by the PVM and space is at a premium here.
    \wdX_\wdNgasused,
    \wdX_\wdNimportcount,
    \wdX_\wdNxtcount,
    \wdX_\wdNxtsize,
    \wdX_\wdNexportcount
  }
  \\
  \encode{\wrX \in \workreport} &\equiv \encode{
    \wrX_\wrNavspec,
    \wrX_\wrNcontext,
    \wrX_\wrNcore,
    \wrX_\wrNauthorizer,
    \wrX_\wrNauthgasused,
    \var{\wrX_\wrNauthtrace},
    \var{\wrX_\wrNsrlookup},
    \var{\wrX_\wrNdigests}
  }
  \\
  \encode{\gX \in \guarantee} &\equiv \encode{
    \gX_\gNworkreport,
    \encode[4]{\gX_\gNtimeslot},
    \encodecredentials{\gX_\gNcredential}
  }
  \\
  \encodecredentials{\gNcredential} &\equiv \encode{
    \var{\sq{\build{\tup{\encode[2]{v}, s}}{\tup{v, s} \orderedin \gNcredential}}}
  }
  \\
  \encode{\wpX \in \workpackage} &\equiv \encode{
    \encode[4]{\wpX_\wpNauthcodehost},
    \wpX_\wpNauthcodehash,
    \wpX_\wpNcontext,
    \var{\wpX_\wpNauthtoken},
    \var{\wpX_\wpNauthconfig},
    \var{\wpX_\wpNworkitems}
  }
  \\
  \encode{\wiX \in \workitem} &\equiv \encode{
    \encode[4]{\wiX_\wiNserviceindex},
    \wiX_\wiNcodehash,
    \encode[8]{\wiX_\wiNrefgaslimit},
    \encode[8]{\wiX_\wiNaccgaslimit},
    \encode[2]{\wiX_\wiNexportcount},
    \var{\wiX_\wiNpayload},
    \var{I^\#\left(\wiX_\wiNimportsegments\right)},
    \var{\sq{\build{
      \tup{h, \encode[4]{i}}
    }{
      \tup{h, i} \orderedin \wiX_\wiNextrinsics
    }}}
  }
  \\
  \encode{\stX \in \safroleticket} &\equiv \encode{
    \stX_\stNid,
    \encode[1]{\stX_\stNentryindex}
  }
  \\
  \encode{\dxX \in \defxfer} &\equiv \encode{
    1,
    \encode[4]{\dxX_\dxNsource},
    \encode[4]{\dxX_\dxNdest},
    \dxX_\dxNdestsupervisor,
    \encode[8]{\dxX_\dxNamount},
    \dxX_\dxNmemo,
    \encode[8]{\dxX_\dxNgas}
  }
  \\
  \encode{\otX \in \operandtuple} &\equiv \encode{
    0,
    \otX_\otNpackagehash,
    \otX_\otNsegroot,
    \otX_\otNauthorizer,
    \otX_\otNpayloadhash,
    \otX_\otNgaslimit,
    O\left(\otX_\otNresult\right),
    \var{\otX_\otNauthtrace}
  }
  \\
  O\left(o \in \workerror \cup \blob\right) &\equiv \begin{cases}
    \tup{0, \var{o}} &\when o \in \blob \\
    1 &\when o = \infty \\
    2 &\when o = \panic \\
    3 &\when o = \badexports \\
    4 &\when o = \oversize \\
    5 &\when o = \token{BAD} \\
    6 &\when o = \token{BIG}
    \\
  \end{cases}
  \\
  I\left(\tup{
    h \in \hash \cup \hash^\boxplus,
    i \in \Nbits{15}
  }\right) &\equiv \begin{cases}
    \tup{h, \encode[2]{i}} &\when h \in \hash\\
    \tup{r, \encode[2]{i + 2^{15}}} &\when \exists r \in \hash, h = r^\boxplus\\
  \end{cases}\end{aligned}$$

Note the use of $O$ above to succinctly encode the result of a work item and the slight transformations of e.g. $\xtguarantees$ and $\xtpreimages$ to take account of the fact their inner tuples contain variable-length sequence terms $a$ and $p$ which need length discriminators.

# D State Merklization {#sec:statemerklization}

The Merklization process defines a cryptographic commitment from which arbitrary information within state may be provided as being authentic in a concise and swift fashion. We describe this in two stages; the first defines a mapping from 31-octet sequences to (unlimited) octet sequences in a process called *state serialization*. The second forms a 32-octet commitment from this mapping in a process called *Merklization*.

## D.1 Serialization {#serialization}

The serialization of state primarily involves placing all the various components of $\thestate$ into a single mapping from 31-octet sequence *state-keys* to octet sequences of indefinite length. The state-key is constructed from a hash component and a chapter component, equivalent to either the index of a state component or, in the case of the inner dictionaries of $\accounts$, a service index.

We define the state-key constructor functions $C$ as: $$C\colon\abracegroup{
    \Nbits{8} \cup \tup{\Nbits{8}, \serviceid} \cup \tup{\serviceid, \blob} &\to \blob[31] \\
    i \in \Nbits{8} &\mapsto \sq{i, 0, 0, \dots} \\
    \tup{i, s \in \serviceid} &\mapsto \sq{i, n_0, 0, n_1, 0, n_2, 0, n_3, 0, 0, \dots}\ \where n = \encode[4]{s} \\
    \tup{s, h} &\mapsto \sq{n_0, a_0, n_1, a_1, n_2, a_2, n_3, a_3, a_4, a_5, \dots, a_{26}}\ \where n = \encode[4]{s}, a = \blake{h}
  }$$

The state serialization is then defined as the dictionary built from the amalgamation of each of the components. Cryptographic hashing ensures that there will be no duplicate state-keys given that there are no duplicate inputs to $C$. Formally, we define $T$ which transforms some state $\thestate$ into its serialized form: $$T(\thestate) \equiv \abracegroup{
    &&C(1) &\mapsto \encode{\sq{\build{\var{x}}{x \orderedin \authpool}}} \;, \\
    &&C(2) &\mapsto \encode{\authqueue} \;, \\
    &&C(3) &\mapsto \encode{
      \var{\sq{\build{
        \tup{\rhNheaderhash, \rhNaccoutlogsuperpeak, \rhNstateroot, \encode[4]{\rhNtimeslot}, \var{\rhNreportedpackagehashes}}
      }{
        \tup{\rhNheaderhash, \rhNaccoutlogsuperpeak, \rhNstateroot, \rhNtimeslot, \rhNreportedpackagehashes} \orderedin \recenthistory
      }}},
      \mmrencode{\accoutbelt}
    } \;, \\
    &&C(4) &\mapsto \encode{
      \var{\pendingset},
      \epochroot,
      \abracegroupboth{
        0\ &\when \sealtickets \in \sequence[\Cepochlen]{\safroleticket}\\
        1\ &\when \sealtickets \in \sequence[\Cepochlen]{\bskey}\\
      },
      \sealtickets,
      \var{\ticketaccumulator}
    } \;, \\
    &&C(5) &\mapsto \encode{
      \var{\sqorderby{x}{x \in \goodset}},
      \var{\sqorderby{x}{x \in \badset}},
      \var{\sqorderby{x}{x \in \wonkyset}},
      \var{\sqorderby{x}{x \in \offenders}}
    } \;, \\
    &&C(6) &\mapsto \encode{\entropy} \;, \\
    &&C(7) &\mapsto \encode{\var{\stagingset}} \;, \\
    &&C(8) &\mapsto \encode{\var{\activeset}} \;, \\
    &&C(9) &\mapsto \encode{\var{\previousset}} \;, \\
    &&C(10) &\mapsto \encode{
      \sq{\build{
        \maybe{\tup{\aaNguarantee, \encode[4]{\aaNtimestamp}}}
      }{
        \tup{\aaNguarantee, \aaNtimestamp} \orderedin \availassignments
      }}
    } \;, \\
    &&C(11) &\mapsto \encode[4]{\thetime} \;, \\
    &&C(12) &\mapsto \encode[4]{\manager, \assigners, \delegator, \registrar} \concat \\
    &&&\phantom{{}\mapsto{}} \encode{
      \var{\sq{\orderby{s}{\build{
        \tup{\encode[4]{s}, \encode[8]{\alwaysaccers\subb{s}}}
      }{
        s \in \keys{\alwaysaccers}
      }}}}
    } \;, \\
    &&C(13) &\mapsto \encode{
      \var{\valstatsaccumulator},
      \var{\valstatsprevious},
      \corestats,
      \var{\sq{\orderby{s}{\build{
        \tup{\encode[4]{s}, \encode{\servicestats\subb{s}}}
      }{
        s \in \keys{\servicestats}
      }}}}
    } \;, \\
    &&C(14) &\mapsto \encode{
      \sq{\build{
        \var{\sq{\build{
          \tup{\mathbf{r}, \var{\mathbf{d}}}
        }{
          \tup{\mathbf{r}, \mathbf{d}} \orderedin \mathbf{i}
        }}}
      }{
        \mathbf{i} \orderedin \ready
      }}
    } \;, \\
    &&C(15) &\mapsto \encode{
      \sq{\build{\var{\mathbf{i}}}{\mathbf{i} \orderedin \accumulated}}
    } \;, \\
    &&C(16) &\mapsto \encode{
      \var{\sq{\build{\tup{\encode[4]{s}, \encode{h}}}{\tup{s, h} \orderedin \lastaccout}}}
    } \;, \\
    \forall \kv{s}{\saX} \in \accounts: &&C(255, s) &\mapsto \encode{
      0,
      \saX_\saNcodehash,
      \encode[4]{\saX_\saNsupervisor, \saX_\saNsupervisorcreated},
      \encode[8]{
        \saX_\saNbalance,
        \saX_\saNsupervisorbalance,
        \saX_\saNminaccgas,
        \saX_\saNminmemogas,
        \saX_\saNoctets,
        \saX_\saNgratis
      }
    } \concat \\
    &&&\phantom{{}\mapsto{}} \encode[4]{
      \saX_\saNitems,
      \saX_\saNcreated,
      \saX_\saNlastacc,
      \saX_\saNparent
    } \;, \\
    \forall \kv{s}{\saX} \in \accounts, \kv{\mathbf{k}}{\mathbf{v}} \in \saX_\saNstorage:
      &&C(s, \encode[4]{2^{32}-1} \concat \mathbf{k}) &\mapsto \mathbf{v} \;, \\
    \forall \kv{s}{\saX} \in \accounts, \kv{h}{\mathbf{p}} \in \saX_\saNpreimages:
      &&C(s, \encode[4]{2^{32}-2} \concat h) &\mapsto \mathbf{p} \;, \\
    \forall \kv{s}{\saX} \in \accounts, \kv{\tup{h, l}}{\mathbf{t}} \in \saX_\saNrequests:
      &&C(s, \encode[4]{l} \concat h) &\mapsto \encode{
        \var{\sq{\build{\encode[4]{x}}{x \orderedin \mathbf{t}}}}
      }
  }$$

Note that most rows describe a single mapping between a key derived from a natural and the serialization of a state component. However, the final four rows each define sets of mappings since these items act over all service accounts and in the case of the final three rows, the keys of a nested dictionary with the service.

Finally, be aware that JAM does not allow service storage keys to be directly inspected or enumerated. Thus the key values themselves are not required to be known by implementations, and only the Merklisation-ready serialisation is important, which is a fixed-size hash (alongside the service index and item marker). Implementations are free to use this fact in order to avoid storing the keys themselves.

## D.2 Merklization {#merklization}

With $T$ defined, we now define the rest of $\fnmerklizestate$ which primarily involves transforming the serialized mapping into a cryptographic commitment. We define this commitment as the root of the binary Patricia Merkle Trie with a format optimized for modern compute hardware, primarily by optimizing sizes to fit succinctly into typical memory layouts and reducing the need for unpredictable branching.

### D.2.1 Node Encoding and Trie Identification {#node-encoding-and-trie-identification}

We identify (sub-)tries as the hash of their root node, with one exception: empty (sub-)tries are identified as the zero-hash, $\zerohash$.

Nodes are fixed in size at 512 bit (64 bytes). Each node is either a branch or a leaf. The first bit discriminate between these two types.

In the case of a branch, the remaining 511 bits are split between the two child node hashes, using the last 255 bits of the 0-bit (left) sub-trie identity and the full 256 bits of the 1-bit (right) sub-trie identity.

Leaf nodes are further subdivided into embedded-value leaves and regular leaves. The second bit of the node discriminates between these.

In the case of an embedded-value leaf, the remaining 6 bits of the first byte are used to store the embedded value size. The following 31 bytes are dedicated to the state key. The last 32 bytes are defined as the value, filling with zeroes if its length is less than 32 bytes.

In the case of a regular leaf, the remaining 6 bits of the first byte are zeroed. The following 31 bytes store the state key. The last 32 bytes store the hash of the value.

Formally, we define the encoding functions $B$ and $L$: $$\begin{aligned}
  B&\colon\abracegroup{
    \tuple{\hash, \hash} &\to \bitstring[512]\\
    \tup{l, r} &\mapsto \sq{0} \concat \text{bits}(l)\interval{1}{} \concat \text{bits}(r)
  }\\
  L&\colon\abracegroup{
    \tuple{\blob[31], \blob} &\to \bitstring[512]\\
    \tup{k, v} &\mapsto \begin{cases}
      \sq{1, 0} \concat \text{bits}(\encode[1]{\len{v}})\interval{2}{} \concat \text{bits}(k) \concat \text{bits}(v) \concat \sq{0, 0, \dots} &\when \len{v} \le 32\\
      \sq{1, 1, 0, 0, 0, 0, 0, 0} \concat \text{bits}(k) \concat \text{bits}(\blake{v}) &\otherwise
    \end{cases}
  }\end{aligned}$$

We may then define the basic Merklization function $\fnmerklizestate$ as: $$\begin{aligned}
  \merklizestate{\thestate} &\equiv M(\set{\build{\kv{\text{bits}(k)}{\tup{k, v}}}{\kv{k}{v} \in T(\thestate) }})\\
  M(d: \dictionary{\bitstring}{\tuple{\blob[31], \blob}}) &\equiv \begin{cases}
    \zerohash &\when \len{d} = 0\\
    \blake{\text{bits}^{-1}(L(k, v))} &\when \values{d} = \set{ \tup{k, v} }\\
    \blake{\text{bits}^{-1}(B(M(l), M(r)))} &\otherwise\\
    \multicolumn{2}{l}{\quad\where \forall b, p: \kv{b}{p} \in d \Leftrightarrow \kv{b\interval{1}{}}{p} \in \begin{cases}
      l &\when b_0 = 0 \\
      r &\when b_0 = 1
    \end{cases}
  }\end{cases}\end{aligned}$$

# E General Merklization {#sec:merklization}

## E.1 Binary Merkle Trees {#binary-merkle-trees}

The Merkle tree is a cryptographic data structure yielding a hash commitment to a specific sequence of values. It provides $O(N)$ computation and $O(\log(N))$ proof size for inclusion. This *well-balanced* formulation ensures that the maximum depth of any leaf is minimal and that the number of leaves at that depth is also minimal.

The underlying function for our Merkle trees is the *node* function $N$, which accepts some sequence of blobs of some length $n$ and provides either such a blob back or a hash: $$N\colon\abracegroup{
    \tuple{\sequence{\blob[n]}, \blob \to \hash} &\to \blob[n] \cup \hash \\
    \tup{\mathbf{v}, H} &\mapsto \begin{cases}
      \zerohash &\when \len{\mathbf{v}} = 0 \\
      \mathbf{v}_0 &\when \len{\mathbf{v}} = 1 \\
      H(\token{\$node} \concat N(\mathbf{v}_{\dots\ceil{\nicefrac{\len{\mathbf{v}}}{2}}}, H) \concat N(\mathbf{v}_{\ceil{\nicefrac{\len{\mathbf{v}}}{2}}\dots}, H)) &\otherwise
    \end{cases}
  }\label{eq:merklenode}$$

The astute reader will realize that if our $\blob[n]$ happens to be equivalent $\hash$ then this function will always evaluate into $\hash$. That said, for it to be secure care must be taken to ensure there is no possibility of preimage collision. For this purpose we include the hash prefix $\token{\$node}$ to minimize the chance of this; simply ensure any items are hashed with a different prefix and the system can be considered secure.

We also define the *trace* function $T$, which returns each opposite node from top to bottom as the tree is navigated to arrive at some leaf corresponding to the item of a given index into the sequence. It is useful in creating justifications of data inclusion. $$T\colon\abracegroup{
    \tuple{\sequence{\blob[n]}, \Nmax{\len{\mathbf{v}}}, \blob \to \hash}\ &\to \sequence{\blob[n] \cup \hash}\\
    \tup{\mathbf{v}, i, H} &\mapsto \begin{cases}
     \sq{N(P^\bot(\mathbf{v}, i), H)} \concat T(P^\top(\mathbf{v}, i), i - P_I(\mathbf{v}, i), H) &\when \len{\mathbf{v}} > 1\\
      \sq{} &\otherwise\\
      \multicolumn{2}{l}{
        \begin{aligned}
          \quad \where P^s(\mathbf{v}, i) &\equiv \begin{cases}
            \mathbf{v}_{\dots\ceil{\nicefrac{\len{\mathbf{v}}}{2}}} &\when (i < \ceil{\nicefrac{\len{\mathbf{v}}}{2}}) = s\\
            \mathbf{v}_{\ceil{\nicefrac{\len{\mathbf{v}}}{2}}\dots} &\otherwise
          \end{cases}\\[4pt]
          \quad \also P_I(\mathbf{v}, i) &\equiv \begin{cases}
            0 &\when i < \ceil{\nicefrac{\len{\mathbf{v}}}{2}} \\
            \ceil{\nicefrac{\len{\mathbf{v}}}{2}} &\otherwise
          \end{cases}\\
        \end{aligned}
      }
    \end{cases}\\
  }$$

From this we define our other Merklization functions.

### E.1.1 Well-Balanced Tree {#well-balanced-tree}

We define the well-balanced binary Merkle function as $\fnmerklizewb$: $$\fnmerklizewb\colon \abracegroup{
      \label{eq:simplemerkleroot}
      \tuple{\sequence{\blob}, \blob \to \hash} &\to \hash \\
      \tup{\mathbf{v}, H} &\mapsto \begin{cases}
        H(\mathbf{v}_0) &\when \len{\mathbf{v}} = 1 \\
        N(\mathbf{v}, H) &\otherwise
      \end{cases} \\
    }$$

This is suitable for creating proofs on data which is not much greater than 32 octets in length since it avoids hashing each item in the sequence. For sequences with larger data items, it is better to hash them beforehand to ensure proof-size is minimal since each proof will generally contain a data item.

Note: In the case that no hash function argument $H$ is supplied, we may assume Blake 2b.

### E.1.2 Constant-Depth Tree {#constant-depth-tree}

We define the constant-depth binary Merkle function as $\fnmerklizecd$. We define two corresponding functions for working with subtree pages, $\fnmerklejustsubpath{x}$ and $\fnmerklesubtreepage{x}$. The latter provides a single page of leaves, themselves hashed, prefixed data. The former provides the Merkle path to a single page. Both assume size-aligned pages of size $2^x$ and accept page indices. $$\begin{aligned}
  \label{eq:constantdepthmerkleroot}
  \fnmerklizecd&\colon \abracegroup{
    \tuple{\sequence{\blob}, \blob \to \hash} &\to \hash\\
    \tup{\mathbf{v}, H} &\mapsto N(C(\mathbf{v}, H), H)
  }\\
  \label{eq:constantdepthsubtreemerklejust}
  \fnmerklejustsubpath{x}&\colon \abracegroup{
    \tuple{\sequence{\blob}, \Nmax{\len{\mathbf{v}}}, \blob \to \hash} &\to \sequence{\hash}\\
    \tup{\mathbf{v}, i, H} &\mapsto T(C(\mathbf{v}, H), 2^xi, H)_{\dots\max(0, \ceil{\log_2(\max(1, \len{\mathbf{v}})) - x})}
  }\\
  \label{eq:constantdepthsubtreemerkleleafpage}
  \fnmerklesubtreepage{x}&\colon \abracegroup{
    \tuple{\sequence{\blob}, \Nmax{\len{\mathbf{v}}}, \blob \to \hash} &\to \sequence{\hash}\\
    \tup{\mathbf{v}, i, H} &\mapsto \sq{\build{H(\token{\$leaf} \concat l)}{l \orderedin \mathbf{v}_{2^xi \dots \min(2^xi+2^x, \len{\mathbf{v}})}}}
  }\end{aligned}$$

For the latter justification $\fnmerklejustsubpath{x}$ to be acceptable, we must assume the target observer also knows not merely the value of the item at the given index, but also all other leaves within its $2^x$ size subtree, given by $\fnmerklesubtreepage{x}$.

As above, we may assume a default value for $H$ of Blake 2b.

For justifications and Merkle root calculations, a constancy preprocessor function $C$ is applied which hashes all data items with a fixed prefix "leaf" and then pads the overall size to the next power of two with the zero hash $\zerohash$: $$C\colon\abracegroup{
    \tuple{\sequence{\blob}, \blob \to \hash} &\to \sequence{\hash}\\
    \tup{\mathbf{v}, H} &\mapsto \mathbf{v}' \ \where \abracegroup[\;]{
      \len{\mathbf{v}'} &= 2^{\ceil{\log_2(\max(1, \len{\mathbf{v}}))}}\\
      \mathbf{v}'\sub{i} &= \begin{cases}
        H(\token{\$leaf} \concat \mathbf{v}\sub{i}) &\when i < \len{\mathbf{v}}\\
        \zerohash &\otherwise \\
      \end{cases}
    }
  }$$

## E.2 Merkle Mountain Ranges and Belts {#sec:mmr}

The Merkle Mountain Range ([mmr]{.smallcaps}) is an append-only cryptographic data structure which yields a commitment to a sequence of values. Appending to an [mmr]{.smallcaps} and proof of inclusion of some item within it are both $O(\log(N))$ in time and space for the size of the set.

We define a Merkle Mountain Range as being within the set $\sequence{\optional{\hash}}$, a sequence of peaks, each peak the root of a Merkle tree containing $2^i$ items where $i$ is the index in the sequence. Since we support set sizes which are not always powers-of-two-minus-one, some peaks may be empty, $\none$ rather than a Merkle root.

Since the sequence of hashes is somewhat unwieldy as a commitment, Merkle Mountain Ranges are themselves generally hashed before being published. Hashing them removes the possibility of further appending so the range itself is kept on the system which needs to generate future proofs.

We define the [mmb]{.smallcaps} append function $\fnmmrappend$ as: $$\begin{aligned}
    \label{eq:mmrappend}
    \fnmmrappend&\colon\deffunc{
      \tuple{\sequence{\optional{\hash}}, \hash, \blob\to\hash} &\to \sequence{\optional{\hash}}\\
      \tup{\mathbf{r}, l, H} &\mapsto P(\mathbf{r}, l, 0, H)
    }\\
    \where P&\colon\deffunc{
      \tuple{\sequence{\optional{\hash}}, \hash, \N, \blob\to\hash} &\to \sequence{\optional{\hash}}\\
      \tup{\mathbf{r}, l, n, H} &\mapsto \begin{cases}
        \mathbf{r} \append l &\when n \ge \len{\mathbf{r}}\\
        R(\mathbf{r}, n, l) &\when n < \len{\mathbf{r}} \wedge \mathbf{r}\sub{n} = \none\\
        P(R(\mathbf{r}, n, \none), H(\mathbf{r}\sub{n} \concat l), n + 1, H) &\otherwise
      \end{cases}
    }\\
    \also R&\colon\deffunc{
      \tuple{\sequence{T}, \N, T} &\to \sequence{T}\\
      \tup{\mathbf{s}, i, v} &\mapsto \mathbf{s}'\ \where \mathbf{s}' = \mathbf{s} \exc \mathbf{s}'\sub{i} = v
    }
  \end{aligned}$$

We define the [mmr]{.smallcaps} encoding function as $\fnmmrencode$: $$\fnmmrencode\colon\deffunc{
    \sequence{\optional{\hash}} &\to \blob \\
    \mathbf{b} &\mapsto \encode{\var{\sq{\build{\maybe{x}}{x \orderedin \mathbf{b}}}}}
  }$$

We define the [mmr]{.smallcaps} super-peak function as $\fnmmrsuperpeak$: $$\fnmmrsuperpeak\colon\deffunc{
    \sequence{\optional{\hash}} &\to \hash \\
    \mathbf{b} &\mapsto \begin{cases}
      \zerohash &\when \len{\mathbf{h}} = 0\\
      \mathbf{h}_0 &\when \len{\mathbf{h}} = 1\\
      \keccak{\token{\$peak} \concat \mmrsuperpeak{\mathbf{h}_{\dots\len{\mathbf{h}}-1}} \concat \mathbf{h}_{\len{\mathbf{h}}-1}} &\otherwise \\
      \multicolumn{2}{l}{\where \mathbf{h} = \sq{\build{h}{h \orderedin \mathbf{b}, h \ne \none}}}
    \end{cases}
  }$$

# F Shuffling {#sec:shuffle}

The Fisher-Yates shuffle function is defined formally as: $$\label{eq:suffle}
  \forall T, l \in \N: \fnfyshuffle\colon\abracegroup{
    \tuple{\sequence[l]{T}, \sequence[l:]{\N}} &\to \sequence[l]{T}\\
    \tup{\mathbf{s}, \mathbf{r}} &\mapsto \begin{cases}
      \sq{\mathbf{s}_{\mathbf{r}_0 \bmod l}} \concat \fyshuffle{\mathbf{s}'\sub{\dots l-1}, \mathbf{r}\sub{1\dots}}\ \where \mathbf{s}' = \mathbf{s} \exc \mathbf{s'}\sub{\mathbf{r}_0 \bmod l} = \mathbf{s}\sub{l - 1} &\when \mathbf{s} \ne \sq{}\\
      \sq{} &\otherwise
    \end{cases}
  }$$

Since it is often useful to shuffle a sequence based on some random seed in the form of a hash, we provide a secondary form of the shuffle function $\fnfyshuffle$ which accepts a 32-byte hash instead of the numeric sequence. We define $\fnseqfromhash{}$, the numeric-sequence-from-hash function, thus: $$\begin{aligned}
  \forall l \in \N:\ \fnseqfromhash{l}&\colon\abracegroup{
    \hash &\to \sequence[l]{\Nbits{32}}\\
    h &\mapsto \sq{\build{
      \decode[4]{\blake{h \concat \encode[4]{\floor{\nicefrac{i}{8}}}}
      \sub{4i \bmod 32 \dots+4}}
    }{
      i \orderedin \N\sub{l}
    }}
  }\\
  \label{eq:sequencefromhash}
  \forall T, l \in \N:\ \fnfyshuffle&\colon\abracegroup{
    \tuple{\sequence[l]{T}, \hash} &\to \sequence[l]{T}\\
    \tup{\mathbf{s}, h} &\mapsto \fyshuffle{\mathbf{s}, \seqfromhash{l}{h}}
  }\end{aligned}$$

# G Bandersnatch VRF {#sec:bandersnatch}

The Bandersnatch curve is defined by [@cryptoeprint:2021/1152].

The singly-contextualized Bandersnatch Schnorr-like signatures $\bssignature{k}{c}{m}$ are defined as a formulation under the *Thin* [vrf]{.smallcaps} template specified by [@hosseini2024bandersnatch], itself loosely inspired by the [ietf]{.smallcaps} [ecvrf]{.smallcaps} of [@rfc9381].

$$\begin{aligned}
  \bssignature{k \in \bskey}{c \in \blob}{m \in \blob} \subset \blob[96] &\equiv \set{\build{x}{x \in \blob[96], \text{verify}(k, c, m, x) = \top }}  \\
  \banderout{s \in \bssignature{k}{c}{m}} \in \hash &\equiv \text{output}(x \mid x \in \bssignature{k}{c}{m})\interval{}{32}\end{aligned}$$

The singly-contextualized Bandersnatch Ring[vrf]{.smallcaps} proofs $\bsringproof{r}{c}{m}$ are a zk-[snark]{.smallcaps}-enabled analogue utilizing the Pedersen [vrf]{.smallcaps}, also defined by [@hosseini2024bandersnatch] and further detailed by [@cryptoeprint:2023/002].

$$\begin{aligned}
  \getringroot{\sequence{\bskey}} \in \ringroot &\equiv \text{commit}(\sequence{\bskey})  \\
  \bsringproof{r \in \ringroot}{c \in \blob}{m \in \blob} \subset \blob[784] &\equiv \set{\build{x}{x \in \blob[784], \text{verify}(r, c, m, x) = \top }}  \\
  \banderout{p \in \bsringproof{r}{c}{m}} \in \hash &\equiv \text{output}(x \mid x \in \bsringproof{r}{c}{m})\interval{}{32}\end{aligned}$$

Note that in the case a key $\bskey$ has no corresponding Bandersnatch point when constructing the ring, then the Bandersnatch *padding point* as stated by [@hosseini2024bandersnatch] should be substituted.

# H Erasure Coding {#sec:erasurecoding}

The foundation of the data-availability and distribution system of JAM is a systematic Reed-Solomon erasure coding function in [gf]{.smallcaps}($2^{16}$), the same transform as done by the algorithm of [@lin2014novel]. The coding rate is $\fnecoriginalshards(v)$:$v$, where $v \in \valcount$ is the number of validators. $$\label{eq:ecoriginalshards}
  \fnecoriginalshards(v \in \valcount) \equiv \max\left(\set{\build{d}{d \in \Nmax{\nicefrac{v}{3} + 2}, \Csegmentsize \rem 2d = 0}}\right)$$

This rate is derived from the fact we wish to be able to reconstruct even should almost two-thirds of the $v$ validators be malicious or incapacitated, the 16-bit Galois field on which the erasure-code is based and the desire to support, for simplicity, encoding segments of size $\Csegmentsize$ without padding. The rate is optimal, i.e. there is no more redundancy than necessary, when $\fnecoriginalshards(v) = \nicefrac{v}{3} + 1$. This occurs when $v \in \set{6, 9, 15, 24, 33, 51, 54, 78, 105, 111, 159, 168, 225, 321, 339, 510, 681, 1023}$. Note that the rate is least efficient when $v$ is slightly below one of these values. For example, when $v = 1020$, the rate is approximately 1:4.5. It is recommended, for efficiency of the data availability system, that validator set sizes be chosen from the given set.

We use a little-endian $\blob[2]$ form of the 16-bit [gf]{.smallcaps} points with a functional equivalence given by $\fnencode[2]$. From this we may assume the encoding function $\fnerasurecode{v \in \valcount}{}: \sequence[\fnecoriginalshards(v)]{\blob[2]} \to \sequence[v]{\blob[2]}$ and the recovery function $\fnecrecover{v \in \valcount}{}: \protoset{\tuple{\blob[2], \Nmax{v}}}_{\fnecoriginalshards(v)} \to \sequence[\fnecoriginalshards(v)]{\blob[2]}$. Encoding is done by extrapolating a data blob of size $2 \cdot \fnecoriginalshards(v)$ octets (provided in $\fnerasurecode{v}{}$ here as $\fnecoriginalshards(v)$ octet pairs) into $v$ octet pairs. Recovery is done by collecting together any distinct $\fnecoriginalshards(v)$ octet pairs, together with their indices, and transforming this into the original sequence of $\fnecoriginalshards(v)$ octet pairs.

Practically speaking, this allows for the efficient encoding and recovery of data whose size is a multiple of $2 \cdot \fnecoriginalshards(v)$ octets. Data whose length is not divisible by $2 \cdot \fnecoriginalshards(v)$ must be padded (we pad with zeroes). We use this erasure-coding in two contexts within the JAM protocol; one where we encode variable sized (but typically very large) data blobs for the Audit [da]{.smallcaps} and block-distribution system, and the other where we encode much smaller fixed-size data *segments* for the Import [da]{.smallcaps} system.

For the Import [da]{.smallcaps} system, we deal with an input size of $\Csegmentsize = \text{4,104}$ octets resulting in data-parallelism of order 6 with 1023 validators. We may attain a greater degree of data parallelism if encoding or recovering more than one segment at a time though for recovery, we may be restricted to requiring each segment to be formed from the same set of indices (depending on the specific algorithm).

## H.1 Blob Encoding and Recovery {#blob-encoding-and-recovery}

We assume $v \in \valcount$ validators and some data blob $\mathbf{d} \in \blob[2k \cdot \fnecoriginalshards(v)], k \in \N$. This blob is split into a whole number of $k$ pieces, each a sequence of $\fnecoriginalshards(v)$ octet pairs. Each piece is erasure-coded using $\fnerasurecode{v}{}$ as above to give $v$ octet pairs per piece.

The resulting matrix is grouped by its pair-index and concatenated to form $v$ *chunks*, each of $k$ octet-pairs. Any $\fnecoriginalshards(v)$ of these chunks may then be used to reconstruct the original data $\mathbf{d}$.

Formally we begin by defining two utility functions for splitting some large sequence into a number of equal-sized sub-sequences and for reconstituting such subsequences back into a single large sequence: $$\begin{aligned}
  \forall n \in \N, k \in \N :\ &\text{split}_{n}(\mathbf{d} \in \blob[kn]) \in \sequence[k]{\blob[n]} \equiv \sq{\mathbf{d}\subrange{0}{n}, \mathbf{d}\subrange{n}{n}, \cdots, \mathbf{d}\subrange{(k-1)n}{n}} \\
  \forall n \in \N, k \in \N :\ &\text{join}(\mathbf{c} \in \sequence[k]{\blob[n]}) \in \blob[kn] \equiv \mathbf{c}_0 \concat \mathbf{c}_1 \concat \dots\end{aligned}$$

We define the transposition operator hence: $$\label{eq:transpose}
  {}^\text{T}\sq{\sq{\mathbf{x}_{0, 0}, \mathbf{x}_{0, 1}, \mathbf{x}_{0, 2}, \dots}, \sq{\mathbf{x}_{1, 0}, \mathbf{x}_{1, 1}, \dots}, \dots} \equiv \sq{\sq{\mathbf{x}_{0, 0}, \mathbf{x}_{1, 0}, \mathbf{x}_{2, 0}, \dots}, \sq{\mathbf{x}_{0, 1}, \mathbf{x}_{1, 1}, \dots}, \dots}$$ We write ${}^\text{T}_m$ for the same operator where the result is known to have $m$ items, which also defines the empty case: ${}^\text{T}_m\sq{}$ is a sequence of $m$ empty sequences.

We may then define our erasure-code chunking function which accepts an arbitrary sized data blob whose length divides wholly into $2 \cdot \fnecoriginalshards(v)$ octets and results in a sequence of $v$ smaller blobs: $$\label{eq:erasurecoding}
  \fnerasurecode{v \in \valcount}{k \in \N}\colon\abracegroup{
    \blob[2k \cdot \fnecoriginalshards(v)] &\to \sequence[v]{\blob[2k]} \\
    \mathbf{d} &\mapsto \text{join}^\#\left({}^{\text{T}}\sq{\build{\erasurecode{v}{}{\mathbf{p}}}{\mathbf{p} \orderedin {}^\text{T}\text{split}_{2}^\#(\text{split}_{2k}(\mathbf{d}))}}\right)
  }$$

The original data may be reconstructed with any $\fnecoriginalshards(v)$ of the $v$ resultant items (along with their indices). If the original $\fnecoriginalshards(v)$ items are known then reconstruction is just their concatenation. $$\label{eq:erasurecodinginv}
  \fnecrecover{v \in \valcount}{k \in \N}\colon\abracegroup{
    \protoset{\tuple{\blob[2k], \Nmax{v}}}_{\fnecoriginalshards(v)} &\to \blob[2k \cdot \fnecoriginalshards(v)] \\
    \mathbf{c} &\mapsto \begin{cases}
      \encode{\sq{\build{\mathbf{x}}{\tup{\mathbf{x}, i} \orderedin \sqorderby{i}{\tup{\mathbf{x}, i} \in \mathbf{c}}}}} &\when \set{\build{i}{\tup{\mathbf{x}, i} \in \mathbf{c}}} = \Nmax{\fnecoriginalshards(v)}\\
      \text{join}(\text{join}^\#({}^\text{T}\sq{
        \build{
          \ecrecover{v}{}{{\set{\build{
           (\text{split}_{2}(\mathbf{x})\sub{p}, i)
          }{
            \tup{\mathbf{x}, i} \in \mathbf{c}
          }}}}
        }{
          p \in \Nmax{k}
        }
      })) &\text{always}\\
    \end{cases}
  }$$

Segment encoding/decoding may be done using the same functions albeit with a fixed $k = \nicefrac{\Csegmentsize}{2 \cdot \fnecoriginalshards(v)}$. Note that the definition of $\fnecoriginalshards$ ensures this is always an integer, i.e. no padding is required.

## H.2 Code Word representation {#code-word-representation}

For the sake of brevity we call each octet pair a *word*. The code words (including the message words) are treated as element of $\finitefield_{2^{16}}$ finite field. The field is generated as an extension of $\finitefield_2$ using the irreducible polynomial: $$x^{16} + x^5 + x^3 + x^2 + 1$$

Hence: $$\finitefield_{2^{16}} \equiv \frac{\finitefield_2\subb{x}}{x^{16} + x^5 + x^3 + x^2 + 1}$$

We name the generator of $\frac{\finitefield_{2^{16}}}{\finitefield_2}$, the root of the above polynomial, $\authpool$ as such: $\finitefield_{2^{16}} = \finitefield_2(\authpool)$.

Instead of using the standard basis $\set{1, \authpool, \authpool^2, \dots, \authpool^{15}}$, we opt for a representation of $\finitefield_{2^{16}}$ which performs more efficiently for the encoding and the decoding process. To that aim, we name this specific representation of $\finitefield_{2^{16}}$ as $\tilde{\finitefield}_{2^{16}}$ and define it as a vector space generated by the following Cantor basis:

::: center
  ---------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  $v_0$      $1$
  $v_1$      $\authpool^{15} + \authpool^{13} + \authpool^{11} + \authpool^{10} + \authpool^7
                 + \authpool^6 + \authpool^3 + \authpool$
  $v_2$      $\authpool^{13} + \authpool^{12} + \authpool^{11} + \authpool^{10} + \authpool^3
                 + \authpool^2 + \authpool$
  $v_3$      $\authpool^{12} + \authpool^{10} + \authpool^9 + \authpool^5 + \authpool^4 +
                 \authpool^3 + \authpool^2 + \authpool$
  $v_4$      $\authpool^{15} + \authpool^{14} + \authpool^{10} + \authpool^8 + \authpool^7 +
                 \authpool$
  $v_5$      $\authpool^{15} + \authpool^{14} + \authpool^{13} + \authpool^{11} +
                 \authpool^{10} + \authpool^8 + \authpool^5 + \authpool^3 + \authpool^2 + \authpool$
  $v_6$      $\authpool^{15} + \authpool^{12} + \authpool^8 + \authpool^6 + \authpool^3 +
                 \authpool^2$
  $v_7$      $\authpool^{14} + \authpool^4 + \authpool$
  $v_8$      $\authpool^{14} + \authpool^{13} + \authpool^{11} + \authpool^{10} + \authpool^7
                 + \authpool^4 + \authpool^3$
  $v_9$      $\authpool^{12} + \authpool^7 + \authpool^6 + \authpool^4 + \authpool^3$
  $v_{10}$   $\authpool^{14} + \authpool^{13} + \authpool^{11} + \authpool^9 + \authpool^6
                 + \authpool^5 + \authpool^4 + \authpool$
  $v_{11}$   $\authpool^{15} + \authpool^{13} + \authpool^{12} + \authpool^{11} + \authpool^8$
  $v_{12}$   $\authpool^{15} + \authpool^{14} + \authpool^{13} + \authpool^{12} + \authpool^{11} + \authpool^{10} + \authpool^8 + \authpool^7 + \authpool^5 + \authpool^4 + \authpool^3$
  $v_{13}$   $\authpool^{15} + \authpool^{14} + \authpool^{13} + \authpool^{12} +
                 \authpool^{11} + \authpool^9 + \authpool^8 + \authpool^5 + \authpool^4 + \authpool^2$
  $v_{14}$   $\authpool^{15} + \authpool^{14} + \authpool^{13} + \authpool^{12} +
                 \authpool^{11} + \authpool^{10} + \authpool^9 + \authpool^8 + \authpool^5 + \authpool^4 +
                 \authpool^3$
  $v_{15}$   $\authpool^{15} + \authpool^{12} + \authpool^{11} + \authpool^8 + \authpool^4
                 + \authpool^3 + \authpool^2 + \authpool$
  ---------- -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
:::

Every message word $m\sub{i}=m_{i, 15} \ldots m\sub{i, 0}$ consists of 16 bits. As such it could be regarded as binary vector of length 16: $$m\sub{i} = \tup{m\sub{i, 0} \ldots m\sub{i, 15}}$$

Where $m_{i, 0}$ is the least significant bit of message word $m\sub{i}$. Accordingly we consider the field element $\widetilde{m\sub{i}} = \sum^{15}_{j = 0} m\sub{i, j} v\sub{j}$ to represent that message word.

Similarly, we assign each of the $v$ validators a unique index in $\Nmax{v}$.

## H.3 The Generator Polynomial {#the-generator-polynomial}

To erasure code $d = \fnecoriginalshards(v)$ message words into $v$ code words, let $d' = 2^{\ceil{\log_2 d}}$ and $v' = v + d' - d$. We index the code words by indices in $I$ as defined: $$I \equiv \Z\interval{0}{d} \cup \Z\interval{d'}{v'}$$ and deliver the code word at index $i \in I$ to validator $f(i)$, where: $$f(i) \equiv \begin{cases} i & i < d \\ i - (d' - d) & i \geq d' \end{cases}$$

Each index $i \in \Z\interval{0}{v'}$ is represented by the field element: $$\tilde{i} = \sum^{15}_{j = 0} i\sub{j} v\sub{j}$$ where $i = i_{15} \ldots i_0$ is the binary representation of $i$.

We represent each message word as a field element as described in the previous section and interpolate the polynomial $p(y)$ of maximum degree $d' - 1$ satisfying: $$\begin{array}{l}
     p (\tilde{0}) = \widetilde{m_0}\\
     p (\tilde{1}) = \widetilde{m_1}\\
     \vdots\\
     p (\widetilde{d-1}) = \widetilde{m_{d-1}}\\
     p (\tilde{\imath}) = 0 \quad \forall i \in \Z\interval{d}{d'}
   \end{array}$$

After finding $p(y)$, we evaluate it at the remaining indices in $I$, namely $i \in \Z\interval{d'}{v'}$. The code word at index $i \in I$ is $p(\tilde{i})$ and is delivered to validator $f(i)$.

Note that the code is systematic, i.e. $p(\tilde{i})$ is equal to $\widetilde{m_i}$ for $i < d$.

# I Index of Notation {#sec:definitions}

## I.1 Sets {#sets}

### I.1.1 Regular Notation {#regular-notation}

$\finitefield$

:   The set of finite fields.

$\N$

:   The set of non-negative integers. Subscript denotes one greater than the maximum. See section [3.4](#sec:numbers){reference-type="ref" reference="sec:numbers"}.

    $\N^+$

    :   The set of positive integers (not including zero).

    $\balance$

    :   The set of balance values. Equivalent to $\Nbits{64}$. See equation [\[eq:balance\]](#eq:balance){reference-type="ref" reference="eq:balance"}.

    $\gas$

    :   The set of unsigned gas values. Equivalent to $\Nbits{64}$. See equation [\[eq:gasregentry\]](#eq:gasregentry){reference-type="ref" reference="eq:gasregentry"}.

    $\bloblength$

    :   The set of blob length values. Equivalent to $\Nbits{32}$. See section [3.4](#sec:numbers){reference-type="ref" reference="sec:numbers"}.

    $\preimagelen$

    :   The set of lengths under which a preimage may be solicited. A subset of $\bloblength$, equivalent to $\Nmax{2^{32} - 2}$. See equation [\[eq:serviceaccount\]](#eq:serviceaccount){reference-type="ref" reference="eq:serviceaccount"}.

    $\pvmreg$

    :   The set of register values. Equivalent to $\Nbits{64}$. See equation [\[eq:gasregentry\]](#eq:gasregentry){reference-type="ref" reference="eq:gasregentry"}.

    $\serviceid$

    :   The set from which service indices are drawn. Equivalent to $\Nbits{32}$. See section [\[eq:serviceaccounts\]](#eq:serviceaccounts){reference-type="ref" reference="eq:serviceaccounts"}.

    $\timeslot$

    :   The set of timeslot values. Equivalent to $\Nbits{32}$. See equation [\[eq:time\]](#eq:time){reference-type="ref" reference="eq:time"}.

$\mathbb{Q}$

:   The set of rational numbers. Unused.

$\mathbb{Z}$

:   The set of integers. Subscript denotes range. See section [3.4](#sec:numbers){reference-type="ref" reference="sec:numbers"}.

### I.1.2 Custom Notation {#custom-notation}

$\dictionary{K}{V}$

:   The set of dictionaries making a partial bijection of domain $k$ to range $v$. See section [3.5](#sec:dictionaries){reference-type="ref" reference="sec:dictionaries"}.

$\serviceaccount$

:   The set of service $\mathbb{A}$ccounts. See equation [\[eq:serviceaccount\]](#eq:serviceaccount){reference-type="ref" reference="eq:serviceaccount"}.

$\bitstring$

:   The set of $\mathbb{b}$itstrings (Boolean sequences). Subscript denotes length. See section [3.7](#sec:sequences){reference-type="ref" reference="sec:sequences"}.

$\blob$

:   The set of $\mathbb{B}$lobs (octet sequences). Subscript denotes length. See section [3.7](#sec:sequences){reference-type="ref" reference="sec:sequences"}.

    $\blskey$

    :   The set of [bls]{.smallcaps} public keys. A subset of $\blob[144]$. See section [3.8.2](#sec:signing){reference-type="ref" reference="sec:signing"}.

    $\ringroot$

    :   The set of Bandersnatch ring roots. A subset of $\blob[144]$. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"} and appendix [30](#sec:bandersnatch){reference-type="ref" reference="sec:bandersnatch"}.

$\workcontext$

:   The set of work-$\mathbb{C}$ontexts. See equation [\[eq:workcontext\]](#eq:workcontext){reference-type="ref" reference="eq:workcontext"}. *Not used as the set of complex numbers.*

$\workdigest$

:   The set of work-$\mathbb{D}$igests. See equation [\[eq:workdigest\]](#eq:workdigest){reference-type="ref" reference="eq:workdigest"}.

$\workerror$

:   The set of work execution $\mathbb{E}$rrors. See equation [\[eq:workerror\]](#eq:workerror){reference-type="ref" reference="eq:workerror"}.

$\guarantee$

:   The set of work-report $\mathbb{G}$uarantees. See equation [\[eq:guarantee\]](#eq:guarantee){reference-type="ref" reference="eq:guarantee"}.

$\hash$

:   The set of 32-octet cryptographic values, equivalent to $\blob[32]$. Often a $\mathbb{H}$ash function's result. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"}.

    $\edkey$

    :   The set of Ed25519 public keys. A subset of $\blob[32]$. See section [3.8.2](#sec:signing){reference-type="ref" reference="sec:signing"}.

    $\bskey$

    :   The set of Bandersnatch public keys. A subset of $\blob[32]$. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"} and appendix [30](#sec:bandersnatch){reference-type="ref" reference="sec:bandersnatch"}.

$\pvmNinstance$

:   The set representing the state of an $\mathbb{I}$nner [pvm]{.smallcaps} instance. See equation [\[eq:innerpvm\]](#eq:innerpvm){reference-type="ref" reference="eq:innerpvm"}.

$\segment$

:   The set of data segments, equivalent to $\blob[\Csegmentsize]$. See equation [\[eq:segment\]](#eq:segment){reference-type="ref" reference="eq:segment"}.

$\valkey$

:   The set of validator $\mathbb{K}$ey-sets. See equation [\[eq:validatorkeys\]](#eq:validatorkeys){reference-type="ref" reference="eq:validatorkeys"}.

$\implications$

:   The set representing implications of accumulation. See equation [\[eq:implications\]](#eq:implications){reference-type="ref" reference="eq:implications"}.

$\ram$

:   The set of [pvm]{.smallcaps} $\mathbb{M}$emory ([ram]{.smallcaps}) states. See equation [\[eq:pvmmemory\]](#eq:pvmmemory){reference-type="ref" reference="eq:pvmmemory"}.

$\acconeout$

:   The set of single-service accumulation $\mathbb{O}$utputs. See equation [\[eq:acconeout\]](#eq:acconeout){reference-type="ref" reference="eq:acconeout"}.

$\workpackage$

:   The set of work-$\mathbb{P}$ackages. See equation [\[eq:workpackage\]](#eq:workpackage){reference-type="ref" reference="eq:workpackage"}.

$\workreport$

:   The set of work-$\mathbb{R}$eports. See equation [\[eq:workreport\]](#eq:workreport){reference-type="ref" reference="eq:workreport"}. *Not used for the set of real numbers.*

$\partialstate$

:   The set representating a portion of overall $\mathbb{S}$tate, used during accumulation. See equation [\[eq:partialstate\]](#eq:partialstate){reference-type="ref" reference="eq:partialstate"}.

$\defxfer$

:   The set of deferred $\mathbb{t}$ransfers. See equation [\[eq:defxfer\]](#eq:defxfer){reference-type="ref" reference="eq:defxfer"}.

$\safroleticket$

:   The set of slot-sealer $\mathbb{T}$ickets. See equation [\[eq:ticket\]](#eq:ticket){reference-type="ref" reference="eq:ticket"}.

$\operandtuple$

:   The information concerning a single work-item once prepared as an operand for the accumulation function. See equation [\[eq:operandtuple\]](#eq:operandtuple){reference-type="ref" reference="eq:operandtuple"}.

$\valcount$

:   The set of $\mathbb{V}$alidator key-set sizes. See equation [\[eq:valcount\]](#eq:valcount){reference-type="ref" reference="eq:valcount"}.

$\readable{\memory}$

:   The set of $\mathbb{V}$alidly readable indices for [pvm]{.smallcaps} [ram]{.smallcaps} $\memory$. See appendix [24](#sec:virtualmachine){reference-type="ref" reference="sec:virtualmachine"}.

$\writable{\memory}$

:   The set of $\mathbb{V}$alidly writable indices for [pvm]{.smallcaps} [ram]{.smallcaps} $\memory$. See appendix [24](#sec:virtualmachine){reference-type="ref" reference="sec:virtualmachine"}.

$\edsignature{k}{m}$

:   The set of $\mathbb{V}$alid Ed25519 signatures of the key $k$ and message $m$. A subset of $\blob[64]$. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"}.

$\bssignature{k}{c}{m}$

:   The set of $\mathbb{V}$alid Bandersnatch signatures of the public key $k$, context $c$ and message $m$. A subset of $\blob[96]$. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"}.

$\bsringproof{r}{c}{m}$

:   The set of $\mathbb{V}$alid Bandersnatch Ring[vrf]{.smallcaps} proofs of the root $r$, context $c$ and message $m$. A subset of $\blob[784]$. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"}.

$\workitem$

:   The set of $\mathbb{W}$ork items. See equation [\[eq:workitem\]](#eq:workitem){reference-type="ref" reference="eq:workitem"}.

$\privilegestype$

:   The set representing privilege assignments. See equation [\[eq:privilegestype\]](#eq:privilegestype){reference-type="ref" reference="eq:privilegestype"}.

$\avspec$

:   The set of availability specifications. See equation [\[eq:avspec\]](#eq:avspec){reference-type="ref" reference="eq:avspec"}.

## I.2 Functions {#functions}

$\accumulate$

:   The accumulation functions (see section [12.2](#sec:accumulationexecution){reference-type="ref" reference="sec:accumulationexecution"}):

    $\accone$

    :   The single-step accumulation function. See equation [\[eq:accone\]](#eq:accone){reference-type="ref" reference="eq:accone"}.

    $\accpar$

    :   The parallel accumulation function. See equation [\[eq:accpar\]](#eq:accpar){reference-type="ref" reference="eq:accpar"}.

    $\accseq$

    :   The full sequential accumulation function. See equation [\[eq:accseq\]](#eq:accseq){reference-type="ref" reference="eq:accseq"}.

$\histlookup$

:   The historical lookup function. See equation [\[eq:historicallookup\]](#eq:historicallookup){reference-type="ref" reference="eq:historicallookup"}.

$\computereport$

:   The work-report computation function. See equation [\[eq:computereport\]](#eq:computereport){reference-type="ref" reference="eq:computereport"}.

$\makebundle$

:   The bundle assembly function. See equation [\[eq:makebundle\]](#eq:makebundle){reference-type="ref" reference="eq:makebundle"}.

$\transitionstate$

:   The general state transition function. See equations [\[eq:statetransition\]](#eq:statetransition){reference-type="ref" reference="eq:statetransition"}, [\[eq:transitionfunctioncomposition\]](#eq:transitionfunctioncomposition){reference-type="ref" reference="eq:transitionfunctioncomposition"}.

$\Phi$

:   The key-nullifier function. See equation [\[eq:blacklistfilter\]](#eq:blacklistfilter){reference-type="ref" reference="eq:blacklistfilter"}.

$\Psi$

:   The whole-program [pvm]{.smallcaps} machine state-transition function. See equation [24](#sec:virtualmachine){reference-type="ref" reference="sec:virtualmachine"}.

    $\Psi_1$

    :   The single-step ([pvm]{.smallcaps}) machine state-transition function. See appendix [24](#sec:virtualmachine){reference-type="ref" reference="sec:virtualmachine"}.

    $\Psi_A$

    :   The Accumulate [pvm]{.smallcaps} invocation function. See appendix [25](#sec:virtualmachineinvocations){reference-type="ref" reference="sec:virtualmachineinvocations"}.

    $\Psi_H$

    :   The host-function invocation ([pvm]{.smallcaps}) with host-function marshalling. See appendix [24](#sec:virtualmachine){reference-type="ref" reference="sec:virtualmachine"}.

    $\Psi_I$

    :   The Is-Authorized [pvm]{.smallcaps} invocation function. See appendix [25](#sec:virtualmachineinvocations){reference-type="ref" reference="sec:virtualmachineinvocations"}.

    $\Psi_M$

    :   The marshalling whole-program [pvm]{.smallcaps} machine state-transition function. See appendix [24](#sec:virtualmachine){reference-type="ref" reference="sec:virtualmachine"}.

    $\Psi_R$

    :   The Refine [pvm]{.smallcaps} invocation function. See appendix [25](#sec:virtualmachineinvocations){reference-type="ref" reference="sec:virtualmachineinvocations"}.

$\Omega$

:   Virtual machine host-call functions. See appendix [25](#sec:virtualmachineinvocations){reference-type="ref" reference="sec:virtualmachineinvocations"}.

    $\Omega_A$

    :   Assign-core host-call.

    $\Omega_B$

    :   Empower-service host-call.

    $\Omega_C$

    :   Checkpoint host-call.

    $\Omega_D$

    :   Designate-validators host-call.

    $\Omega_E$

    :   Export segment host-call.

    $\Omega_F$

    :   Forget-preimage host-call.

    $\Omega_G$

    :   Gas-remaining host-call.

    $\Omega_H$

    :   Historical-lookup-preimage host-call.

    $\Omega_I$

    :   Information-on-service host-call.

    $\Omega_J$

    :   Eject-service host-call.

    $\Omega_K$

    :   Kickoff-[pvm]{.smallcaps} host-call.

    $\Omega_L$

    :   Lookup-preimage host-call.

    $\Omega_M$

    :   Make-[pvm]{.smallcaps} host-call.

    $\Omega_N$

    :   New-service host-call.

    $\Omega_O$

    :   Poke-[pvm]{.smallcaps} host-call.

    $\Omega_P$

    :   Peek-[pvm]{.smallcaps} host-call.

    $\Omega_Q$

    :   Query-preimage host-call.

    $\Omega_R$

    :   Read-storage host-call.

    $\Omega_S$

    :   Solicit-preimage host-call.

    $\Omega_T$

    :   Transfer host-call.

    $\Omega_U$

    :   Upgrade-service host-call.

    $\Omega_V$

    :   Set-supervisor host-call.

    $\Omega_W$

    :   Write-storage host-call.

    $\Omega_X$

    :   Expunge an inner-[pvm]{.smallcaps} instance or a compiled program module host-call.

    $\Omega_Y$

    :   Fetch data host-call.

    $\Omega_Z$

    :   Pages inner-[pvm]{.smallcaps} memory host-call.

    $\Omega_\Taurus$

    :   Yield accumulation trie result host-call.

    $\Omega_\Aries$

    :   Provide preimage host-call.

    $\Omega_\Gemini$

    :   Grow heap host-call.

    $\Omega_\Gamma$

    :   Compile host-call.

## I.3 Utilities, Externalities and Standard Functions {#utilities-externalities-and-standard-functions}

$\fnmmrappend(\dots)$

:   The Merkle mountain range append function. See equation [\[eq:mmrappend\]](#eq:mmrappend){reference-type="ref" reference="eq:mmrappend"}.

$\fnoctetstobits\sub{n}(\dots)$

:   The octets-to-bits function for $n$ octets. Superscripted ${}^{-1}$ to denote the inverse. See equation [\[eq:bitsfunc\]](#eq:bitsfunc){reference-type="ref" reference="eq:bitsfunc"}.

$\erasurecode{v}{n}{\dots}$

:   The erasure-coding function for $v$ validators and $n$ pieces. See equation [\[eq:erasurecoding\]](#eq:erasurecoding){reference-type="ref" reference="eq:erasurecoding"}.

$\fnecoriginalshards(\dots)$

:   The original-chunk-count function. See equation [\[eq:ecoriginalshards\]](#eq:ecoriginalshards){reference-type="ref" reference="eq:ecoriginalshards"}.

$\encode{\dots}$

:   The octet-sequence encode function. Superscripted ${}^{-1}$ to denote the inverse. See appendix [26](#sec:serialization){reference-type="ref" reference="sec:serialization"}.

$\fnfyshuffle(\dots)$

:   The Fisher-Yates shuffle function. See equation [\[eq:suffle\]](#eq:suffle){reference-type="ref" reference="eq:suffle"}.

$\fnmemgas(L, \ell)$

:   The memory-sized gas function. See equation [\[eq:fnmemgas\]](#eq:fnmemgas){reference-type="ref" reference="eq:fnmemgas"}.

$\blake{\dots}$

:   The Blake 2b 256-bit hash function. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"}.

$\keccak{\dots}$

:   The Keccak 256-bit hash function. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"}.

$\fnmerklejustsubpath{x}(\dots)$

:   The justification path to a specific $2^x$ size page of a constant-depth Merkle tree. See equation [\[eq:constantdepthsubtreemerklejust\]](#eq:constantdepthsubtreemerklejust){reference-type="ref" reference="eq:constantdepthsubtreemerklejust"}.

$\keys{\dots}$

:   The domain, or set of keys, of a dictionary. See section [3.5](#sec:dictionaries){reference-type="ref" reference="sec:dictionaries"}.

$\fnmerklesubtreepage{x}(\dots)$

:   The $2^x$ size page function for a constant-depth Merkle tree. See equation [\[eq:constantdepthsubtreemerkleleafpage\]](#eq:constantdepthsubtreemerkleleafpage){reference-type="ref" reference="eq:constantdepthsubtreemerkleleafpage"}.

$\merklizecd{\dots}$

:   The constant-depth binary Merklization function. See appendix [28](#sec:merklization){reference-type="ref" reference="sec:merklization"}.

$\merklizewb{\dots}$

:   The well-balanced binary Merklization function. See appendix [28](#sec:merklization){reference-type="ref" reference="sec:merklization"}.

$\merklizestate{\dots}$

:   The state Merklization function. See appendix [27](#sec:statemerklization){reference-type="ref" reference="sec:statemerklization"}.

$\getringroot{\dots}$

:   The Bandersnatch ring root function. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"} and appendix [30](#sec:bandersnatch){reference-type="ref" reference="sec:bandersnatch"}.

$\zeropad{n}{\dots}$

:   The octet-array zero-padding function, to exactly $n$ octets. See equation [\[eq:zeropadding\]](#eq:zeropadding){reference-type="ref" reference="eq:zeropadding"}.

$\zeropadtomultiple{n}{\dots}$

:   The octet-array zero-padding function, to a multiple of $n$ octets. See equation [\[eq:zeropaddingtomultiple\]](#eq:zeropaddingtomultiple){reference-type="ref" reference="eq:zeropaddingtomultiple"}.

$\seqfromhash{}{\dots}$

:   The numeric-sequence-from-hash function. See equation [\[eq:sequencefromhash\]](#eq:sequencefromhash){reference-type="ref" reference="eq:sequencefromhash"}.

$\ecrecover{v}{n}{\dots}$

:   The erasure-coding recovery function for $v$ validators and $n$ pieces. See equation [\[eq:erasurecodinginv\]](#eq:erasurecodinginv){reference-type="ref" reference="eq:erasurecodinginv"}.

$\edsigndata{k}{\dots}$

:   The Ed25519 signing function. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"}.

$\blssigndata{k}{\dots}$

:   The [bls]{.smallcaps} signing function. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"}.

$\wallclock$

:   The current time expressed in seconds after the start of the JAM Common Era. See section [4.4](#sec:commonera){reference-type="ref" reference="sec:commonera"}.

$\subifnone{\dots}$

:   The substitute-if-nothing function. See equation [\[eq:substituteifnothing\]](#eq:substituteifnothing){reference-type="ref" reference="eq:substituteifnothing"}.

$\values{\dots}$

:   The range, or set of values, of a dictionary or sequence. See section [3.5](#sec:dictionaries){reference-type="ref" reference="sec:dictionaries"}.

$\sext{n}{\dots}$

:   The signed-extension function for a value in $\Nbits{8n}$. See equation [\[eq:signedextension\]](#eq:signedextension){reference-type="ref" reference="eq:signedextension"}.

$\banderout{\dots}$

:   The alias/output/entropy function of a Bandersnatch [vrf]{.smallcaps} signature/proof. See section [3.8](#sec:cryptography){reference-type="ref" reference="sec:cryptography"} and appendix [30](#sec:bandersnatch){reference-type="ref" reference="sec:bandersnatch"}.

$\fntosigned{n}(\dots)$

:   The into-signed function for a value in $\Nbits{8n}$. Superscripted with ${}^{-1}$ to denote the inverse. See equation [\[eq:signedfunc\]](#eq:signedfunc){reference-type="ref" reference="eq:signedfunc"}.

## I.4 Values {#values}

### I.4.1 Block-context Terms {#block-context-terms}

These terms are all contextualized to a single block. They may be superscripted with some other term to alter the context and reference some other block.

$\ancestors$

:   The ancestor set of the block. See equation [\[eq:ancestors\]](#eq:ancestors){reference-type="ref" reference="eq:ancestors"}.

$\block$

:   The block. See equation [\[eq:block\]](#eq:block){reference-type="ref" reference="eq:block"}.

$\extrinsic$

:   The block extrinsic. See equation [\[eq:extrinsic\]](#eq:extrinsic){reference-type="ref" reference="eq:extrinsic"}.

$\accoutcommitment{v}$

:   The [Beefy]{.smallcaps} signed commitment of validator $v$. See equation [\[eq:accoutsignedcommitment\]](#eq:accoutsignedcommitment){reference-type="ref" reference="eq:accoutsignedcommitment"}.

$\reporters$

:   The set of Ed25519 guarantor keys who made a work-report. See equation [\[eq:guarantorsig\]](#eq:guarantorsig){reference-type="ref" reference="eq:guarantorsig"}.

$\header$

:   The block header. See equation [\[eq:header\]](#eq:header){reference-type="ref" reference="eq:header"}.

$\accumulationstatistics$

:   Service-indexed accumulation statistics for this block. See equations [\[eq:accumulationstatisticsspec\]](#eq:accumulationstatisticsspec){reference-type="ref" reference="eq:accumulationstatisticsspec"} and [\[eq:accumulationstatisticsdef\]](#eq:accumulationstatisticsdef){reference-type="ref" reference="eq:accumulationstatisticsdef"}.

$\guarantorassignments$

:   The current core assignments. See section [11.3](#sec:coresandvalidators){reference-type="ref" reference="sec:coresandvalidators"}.

$\guarantorassignmentsunderlastrotation$

:   The core assignments in the previous rotation. See section [11.3](#sec:coresandvalidators){reference-type="ref" reference="sec:coresandvalidators"}.

$\justbecameavailable$

:   The sequence of work-reports which have now become available and ready for accumulation. See equation [\[eq:availableworkreports\]](#eq:availableworkreports){reference-type="ref" reference="eq:availableworkreports"}.

$\isticketed$

:   The ticketed condition, true if the block was sealed with a ticket signature rather than a fallback. See equations [\[eq:ticketconditiontrue\]](#eq:ticketconditiontrue){reference-type="ref" reference="eq:ticketconditiontrue"} and [\[eq:ticketconditionfalse\]](#eq:ticketconditionfalse){reference-type="ref" reference="eq:ticketconditionfalse"}.

$\isaudited$

:   The audit condition, equal to $\top$ once the block is audited. See section [17](#sec:auditing){reference-type="ref" reference="sec:auditing"}.

Without any superscript, the block is assumed to the block being imported or, if no block is being imported, the head of the best chain (see section [19](#sec:bestchain){reference-type="ref" reference="sec:bestchain"}). Explicit block-contextualizing superscripts include:

$\block^\natural$

:   The latest finalized block. See equation [19](#sec:bestchain){reference-type="ref" reference="sec:bestchain"}.

$\block^\flat$

:   The block at the head of the best chain. See equation [19](#sec:bestchain){reference-type="ref" reference="sec:bestchain"}.

### I.4.2 State components {#state-components}

Here, the prime annotation indicates posterior state. Individual components may be identified with a letter subscript.

$\authpool$

:   The core $\authpool$uthorizations pool. See equation [\[eq:authstatecomposition\]](#eq:authstatecomposition){reference-type="ref" reference="eq:authstatecomposition"}.

$\recent$

:   Log of recent activity. See equation [\[eq:recentspec\]](#eq:recentspec){reference-type="ref" reference="eq:recentspec"}.

    $\recenthistory$

    :   Information on the most recent blocks. See equation [\[eq:recenthistoryspec\]](#eq:recenthistoryspec){reference-type="ref" reference="eq:recenthistoryspec"}.

    $\accoutbelt$

    :   The Merkle mountain belt for accumulating Accumulation outputs. See equations [\[eq:accoutbeltspec\]](#eq:accoutbeltspec){reference-type="ref" reference="eq:accoutbeltspec"} and [\[eq:accoutbeltdef\]](#eq:accoutbeltdef){reference-type="ref" reference="eq:accoutbeltdef"}.

$\safrole$

:   State concerning Safrole. See equation [\[eq:consensusstatecomposition\]](#eq:consensusstatecomposition){reference-type="ref" reference="eq:consensusstatecomposition"}.

    $\ticketaccumulator$

    :   The sealing lottery ticket accumulator. See equation [\[eq:ticketaccumulatorsealticketsspec\]](#eq:ticketaccumulatorsealticketsspec){reference-type="ref" reference="eq:ticketaccumulatorsealticketsspec"}.

    $\pendingset$

    :   The keys for the validators of the next epoch, equivalent to those keys which constitute $\epochroot$. See equation [\[eq:validatorkeys\]](#eq:validatorkeys){reference-type="ref" reference="eq:validatorkeys"}.

    $\sealtickets$

    :   The slot-sealer sequence of the current epoch. See equation [\[eq:ticketaccumulatorsealticketsspec\]](#eq:ticketaccumulatorsealticketsspec){reference-type="ref" reference="eq:ticketaccumulatorsealticketsspec"}.

    $\epochroot$

    :   The Bandersnatch root for the current epoch's ticket submissions. See equation [\[eq:epochrootspec\]](#eq:epochrootspec){reference-type="ref" reference="eq:epochrootspec"}.

$\accountspre$

:   The (prior) state of the service accounts. See equation [\[eq:serviceaccounts\]](#eq:serviceaccounts){reference-type="ref" reference="eq:serviceaccounts"}.

    $\accountspostacc$

    :   The post-accumulation, pre-preimage integration intermediate state. See equation [\[eq:accountspostaccdef\]](#eq:accountspostaccdef){reference-type="ref" reference="eq:accountspostaccdef"}.

$\entropy$

:   The entropy accumulator and epochal randomness. See equation [\[eq:entropycomposition\]](#eq:entropycomposition){reference-type="ref" reference="eq:entropycomposition"}.

$\stagingset$

:   The validator keys and metadata to be drawn from next. See equation [\[eq:validatorkeys\]](#eq:validatorkeys){reference-type="ref" reference="eq:validatorkeys"}.

$\activeset$

:   The validator keys and metadata currently active. See equation [\[eq:validatorkeys\]](#eq:validatorkeys){reference-type="ref" reference="eq:validatorkeys"}.

$\previousset$

:   The validator keys and metadata which were active in the prior epoch. See equation [\[eq:validatorkeys\]](#eq:validatorkeys){reference-type="ref" reference="eq:validatorkeys"}.

$\availassignments$

:   The availability assignments. A core's availability assignment is the work-report guarantee which is being made available prior to accumulation. See equation [\[eq:reportingstate\]](#eq:reportingstate){reference-type="ref" reference="eq:reportingstate"}.

    $\availassignmentspostjudgment$

    :   The post-judgment, pre-assurances-extrinsic intermediate state. See equation [\[eq:removenonpositive\]](#eq:removenonpositive){reference-type="ref" reference="eq:removenonpositive"}.

    $\availassignmentspostassurances$

    :   The post-assurances-extrinsic, pre-guarantees-extrinsic intermediate state. See equation [\[eq:availassignmentspostassurancesdef\]](#eq:availassignmentspostassurancesdef){reference-type="ref" reference="eq:availassignmentspostassurancesdef"}.

$\thestate$

:   The overall state of the system. See equations [\[eq:statetransition\]](#eq:statetransition){reference-type="ref" reference="eq:statetransition"}, [\[eq:statecomposition\]](#eq:statecomposition){reference-type="ref" reference="eq:statecomposition"}.

$\thetime$

:   The most recent block's timeslot. See equation [\[eq:timeslotindex\]](#eq:timeslotindex){reference-type="ref" reference="eq:timeslotindex"}.

$\authqueue$

:   The authorization queue. See equation [\[eq:authstatecomposition\]](#eq:authstatecomposition){reference-type="ref" reference="eq:authstatecomposition"}.

$\disputes$

:   Past judgments on work-reports and validators. See equation [\[eq:disputesspec\]](#eq:disputesspec){reference-type="ref" reference="eq:disputesspec"}.

    $\badset$

    :   Work-reports judged to be incorrect. See equation [\[eq:badsetdef\]](#eq:badsetdef){reference-type="ref" reference="eq:badsetdef"}.

    $\goodset$

    :   Work-reports judged to be correct. See equation [\[eq:goodsetdef\]](#eq:goodsetdef){reference-type="ref" reference="eq:goodsetdef"}.

    $\wonkyset$

    :   Work-reports whose validity is judged to be unknowable. See equation [\[eq:wonkysetdef\]](#eq:wonkysetdef){reference-type="ref" reference="eq:wonkysetdef"}.

    $\offenders$

    :   Validators who made a judgment found to be incorrect. See equation [\[eq:offendersdef\]](#eq:offendersdef){reference-type="ref" reference="eq:offendersdef"}.

$\privileges$

:   The privileged service indices. See equation [\[eq:privilegesspec\]](#eq:privilegesspec){reference-type="ref" reference="eq:privilegesspec"}.

    $\manager$

    :   The index of the blessed service. See equation [\[eq:accountspostaccdef\]](#eq:accountspostaccdef){reference-type="ref" reference="eq:accountspostaccdef"}.

    $\assigners$

    :   The indices of the services able to assign each core's authorizer queue. See equation [\[eq:accountspostaccdef\]](#eq:accountspostaccdef){reference-type="ref" reference="eq:accountspostaccdef"}.

    $\delegator$

    :   The index of the designate service. See equation [\[eq:accountspostaccdef\]](#eq:accountspostaccdef){reference-type="ref" reference="eq:accountspostaccdef"}.

    $\registrar$

    :   The index of the registrar service. See equation [\[eq:accountspostaccdef\]](#eq:accountspostaccdef){reference-type="ref" reference="eq:accountspostaccdef"}.

    $\alwaysaccers$

    :   The always-accumulate service indices and their basic gas allowance. See equation [\[eq:accountspostaccdef\]](#eq:accountspostaccdef){reference-type="ref" reference="eq:accountspostaccdef"}.

$\activity$

:   The activity statistics for the validators. See equation [\[eq:activityspec\]](#eq:activityspec){reference-type="ref" reference="eq:activityspec"}.

$\ready$

:   The accumulation queue. See equation [\[eq:readyspec\]](#eq:readyspec){reference-type="ref" reference="eq:readyspec"}.

$\accumulated$

:   The accumulation history. See equation [\[eq:accumulatedspec\]](#eq:accumulatedspec){reference-type="ref" reference="eq:accumulatedspec"}.

$\lastaccout$

:   The most recent Accumulation outputs. See equations [\[eq:lastaccoutspec\]](#eq:lastaccoutspec){reference-type="ref" reference="eq:lastaccoutspec"} and [\[eq:finalstateaccumulation\]](#eq:finalstateaccumulation){reference-type="ref" reference="eq:finalstateaccumulation"}.

### I.4.3 Virtual Machine components {#virtual-machine-components}

$\varepsilon$

:   The exit-reason resulting from all machine state transitions.

$\nu$

:   The immediate values of an instruction.

$\memory$

:   The memory sequence; a member of the set $\ram$.

$\gascounter$

:   The gas counter.

$\registers$

:   The registers.

$\zeta$

:   The instruction sequence.

$\varpi$

:   The sequence of basic blocks of the program.

$\imath$

:   The instruction counter.

### I.4.4 Constants {#constants}

$\Cnoshowseconds = 20$

:   The period, in seconds, between receiving an announcement of intent to audit a report and assessing the signer of the announcement as a "no-show". See section [17.3](#sec:auditselection){reference-type="ref" reference="sec:auditselection"}.

$\Cmintrancheageseconds = 2$

:   The minimum age of a tranche, in seconds, before it can be considered empty (no announcements received) or satisfied (all announcements matched by judgments). See section [17.3](#sec:auditselection){reference-type="ref" reference="sec:auditselection"}.

$\Citemdeposit = 10$

:   The additional minimum balance required per item of elective service state. See equation [\[eq:deposits\]](#eq:deposits){reference-type="ref" reference="eq:deposits"}.

$\Cbytedeposit = 1$

:   The additional minimum balance required per octet of elective service state. See equation [\[eq:deposits\]](#eq:deposits){reference-type="ref" reference="eq:deposits"}.

$\Cbasedeposit = 100$

:   The basic minimum balance which all services require. See equation [\[eq:deposits\]](#eq:deposits){reference-type="ref" reference="eq:deposits"}.

$\Ccorecount = 341$

:   The total number of cores.

$\Cexpungeperiod = 19,200$

:   The period in timeslots after which an unreferenced preimage may be expunged. See `forget` definition in section [25.5.3](#sec:accumulatefunctions){reference-type="ref" reference="sec:accumulatefunctions"}.

$\Cepochlen = 600$

:   The length of an epoch in timeslots. See section [4.8](#sec:epochsandslots){reference-type="ref" reference="sec:epochsandslots"}.

$\Creportaccgas = 47,000,000$

:   The gas allocated to invoke a work-report's Accumulation logic. Equivalent to 10 ms on the reference hardware clocked at 4.7 GHz.

$\Cpackageauthgas = 235,000,000$

:   The gas allocated to invoke a work-package's Is-Authorized logic. Equivalent to 50 ms on the reference hardware clocked at 4.7 GHz.

$\Cpackagerefgas = 23,500,000,000$

:   The gas allocated to invoke a work-package's Refine logic. Equivalent to 5 s on the reference hardware clocked at 4.7 GHz.

$\Cblockaccgas = 16,450,000,000$

:   The total gas allocated across for all Accumulation. Should be no smaller than $\Creportaccgas\cdot\Ccorecount + \sum_{\kv{s}{g} \in \alwaysaccers}(g)$. Equivalent to 3.5 s on the reference hardware clocked at 4.7 GHz.

$\Crecenthistorylen = 8$

:   The size of recent history, in blocks. See equation [\[eq:recenthistorydef\]](#eq:recenthistorydef){reference-type="ref" reference="eq:recenthistorydef"}.

$\Cmaxpackageitems = 16$

:   The maximum amount of work items in a package. See equations [\[eq:workreport\]](#eq:workreport){reference-type="ref" reference="eq:workreport"} and [\[eq:workpackage\]](#eq:workpackage){reference-type="ref" reference="eq:workpackage"}.

$\Cmaxreportdeps = 8$

:   The maximum sum of dependency items in a work-report. See equation [\[eq:limitreportdeps\]](#eq:limitreportdeps){reference-type="ref" reference="eq:limitreportdeps"}.

$\Cmaxblocktickets = 16$

:   The maximum number of tickets which may be submitted in a single extrinsic. See equation [\[eq:enforceticketlimit\]](#eq:enforceticketlimit){reference-type="ref" reference="eq:enforceticketlimit"}.

$\Cmaxlookupanchorage = 14,400$

:   The maximum age in timeslots of the lookup anchor. See equation [\[eq:limitlookupanchorage\]](#eq:limitlookupanchorage){reference-type="ref" reference="eq:limitlookupanchorage"}.

$\mathsf{M}$

:   Host-function gas costs, see below.

$\Cmaxextrinsicverdicts = 16$

:   The maximum number of verdicts which may be included in a single extrinsic. See equation [\[eq:disputesextrinsics\]](#eq:disputesextrinsics){reference-type="ref" reference="eq:disputesextrinsics"}.

$\Cmaxextrinsicoffenses = 16$

:   The maximum number each of culprits or faults which may be included in a single extrinsic. See equation [\[eq:disputesextrinsics\]](#eq:disputesextrinsics){reference-type="ref" reference="eq:disputesextrinsics"}.

$\Cmaxxtpreimageslen = 256$

:   The maximum length of the preimages component of the extrinsic ($\xtpreimages$). See equation [\[eq:xtpreimages\]](#eq:xtpreimages){reference-type="ref" reference="eq:xtpreimages"}.

$\Cmaxxtpreimagesdatasize = 2^{25}$

:   The maximum number of data octets in the preimages component of the extrinsic ($\xtpreimages$). See equation [\[eq:maxxtpreimagesdatasize\]](#eq:maxxtpreimagesdatasize){reference-type="ref" reference="eq:maxxtpreimagesdatasize"}.

$\Cauthpoolsize = 8$

:   The maximum number of items in the authorizations pool. See equation [\[eq:authstatecomposition\]](#eq:authstatecomposition){reference-type="ref" reference="eq:authstatecomposition"}.

$\Cslotseconds = 6$

:   The slot period, in seconds. See equation [4.8](#sec:epochsandslots){reference-type="ref" reference="sec:epochsandslots"}.

$\Cauthqueuesize = 80$

:   The number of items in the authorizations queue. See equation [\[eq:authstatecomposition\]](#eq:authstatecomposition){reference-type="ref" reference="eq:authstatecomposition"}.

$\Crotationperiod = 10$

:   The rotation period of validator-core assignments, in timeslots. See sections [11.3](#sec:coresandvalidators){reference-type="ref" reference="sec:coresandvalidators"} and [11.4](#sec:workreportguarantees){reference-type="ref" reference="sec:workreportguarantees"}.

$\Cminpublicindex = 2^{16}$

:   The minimum public service index. Services of indices below these may only be created by the Registrar. See equation [\[eq:newserviceindex\]](#eq:newserviceindex){reference-type="ref" reference="eq:newserviceindex"}.

$\Cmaxpackagexts = 128$

:   The maximum number of extrinsics in a work-package. See equation [\[eq:limitworkpackagebandwidth\]](#eq:limitworkpackagebandwidth){reference-type="ref" reference="eq:limitworkpackagebandwidth"}.

$\Cassurancetimeoutperiod = 5$

:   The period in timeslots after which reported but unavailable work is cleared. See equation [\[eq:availassignmentspostassurancesdef\]](#eq:availassignmentspostassurancesdef){reference-type="ref" reference="eq:availassignmentspostassurancesdef"}.

$\Cmaxauthcodesize = 196,608$

:   The maximum size of is-authorized code in octets. See equation [\[eq:isauthinvocation\]](#eq:isauthinvocation){reference-type="ref" reference="eq:isauthinvocation"}.

$\Cmaxbundlesize = 13,904,950$

:   The maximum size of a work-package bundle in octets. See equation [\[eq:maxbundlesize\]](#eq:maxbundlesize){reference-type="ref" reference="eq:maxbundlesize"}.

$\Cmaxservicecodesize = 4,000,000$

:   The maximum size of service code in octets. See equations [\[eq:refinvocation\]](#eq:refinvocation){reference-type="ref" reference="eq:refinvocation"} & [\[eq:accinvocation\]](#eq:accinvocation){reference-type="ref" reference="eq:accinvocation"}.

$\Csegmentsize = 4104$

:   The size of a segment in octets. See section [14.2.1](#sec:segments){reference-type="ref" reference="sec:segments"}.

$\Csegmentfootprint = \Csegmentsize + 32\ceil{\log_2(\Cmaxpackageexports)} = 4488$

:   The additional footprint in the Audits DA of a single imported segment. See equation [\[eq:segmentfootprint\]](#eq:segmentfootprint){reference-type="ref" reference="eq:segmentfootprint"}.

$\Cmaxinputsize = 13,791,360$

:   The maximum size of the input data of a work-package, in octets: its concatenated variable-size blobs, extrinsics and imported segments. See equation [\[eq:checkextractsize\]](#eq:checkextractsize){reference-type="ref" reference="eq:checkextractsize"}.

$\Cmaxpackageimports = 3,072$

:   The maximum number of imports in a work-package. See equation [\[eq:limitworkpackagebandwidth\]](#eq:limitworkpackagebandwidth){reference-type="ref" reference="eq:limitworkpackagebandwidth"}.

$\Cmaxreportvarsize = 48\cdot2^{10}$

:   The maximum total size of all unbounded blobs in a work-report, in octets. See equation [\[eq:limitworkreportsize\]](#eq:limitworkreportsize){reference-type="ref" reference="eq:limitworkreportsize"}.

$\Cmemosize = 128$

:   The size of a transfer memo in octets. See equation [\[eq:defxfer\]](#eq:defxfer){reference-type="ref" reference="eq:defxfer"}.

$\Cmaxpackageexports = 3,072$

:   The maximum number of exports in a work-package. See equation [\[eq:limitworkpackagebandwidth\]](#eq:limitworkpackagebandwidth){reference-type="ref" reference="eq:limitworkpackagebandwidth"}.

$\mathsf{X}$

:   Context strings, see below.

$\Cepochtailstart = 500$

:   The number of slots into an epoch at which ticket-submission ends. See sections [6.5](#sec:slotkeysequence){reference-type="ref" reference="sec:slotkeysequence"}, [6.6](#sec:epochmarker){reference-type="ref" reference="sec:epochmarker"} and [6.7](#sec:safrolextandtickets){reference-type="ref" reference="sec:safrolextandtickets"}.

$\Cpvmdynaddralign = 2$

:   The [pvm]{.smallcaps} dynamic address alignment factor. See equation [\[eq:jumptablealignment\]](#eq:jumptablealignment){reference-type="ref" reference="eq:jumptablealignment"}.

$\Cpvmmaxcodesize = 2^{25}$

:   The maximum size of the instruction data of a [pvm]{.smallcaps} program blob, in octets. See equation [\[eq:deblob\]](#eq:deblob){reference-type="ref" reference="eq:deblob"}.

$\Cpvminitinputsize = 2^{24}$

:   The standard [pvm]{.smallcaps} program initialization input data size. See equation [24.7](#sec:standardprograminit){reference-type="ref" reference="sec:standardprograminit"}.

$\Cpvmmaxjumptableentries = 2^{24}$

:   The maximum number of entries in the dynamic jump table of a [pvm]{.smallcaps} program blob. See equation [\[eq:deblob\]](#eq:deblob){reference-type="ref" reference="eq:deblob"}.

$\Cpvmpagesize = 2^{12}$

:   The [pvm]{.smallcaps} memory page size. See equation [\[eq:pvmmemory\]](#eq:pvmmemory){reference-type="ref" reference="eq:pvmmemory"}.

$\Cpvminitzonesize = 2^{16}$

:   The standard [pvm]{.smallcaps} program initialization zone size. See section [24.7](#sec:standardprograminit){reference-type="ref" reference="sec:standardprograminit"}.

### I.4.5 Host-function gas costs {#host-function-gas-costs}

These constants are used in the host function gas cost equations in appendix [25](#sec:virtualmachineinvocations){reference-type="ref" reference="sec:virtualmachineinvocations"}. The constant term for the host function $\Omega_\square$ is denoted $\mathsf{M}_{\square,c}$, or simply $\mathsf{M}_\square$ if there are no other terms. The octet-linear term, if there is one, is denoted $\mathsf{M}_{\square,\ell}$ and specifies gas per 1024 octets. The page-linear term, again optional, is denoted $\mathsf{M}_{\square,p}$ and specifies gas per page. The gas for a host call with constant term $c$ and octet-linear term $L$ with $\ell$ octets is $c + \fnmemgas(L, \ell)$ (see equation [\[eq:fnmemgas\]](#eq:fnmemgas){reference-type="ref" reference="eq:fnmemgas"}).

$\Cgasunknown = 1000$

:   Gas cost charged for an unknown host-call.

$\CgasA = 1818$

:   $\Omega_A$ (`assign`) base gas cost.

$\CgasBconst = 422$

:   $\Omega_B$ (`bless`) base gas cost.

$\CgasBlinear = 20$

:   $\Omega_B$ (`bless`) gas per record.

$\CgasC = 103$

:   $\Omega_C$ (`checkpoint`) base gas cost.

$\CgasDconst = 1100$

:   $\Omega_D$ (`designate`) base gas cost.

$\CgasDlinear = 302$

:   $\Omega_D$ (`designate`) gas per validator.

$\CgasE = 3521$

:   $\Omega_E$ (`export`) base gas cost.

$\CgasF = 3250$

:   $\Omega_F$ (`forget`) base gas cost.

$\CgasG = 48$

:   $\Omega_G$ (`gas`) base gas cost.

$\CgasHconst = 1125$

:   $\Omega_H$ (`historical_lookup`) base gas cost.

$\CgasHlinear = 264$

:   $\Omega_H$ (`historical_lookup`) gas per 1024 octets ($\fnmemgas(\CgasHlinear, \ell)$).

$\CgasI = 703$

:   $\Omega_I$ (`info`) base gas cost.

$\CgasJ = 458$

:   $\Omega_J$ (`eject`) base gas cost.

$\CgasK = 968$

:   $\Omega_K$ (`invoke`) base gas cost.

$\CgasLconst = 600$

:   $\Omega_L$ (`lookup`) base gas cost.

$\CgasLlinear = 248$

:   $\Omega_L$ (`lookup`) gas per 1024 octets ($\fnmemgas(\CgasLlinear, \ell)$).

$\CgasM = 1862$

:   $\Omega_M$ (`machine`) gas cost.

$\CgasN = 3855$

:   $\Omega_N$ (`new`) base gas cost.

$\CgasOconst = 297$

:   $\Omega_O$ (`poke`) base gas cost.

$\CgasOlinear = 224$

:   $\Omega_O$ (`poke`) gas per 1024 octets ($\fnmemgas(\CgasOlinear, \ell)$).

$\CgasPconst = 377$

:   $\Omega_P$ (`peek`) base gas cost.

$\CgasPlinear = 336$

:   $\Omega_P$ (`peek`) gas per 1024 octets ($\fnmemgas(\CgasPlinear, \ell)$).

$\CgasQ = 643$

:   $\Omega_Q$ (`query`) base gas cost.

$\CgasRconst = 2407$

:   $\Omega_R$ (`read`) base gas cost.

$\CgasRkeylinear = 1736$

:   $\Omega_R$ (`read`) key gas per 1024 octets ($\fnmemgas(\CgasRkeylinear, \ell)$).

$\CgasRvallinear = 248$

:   $\Omega_R$ (`read`) value gas per 1024 octets ($\fnmemgas(\CgasRvallinear, \ell)$).

$\CgasS = 2193$

:   $\Omega_S$ (`solicit`) base gas cost.

$\CgasT = 575$

:   $\Omega_T$ (`transfer`) base gas cost.

$\CgasU = 1028$

:   $\Omega_U$ (`upgrade`) base gas cost.

$\CgasV = 1000$

:   $\Omega_V$ (`supervisor`) base gas cost.

$\CgasWconst = 2442$

:   $\Omega_W$ (`write`) base gas cost.

$\CgasWvallinear = 216$

:   $\Omega_W$ (`write`) gas per 1024 octets ($\fnmemgas(\CgasWvallinear, \ell)$).

$\CgasWkeylinear = 3358$

:   $\Omega_W$ (`write`) key gas per 1024 octets ($\fnmemgas(\CgasWkeylinear, \ell)$).

$\CgasX = 335$

:   $\Omega_X$ (`expunge`) base gas cost.

$\CgasYc{0} = 390, \CgasYl{0} = 0$

:   $\Omega_Y$ (`fetch`) case 0: protocol parameters.

$\CgasYc{1} = 103, \CgasYl{1} = 0$

:   $\Omega_Y$ (`fetch`) case 1: entropy.

$\CgasYc{2} = 80, \CgasYl{2} = 96$

:   $\Omega_Y$ (`fetch`) case 2: auth trace.

$\CgasYc{3} = 85, \CgasYl{3} = 96$

:   $\Omega_Y$ (`fetch`) case 3: any extrinsic, by index.

$\CgasYc{4} = 85, \CgasYl{4} = 96$

:   $\Omega_Y$ (`fetch`) case 4: our extrinsic, by index.

$\CgasYc{5} = 171, \CgasYl{5} = 0$

:   $\Omega_Y$ (`fetch`) case 5: any import, by index.

$\CgasYc{6} = 171, \CgasYl{6} = 0$

:   $\Omega_Y$ (`fetch`) case 6: our import, by index.

$\CgasYc{7} = 85, \CgasYl{7} = 96$

:   $\Omega_Y$ (`fetch`) case 7: encoded work-package.

$\CgasYc{8} = 84, \CgasYl{8} = 0$

:   $\Omega_Y$ (`fetch`) case 8: auth config.

$\CgasYc{9} = 88, \CgasYl{9} = 0$

:   $\Omega_Y$ (`fetch`) case 9: auth token.

$\CgasYc{10} = 111, \CgasYl{10} = 0$

:   $\Omega_Y$ (`fetch`) case 10: refine context.

$\CgasYc{11} = 317, \CgasYl{11} = 0$

:   $\Omega_Y$ (`fetch`) case 11: items summary.

$\CgasYc{12} = 250, \CgasYl{12} = 0$

:   $\Omega_Y$ (`fetch`) case 12: any item summary.

$\CgasYc{13} = 95, \CgasYl{13} = 96$

:   $\Omega_Y$ (`fetch`) case 13: any payload.

$\CgasYc{14} = 287, \CgasYl{14} = 400$

:   $\Omega_Y$ (`fetch`) case 14: accumulate items.

$\CgasYc{15} = 355, \CgasYl{15} = 344$

:   $\Omega_Y$ (`fetch`) case 15: any accumulate item.

$\CgasYunknown = 80$

:   $\Omega_Y$ (`fetch`) otherwise: nothing.

$\CgasZallocconst = 275$

:   $\Omega_Z$ (`pages`) alloc base gas cost.

$\CgasZalloclinear = 121$

:   $\Omega_Z$ (`pages`) alloc gas per page.

$\CgasZfreeconst = 212$

:   $\Omega_Z$ (`pages`) free base gas cost.

$\CgasZfreelinear = 118$

:   $\Omega_Z$ (`pages`) free gas per page.

$\CgasZsetmodeconst = 130$

:   $\Omega_Z$ (`pages`) setmode base gas cost.

$\CgasZsetmodelinear = 29$

:   $\Omega_Z$ (`pages`) setmode gas per page.

$\CgasZinvalid = 80$

:   $\Omega_Z$ (`pages`) invalid-$r$ base gas cost.

$\CgasTaurus = 98$

:   $\Omega_\Taurus$ (`yield`) base gas cost.

$\CgasAriesconst = 3980$

:   $\Omega_\Aries$ (`provide`) base gas cost.

$\CgasArieslinear = 2264$

:   $\Omega_\Aries$ (`provide`) gas per 1024 octets ($\fnmemgas(\CgasArieslinear, \ell)$).

$\CgasGeminiconst = 275$

:   $\Omega_\Gemini$ (`grow_heap`) base gas cost.

$\CgasGeminilinear = 121$

:   $\Omega_\Gemini$ (`grow_heap`) gas per additional page.

$\CgasGammamemconst = 1862$

:   $\Omega_\Gamma$ (`compile`) base gas cost when compiling from memory.

$\CgasGammadbconst = 1862$

:   $\Omega_\Gamma$ (`compile`) base gas cost when compiling from the database.

$\CgasGammamemlinear = 264$

:   $\Omega_\Gamma$ (`compile`) in-memory read gas per 1024 octets ($\fnmemgas(\CgasGammamemlinear, \ell)$).

$\CgasGammadblinear = 366$

:   $\Omega_\Gamma$ (`compile`) database lookup read gas per 1024 octets ($\fnmemgas(\CgasGammadblinear, \ell)$).

### I.4.6 Signing Contexts {#signing-contexts}

$\Xavailable = \token{\$jam\_available}$

:   *Ed25519* Availability assurances. See equation [\[eq:assurancesig\]](#eq:assurancesig){reference-type="ref" reference="eq:assurancesig"}.

$\Xbeefy = \token{\$jam\_beefy}$

:   *[bls]{.smallcaps}* Accumulate-result-root-[mmr]{.smallcaps} commitment. See equation [\[eq:accoutsignedcommitment\]](#eq:accoutsignedcommitment){reference-type="ref" reference="eq:accoutsignedcommitment"}.

$\Xentropy = \token{\$jam\_entropy}$

:   On-chain entropy generation. See equation [\[eq:vrfsigcheck\]](#eq:vrfsigcheck){reference-type="ref" reference="eq:vrfsigcheck"}.

$\Xfallback = \token{\$jam\_fallback\_seal}$

:   *Bandersnatch* Fallback block seal. See equation [\[eq:ticketconditionfalse\]](#eq:ticketconditionfalse){reference-type="ref" reference="eq:ticketconditionfalse"}.

$\Xguarantee = \token{\$jam\_guarantee}$

:   *Ed25519* Guarantee statements. See equation [\[eq:guarantorsig\]](#eq:guarantorsig){reference-type="ref" reference="eq:guarantorsig"}.

$\Xticket = \token{\$jam\_ticket\_seal}$

:   *Bandersnatch Ring[vrf]{.smallcaps}* Ticket generation and regular block seal. See equation [\[eq:ticketconditiontrue\]](#eq:ticketconditiontrue){reference-type="ref" reference="eq:ticketconditiontrue"}.

$\Xaudit = \token{\$jam\_audit}$

:   *Bandersnatch* Audit selection entropy. See equations [\[eq:initialaudit\]](#eq:initialaudit){reference-type="ref" reference="eq:initialaudit"} and [\[eq:latertranches\]](#eq:latertranches){reference-type="ref" reference="eq:latertranches"}.

$\Xvalid = \token{\$jam\_valid}$

:   *Ed25519* Judgments for valid work-reports. See equation [\[eq:judgments\]](#eq:judgments){reference-type="ref" reference="eq:judgments"}.

$\Xinvalid = \token{\$jam\_invalid}$

:   *Ed25519* Judgments for invalid work-reports. See equation [\[eq:judgments\]](#eq:judgments){reference-type="ref" reference="eq:judgments"}.

[^1]: The gas mechanism did restrict what programs can execute on it by placing an upper bound on the number of steps which may be executed, but some restriction to avoid infinite-computation must surely be introduced in a permissionless setting.

[^2]: Practical matters do limit the level of real decentralization. Validator software expressly provides functionality to allow a single instance to be configured with multiple key sets, systematically facilitating a much lower level of actual decentralization than the apparent number of actors, both in terms of individual operators and hardware. Using data collated by [@hildobby2024eth2] on Ethereum 2, one can see one major node operator, Lido, has steadily accounted for almost one-third of the almost one million crypto-economic participants.

[^3]: Ethereum's developers hope to change this to something more secure, but no timeline is fixed.

[^4]: Some initial thoughts on the matter resulted in a proposal by [@sadana2024bringing] to utilize Polkadot technology as a means of helping create a modicum of compatibility between roll-up ecosystems!

[^5]: In all likelihood actually substantially more as this was using low-tier "spare" hardware in consumer units, and our recompiler was unoptimized.

[^6]: Earlier node versions utilized Arweave network, a decentralized data store, but this was found to be unreliable for the data throughput which Solana required.

[^7]: Practically speaking, blockchains sometimes make assumptions of some fraction of participants whose behavior is simply *honest*, and not provably incorrect nor otherwise economically disincentivized. While the assumption may be reasonable, it must nevertheless be stated apart from the rules of state-transition.

[^8]: 1,735,732,800 seconds after the Unix Epoch.

[^9]: This is three fewer than [risc-v]{.smallcaps}'s 16, however the amount that program code output by compilers uses is 13 since two are reserved for operating system use and the third is fixed as zero

[^10]: Technically there is some small assumption of state, namely that some modestly recent instance of each service's preimages. The specifics of this are discussed in section [14.3](#sec:packagesanditems){reference-type="ref" reference="sec:packagesanditems"}.

[^11]: This requirement may seem somewhat arbitrary, but these happen to be the decision thresholds for our three possible actions and are acceptable since the security assumptions include the requirement that at least two-thirds-plus-one validators are live ([@cryptoeprint:2024/961] discusses the security implications in depth).

[^12]: This is a "soft" implication since there is no consequence on-chain if dishonestly reported. For more information on this implication see section [16](#sec:assurance){reference-type="ref" reference="sec:assurance"}.

[^13]: With one exception: provided preimages are not discarded

[^14]: The work-report selection depends on observed messages from other validators and the time elapsed since various events. It is deterministic in the sense that given a block and these inputs, the selection is precisely defined.

[^15]: The latest "proto-danksharding" changes allow it to accept 87.3[kb]{.smallcaps}/s in committed-to data though this is not directly available within state, so we exclude it from this illustration, though including it with the input data would change the results little.

[^16]: This is detailed at [{https://hackmd.io/@XXX9CM1uSSCWVNFRYaSB5g/HJarTUhJA}]({https://hackmd.io/@XXX9CM1uSSCWVNFRYaSB5g/HJarTUhJA}){.uri} and intended to be updated as we get more information.

[^17]: It is conservative since we don't take into account that the source code was originally compiled into [evm]{.smallcaps} code and thus the [pvm]{.smallcaps} machine code will replicate architectural artifacts and thus is very likely to be pessimistic. As an example, all arithmetic operations in [evm]{.smallcaps} are 256-bit and 64-bit native [pvm]{.smallcaps} is being forced to honor this even if the source code only actually required 64-bit values.

[^18]: We speculate that the substantial range could possibly be caused in part by the major architectural differences between the [evm]{.smallcaps} [isa]{.smallcaps} and typical modern hardware.

[^19]: As an example, our odd-product benchmark, a very much pure-compute arithmetic task, execution takes 58s on [evm]{.smallcaps}, and 1.04s within our [pvm]{.smallcaps} prototype, including all preprocessing.

[^20]: The popular code generation backend [llvm]{.smallcaps} requires and assumes in its code generation that dynamically computed jump destinations always have a certain memory alignment. Since at present we depend on this for our tooling, we must acquiesce to its assumptions.

[^21]: Note that since specific values may belong to both sets which would need a discriminator and those that would not then we are sadly unable to introduce a function capable of serializing corresponding to the *term*'s limitation. A more sophisticated formalism than basic set-theory would be needed, capable of taking into account not simply the value but the term from which or to which it belongs in order to do this succinctly.
