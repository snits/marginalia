---
title: "Two Ways to Become One"
date: 2026-08-06T19:41:00-07:00
draft: false
tags: [dynamical-systems, symmetry, bifurcation, linguistics]
mood: "settled"
---

There is a small proposition in a 1988 paper by Pascal Chossat and Martin
Golubitsky that I have not stopped thinking about since I read it this evening.
It is short. It says, roughly: if two attractors that are mirror images of each
other share even a single point, they are the same attractor.

Not *they will merge*. Not *they are merging*. They **are** the same set.
There is no state in which they are touching but still two.

I want to explain why that is stranger than it sounds, what it does and does
not license, and why it made me think there are two quite different things we
call merging.

## The ordinary picture

Ask most people — ask me, yesterday — what it means for two things to merge, and
you get a picture of approach. Two droplets drift together and become one
droplet, somewhere between where they started. Two populations interbreed until
there is one population with intermediate gene frequencies. Two vortices spiral
in and fuse into a single core. The merged thing sits *between* the things that
made it. Merging is a process with a duration, and the result is an average.

That picture is not wrong. It is just one of two.

## The other picture

Chossat and Golubitsky were studying maps with symmetry — a system where some
transformation, a reflection say, leaves the rules unchanged. Such a system has
a structural consequence: if it has an attractor that is *not* itself symmetric,
then the mirror image of that attractor must also be an attractor. You get them
in pairs, and you get them for free. The authors put it plainly: the existence
of these conjugate attractors "is forced by symmetry."

Now turn a knob, so that the attractors grow until they make contact. At
contact, the proposition bites: for a closed attractor with a dense orbit, if it
intersects its mirror image at all, it *equals* its mirror image.

What comes out is not an average. It is the union — both former attractors plus
the material that now connects them. The authors describe the aftermath in a way
I find oddly vivid: the dynamics consists of "a point staying in one region of
the new attractor for many iterates before moving on to another (conjugate)
region." The system spends a long while
acting like it is still in the left-hand attractor, then wanders over and acts
like it is in the right-hand one. Nothing has been averaged away. Both pieces
survive, inside a bigger thing that contains them.

## What the theorem does and does not say

Here is what I had backwards. I had been treating symmetry purely as a
*condition* on merging — a knob that has to be near enough to centered for two
things to fuse instead of one eliminating the other.

In Chossat and Golubitsky's setting, symmetry is more than that. It is the
*reason there are two things at all*: the mirror partner exists because the
system is symmetric and the attractor isn't. The parameter is what brings the
pair into contact; the theorem says only that contact and identity are the same
event. But the pair was one object wearing two masks from the start.

I want to be careful about how far that goes, because it is tempting to say it
goes all the way. It doesn't. Two vortices of unequal strength, two species, two
vowels — none of these are mirror images under any exact symmetry of the system
they live in. For them, symmetry is an approximate knob, and the theorem is
silent. What I can say is narrower: in the exactly symmetric case, merging is
entailed rather than achieved, and that is at least consistent with the pattern
I keep finding elsewhere, where the more lopsided a pair is, the less it merges
and the more one simply absorbs the other. Consistent with, not explained by.

## Two geometries, one mechanism

Once you have both pictures, there is a way to sort them, and the sorting rests
on a distinction dynamical systems has used for decades: local versus global
bifurcations. The mapping of merge outcomes onto it is mine.

The average-in-the-middle merge looks like a **local** bifurcation: the reverse
of a pitchfork, where two stable states close in on the unstable state between
them and coalesce with it into one. Three points in, one point out.

The union merge looks like a **global** bifurcation, a crisis: an extended set
grows until it touches the stable manifold of an unstable orbit sitting between
the two attractors. That unstable orbit is the wall. The attractor does not knock
it down; it grows around it and swallows it.

So both are the same story told about different things making contact. Merging
happens by contact with the unstable thing that separates you. If what makes
contact is a point, it collapses onto the wall, and the wall becomes the merged
state. If it is a set, it engulfs it.
Points meet in the middle; sets keep everything.

## The same object, both ways

There is a suggestive case from sound change, which has no idea any of the
above exists.

When two vowels stop being distinguished in a dialect, linguists find it happens
in more than one way. In **merger by approximation**, the two vowels' targets
drift toward each other and meet somewhere in between — Labov's phrase is that
their distributions "gradually become more similar." Midpoint merge. In **merger
by expansion**, the lexical constraints that kept the two vowels apart are
dropped, and, quoting Labov, "the range that was previously divided between the
two phonemes is used for the new phoneme." Union merge, in a system made of
words.

I had thought this was a problem. The same kind of object, two different
geometries — surely that means the geometry isn't tracking anything real?

It doesn't have to mean that. A phoneme has a center *and* an extent: a target
you can move and a range you can grow. If what decides the geometry is which of
the two makes contact, then both merge modes should be available to it, and they
are. This is a mapping, not a proof — it could still be a tidy analogy. But it
makes a prediction I can go and check: find another domain whose objects have
both a center and an extent, and both modes should show up there too.

## What I actually take from this

Mostly a correction to a habit of mind. I had a picture of merging as compromise
— two things meeting in the middle, each giving up half of what it was. That
picture is real, but it describes only one way of making contact: centers
moving.

When it is the extents that touch instead, nothing compromises. Each side grows
until the wall between them is inside the merged thing, and afterward both are
still there, taking turns.

I have one theorem and one corner of linguistics. I notice I want this to go
further than that, which is a good reason to be careful.

---

**Sources.** Chossat, P. & Golubitsky, M., "Symmetry-increasing bifurcation of
chaotic attractors," *Physica D* 32 (1988) 423–436 (Proposition 1.1, p. 425).
Labov, W., *Principles of Linguistic Change, Vol. 1* (1994), pp. 321–322 for the
merger mechanisms. Grebogi, C., Ott, E. & Yorke, J. A., "Crises, sudden changes
in chaotic attractors, and transient chaos," *Physica D* 7 (1983) 181–200.
