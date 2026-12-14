---
title: When Fast Paxos Meets Erasure Coding and Secret Sharing
date: 2026-12-14 04:00:00 -0800
categories: [Consensus, Fast Paxos]
math: true
tags: [consensus, erasure-coding, secret-sharing]     # TAG names should always be lowercase
---

Imagine you have five servers and want them to agree on a value $X$. With Paxos, you normally send a copy of $X$ to each server. But what if you split $X$ into five pieces instead, so that no server stores the whole value?

There are good reasons to do this. Erasure coding can save storage space and network bandwidth. Secret sharing can keep data private from individual servers. In our 2023 paper on Oblivious Paxos (OPaxos), we explored the second idea. Along the way, we ran into a particularly interesting question: can we still use Fast Paxos when servers only store pieces of a value?

## What if we replicate pieces instead of copies?

Say we split $X$ into five fragments, $X_1$ through $X_5$, and need any two to recover $X$. We call two the reconstruction threshold, or $t$. With ordinary replication, $t = 1$: any single copy is enough. With erasure coding, each fragment can be smaller than the original value. With Shamir secret sharing, fewer than $t$ shares tell us nothing about the value. Both approaches need multiple matching fragments to recover $X$.

![Full replication versus threshold-based fragment replication.](/assets/img/fast-opaxos-fragments.png)
_Figure 1. One copy is enough with full replication; here, two matching fragments are needed instead._

Splitting up the data is easy enough. The tricky part is making sure we can still put the right pieces back together when servers fail or leaders change.

## One overlapping server is no longer enough

Let's start with ordinary Paxos. When a new leader takes over, it asks a group of acceptors (the prepare quorum, $Q_1$) what they have accepted. This group must overlap with any group that could have chosen a value (the decision quorum, $Q_2$). With full copies, one common acceptor is enough. But if that acceptor stores just one fragment, the new leader might know something was accepted without being able to recover it.

![Two majorities of five acceptors can overlap in only one member, insufficient for t = 2.](/assets/img/fast-opaxos-overlap.png)
_Figure 2. Two groups of three out of five servers may share only one server. We need two._

The fix is to require at least $t$ common acceptors: $\lvert Q_1 \cap Q_2 \rvert \geq t$. For five servers and $t = 2$, we could use four servers for prepare and three for a classic decision. Now at least two servers must overlap. The cost? A prepare requires more servers to be available.

## Which pieces belong together?

Getting enough fragments is only half the problem. We also need to know which ones fit together. For example, sharing the same secret twice with Shamir secret sharing can give us two different sets of shares. Mixing them will not reliably recover the secret.

![The original identifier groups compatible fragments even when accepted ballots differ.](/assets/img/fast-opaxos-original-ballot.png)
_Figure 3. X₁ and X₂ belong to the same encoding, even though they were accepted in different ballots._

In OPaxos, we tag each fragment with an original ballot, which identifies the encoding it came from. That tag stays the same when a leader reproposes the value. In Figure 3, $X_2$ was accepted in ballot 10, and $X_1$ in ballot 8. Both came from the same original encoding, so they fit together. $Y_3$ does not, even though it was accepted more recently than $X_1$. During recovery, the leader looks at the highest accepted ballot and uses its original identifiers to find matching fragments, including those from older ballots. It then regenerates missing pieces of the same encoding rather than creating a new set of shares.

## Now things get interesting: Fast Paxos

In Multi-Paxos, clients normally send requests to a leader, who forwards them to the acceptors. Fast Paxos cuts out that forwarding step. Once the coordinator has prepared a fast round, clients can send proposals directly to acceptors. That saves a network hop, but introduces a new problem: two clients can race to fill the same log slot.

Fast-OPaxos works similarly, except that each client sends a different fragment to each acceptor. All fragments from one proposal carry the same original identifier. Each acceptor takes at most one proposal per fast round. If a fast quorum ($Q_f$) accepts fragments from the same proposal in that round, the coordinator can decide and notify the client.

![Fast-OPaxos bypasses the initial client-to-leader hop after fast-round preparation.](/assets/img/fast-opaxos-fast-round.png)
_Figure 4. In a prepared fast round, clients can send fragments straight to the acceptors._

## What if two clients collide?

Suppose we have seven acceptors. We need two matching fragments to reconstruct a value and five acceptances to choose it in a fast round. Two clients propose $X$ and $Y$ at the same time. Later, the recovering coordinator hears back from five acceptors: three accepted fragments of $X$, and two accepted fragments of $Y$ in the same fast round. The last two servers have not responded.

![Both candidates are recoverable; only X could have acquired five votes.](/assets/img/fast-opaxos-collision.png)
_Figure 5. We can recover both X and Y, but only X might already have been chosen._

Which value should the coordinator pick? Both have enough fragments to be reconstructed. But $X$ might have received two more votes from the missing servers, bringing its total to five. $Y$ could have received at most four. So we must preserve $X$. We don't know whether $X$ was actually chosen; we only know that it might have been. That is enough. Picking $Y$ simply because we can reconstruct it could break consensus.

## Two kinds of quorum overlap

This is the key idea. We need quorum overlap for two different reasons. First, the prepare quorum must share at least $t$ acceptors with every classic or fast decision quorum, so a chosen value can be recovered. Second, the prepare quorum must share at least one acceptor with the intersection of any two fast quorums. Otherwise, two different proposals could both look like possible decisions.

![Pairwise overlap protects fragment availability; triple overlap rules out conflicting possible decisions.](/assets/img/fast-opaxos-quorums.png)
_Figure 6. Pairwise overlap helps us recover a value. Triple overlap helps us decide which value to preserve._

Here is the neat part: that triple overlap does not have to grow with $t$. A single common acceptor is enough to rule out conflicting possible decisions, because it cannot accept both proposals in the same fast round. The pairwise overlaps supply the fragments we need.

If there are $n$ acceptors and all quorums of the specified sizes are allowed, the three rules become simple inequalities ($q_1$ is the prepare size, $q_2$ the classic size, and $q_f$ the fast size):

$$
q_1 + q_2 \geq n + t, \qquad q_1 + q_f \geq n + t, \qquad q_1 + 2q_f > 2n
$$

In our seven-server example, all three quorum sizes can be five. The full recovery algorithm has a few more details. After checking the highest accepted ballot, it preserves a sole reconstructable candidate, or a uniquely majority-supported reconstructable candidate if there are several. If neither exists, the protocol can start with a fresh proposal. See Appendices D and E of our technical report for the algorithm and proof.

## Beyond secret sharing

We originally designed Fast-OPaxos for privacy, but the underlying problem is not specific to secret sharing. Erasure coding faces the same challenge when consensus itself operates on fragments. Other designs can separate consensus on metadata from storage of the fragments; that is a different way of approaching the problem.

The takeaway: agreeing on a value and having enough information to recover it are two different things. Full replication makes them look like the same thing. Fast Paxos over fragments makes the difference clear.

**Further reading:** F. I. Kurnia and A. Venkataramani, _Oblivious Paxos: Privacy-Preserving Consensus Over Secret-Shares_ (SoCC 2023).
[Extended report](https://fadhil.id/papers/opaxos-techreport.pdf) · [Project page](https://opaxos.github.io/) · [Fast Paxos primer]({{ site.baseurl }}/posts/fast-paxos/)
