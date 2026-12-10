---
title: "AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium Problem"
source: "https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209/?utm_source=tldrai"
author:
  - "[[Charlie Wood]]"
published: 2026-12-09
created: 2026-12-10
description: "A pair of dramatic breakthroughs have revived a dormant area of mathematical physics. Now the researchers scrambling to keep up are reinventing the way they work as they go."
tags:
  - "clippings"
---
![Illustration of a field with a peak and a trough with equations and diagrams in the background](https://www.quantamagazine.org/wp-content/uploads/2026/12/YangMillsAI-crKristinaArmtiage-Lede-scaled.webp)

## Introduction

Everything you see around you — every speck of matter and every glint of light — is a ripple in a quantum field. Physicists got an early glimpse into the realm of fields in the 1850s, when Michael Faraday saw the effects of one with his own eyes. He placed a magnet beneath a warm, wax-coated sheet of paper and scattered iron filings around it. The filings shifted into a pattern, shaped by the electromagnetic field that curved around the magnet. As the wax set, it recorded the shape of the field.

The following century, physicists worked out that the whole universe is made of these fields, which are quantum in nature, meaning that they are governed by probabilities. The math of quantum fields is difficult — so difficult that physicists resort to using approximations to predict what fields will do. The shortcuts work spectacularly well, but no one has ever managed to build a theory of the exact object the approximations are meant to explain. In 2000, the Clay Mathematics Institute listed the development of one such theory — to describe the field that holds the proton together — as one of seven Millennium Prize Problems.

Progress was slow until the fall of 2026, and then it got fast. In November, two groups of mathematicians, using internal models from the AI companies OpenAI and Anthropic, announced rigorous constructions of the field specified in the Millennium problem, the Yang-Mills field. Neither construction solves the full problem, but they both achieve a goal mathematicians have been working toward for decades: They guarantee that physicists have been thinking about quantum field theory in the right way.

“These are appropriate mathematical foundations for describing the world,” said [Kasia Rejzner (opens a new tab)](https://rejzner.com/), a mathematical physicist at the University of York in the U.K. “That’s what we’ve been missing.”

These works come on the heels of what many mathematicians consider an even bigger breakthrough — a complete solution for a simpler quantum field, known as the sigma model, that OpenAI released in October. The sigma model is a warm-up problem for the Yang-Mills field, so its resolution raises hopes that a complete solution to the Millennium problem may lie within reach.

“Since we have the sigma-model proof, I think most people believe \[Yang-Mills\] is something that will be done now,” said [Antti Kupiainen (opens a new tab)](https://researchportal.helsinki.fi/en/persons/antti-kupiainen/), a mathematical physicist at the University of Helsinki in Finland.

But even as researchers celebrate these unexpected advances, they are also scrambling to adapt to the changes that come with them. Throughout 2026, scientists aimed AI models at long-standing problems in mathematics, including other Millennium problems, and deluged the field with breakthroughs. As the floodwaters from that first wave reach the most mathematical regions of physics, researchers are pausing their work to interrogate the work of machines.

“The last few months have been pretty disruptive,” said [Roland Bauerschmidt (opens a new tab)](https://www.iam.uni-bonn.de/~bauerschmidt/), a mathematical physicist who studies quantum fields at the University of Bonn in Germany.

## To Observe a Quantum Field

You can imagine a quantum field as a lumpy blanket spread across space. If this imaginary blanket represents Faraday’s electromagnetic field, the flat parts are places far from any magnet, where the iron filings feel no magnetic pull. Magnets create hills in the blanket, places where the field nudges the iron filings into curves.

![Black iron filings trace out field lines curving through the space surrounding magnets.](https://www.quantamagazine.org/wp-content/uploads/2026/12/Magnetic-fields-cr.Michael-FaradayFaraday-ScienceSource-scaled.webp)

In 1851, Michael Faraday used iron filings and wax paper to reveal the shape of electromagnetic fields.

Certain hills in fields can travel. If you shake the blanket in a particular way, you can send a hill sailing across it as a wave. We see waves in the electromagnetic field as light. In fact, every particle — including electrons and other matter particles — can be described as a wave in a quantum field.

The quantum nature of a field makes our blanket stand-in impossible to fully visualize. In addition to hosting the waves that make up particles, it also hosts random ripples of all shapes and sizes, which physicists call quantum fluctuations. When you measure the height of the blanket at a point, you get a random height chosen from among the blanket’s possible shapes.

These fluctuations have a peculiar nature. They depend on how sharply you can “see” the field by measuring it. Take the “vacuum” field, one with no magnets, and no hills. With the naked eye, you might see one large region occasionally fluctuate an inch higher or an inch lower than its neighbors, but the landscape will look basically flat. Through binoculars, however, you’ll see that small patches of the field bounce up and down a few feet here and a few feet there. Scan it with a microscope, and you’ll see tall spikes shooting up and deep pits shooting down. There is no limit to how large these fluctuations can get. Look closely enough, and you’ll see an infinite number of infinitely long, infinitely thin spikes and pits.

This changing medium is the fabric from which light and matter emerges. You never know exactly what version of the field you’re going to get when you measure it, so instead you calculate statistics about the possible iterations, and therefore the possible measurements. You might calculate the odds of getting a particular height in a certain region, which will tell you how much the blanket is fluctuating there. Or you might calculate the odds that one part of the blanket spikes in unison with another part. Getting a handle on these statistics is essential for understanding our world. But dealing with the infinite spikes is just one of many mathematical challenges that make calculating these statistics extremely difficult.

“Every time you do a calculation, it’s just horrible,” said [Scott Armstrong (opens a new tab)](https://www.scottnarmstrong.com/), a mathematician at New York University’s Courant Institute.

So physicists find workarounds. In the late 1940s, Richard Feynman, Sin-Itiro Tomonaga, and Julian Schwinger devised an ingenious mathematical procedure known as renormalization, in which they used some measurements to predict others. They weren’t entirely sure why this move, which Feynman referred to as mathematical “[hocus pocus](https://www.quantamagazine.org/how-renormalization-saved-particle-physics-20200917/),” worked so well. But they didn’t need a deep conceptual foundation to win a Nobel Prize for it.

![A man wearing a black polo shirt stands in front of a green plant.](https://www.quantamagazine.org/wp-content/uploads/2026/12/ScottArmstrong_crPierre-Kitmacher.webp)

AI proofs written in the Lean programming language are impossible to read. Scott Armstrong, a mathematician at New York University’s Courant Institute, uses teams of AI agents to translate Lean into English-language “slop” that is easier to understand.

Pierre Kitmacher

In the 1970s, another trio of physicists — Kenneth Wilson, Leo Kadanoff, and Michael Fisher — figured out why renormalization worked. It amounted to taking an average. Quantum fields have ripples far finer and far sharper than any measuring device can pick up. So any measurement averages over all the pits and spikes in a certain patch of the field, where the variations mostly neutralize each other. That’s why Faraday’s wax recorded one fixed field shape.

But the neutralization isn’t perfect. A few properties of the field, such as how strongly waves can influence each other, are highly sensitive to the finest and sharpest spikes. Most others, like the odds of measuring a certain height over a certain patch size, aren’t. Feynman and colleagues had stumbled onto this fact, that they could measure a few things and use those measurements to predict many other measurements. Wilson and colleagues found that as you averaged out the spikes and pits, the averaging process told you which properties were very sensitive (and had to be measured) and which were less sensitive (and could be predicted). This discovery was also deemed worthy of a Nobel Prize, which was awarded to Wilson in 1982.

But physicists never fully proved that renormalization works. That is, they never proved mathematically that all those infinite spikes would average out to fixed and finite statistics. The physicists, who had their finite experimental measurements to reassure them, were OK with this. The mathematicians were not.

## A Two-Step Solution

In the 1980s, a mathematician at Harvard University named Tadeusz Balaban dedicated himself to proving that Wilson’s averaging worked for real quantum fields. Mathematicians had proved that it worked for some types of fields: fields in lower dimensions and “free” fields, in which one ripple can’t influence another. But no one had built a field of the type that makes up our world, an “interacting” field that fills three dimensions and changes in time. Balaban skipped over the remaining warm-up problems and went straight for the field responsible for the force that glues particles together in the atomic nucleus, called the Yang-Mills field.

Balaban set out to “construct” the Yang-Mills field — to prove that certain statistical measurements yield one specific value, despite the presence of infinite spikes. He followed the renormalization path Wilson had laid out, which has two main steps.

Step one: Take a small patch of the blanket and divide it into microscopic Lego bricks too small to see. This move turns the infinite spikes into finite spikes by temporarily giving space (and time) a minimum physical resolution. Calculate measurement statistics by grouping the microscopic bricks and averaging their heights together. These statistics will be finite, because they are based on a collection of surfaces where the height of every brick is finite.

Then comes the crucial move. Replace your microscopic bricks with smaller ones, letting them pick up finer and sharper spikes that the previous bricks ignored. Then replace those bricks with even smaller ones, bringing in even finer, even sharper spikes. These new spikes will shift the statistical measurements.

In certain cases, this shifting can slow down. Eventually, when the bricks become so small that they literally vanish, the shifting can stop. Many statistics — such as how much the average height across a certain region fluctuates — should settle into unique values. If you can prove that this happens, you’ve proved that the continuous field with its infinite spikes exists. And you’ve guaranteed that you understand how even the finest spikes affect your field.

Step two: Now that the bricks have vanished, you have a continuous field, but only a small patch of one. Real fields can fill the whole universe. So you need to take your patch and make it bigger and bigger, showing again that statistical measurements approach fixed numbers as you go. Success here will establish that you can handle the field over long distances.

The hardest part of the problem is doing both steps one and two at the same time, mastering fluctuations over distances short and long.

Then, once you’ve constructed a field, study it. One of the first things you’ll want to know is what kind of waves can travel through it. Is it a field like the photon field, in which waves can have any energy? Particles in such fields are massless. Or does forming a wave in your field require a minimum energy, which implies that forming a particle in the field requires a minimum mass? If such a minimum exists, physicists say that the field has a “mass gap.”

The challenge is that constructing the Yang-Mills field and proving that it has a mass gap is extraordinarily difficult. Even just step one can get pretty hard, depending on what kind of field you’re averaging. For a field like the blanket, you’re averaging heights. Heights are numbers that form a line from small to large, so you can just take the midpoint between two numbers on the line. But the elements of the Yang-Mills field are more abstract than heights. They’re more like rotations, which form not a line but a round shape analogous to a sphere. On a sphere, careless averaging can easily take you into the interior of the shape. And if you’re looking for the point halfway between Beijing and Barcelona, you want a town in Russia, not a point hundreds of miles underground.

One of Balaban’s insights was to come up with a sensible way of averaging the rotations of the Yang-Mills field. Eight years and hundreds of pages of dense, unreadable mathematics later, he nearly completed step one: He was able to prove that as the Lego bricks vanished, one statistical measurement always stayed finite. But he couldn’t quite guarantee that it was marching toward a unique value.

After that, the project stalled. Balaban moved on to other things.

In the past decade, a handful of mathematicians including [Wojciech Dybalski (opens a new tab)](https://wdybalski.faculty.wmi.amu.edu.pl/) of Adam Mickiewicz University in Poland and, independently, [Jonathan Dimock (opens a new tab)](https://www.buffalo.edu/cas/math/people/emeriti/dimock.html) of the University at Buffalo have revived Balaban’s program. They’ve spent years patiently deciphering Balaban’s techniques, applying them to fields simpler than Yang-Mills to see how they work, and writing up their findings in an accessible form.

![A man sitting in front of a bookshelf holds an open book in his hands.](https://www.quantamagazine.org/wp-content/uploads/2026/12/Wojciech-Dybalski_crJasminDybalska_dybalski-photo-book.webp)

Wojciech Dybalski spent years deciphering a famous partial construction of a quantum field theory by Tadeusz Balaban. Now he’s using AI to extend Balaban’s work.

Jasmin Dybalska/Dybalski Photo Book

Their work caught the attention of other researchers, like [Ethan Sussman (opens a new tab)](https://ethanwsussman.github.io/) at Northwestern University. Sussman had planned to become a physicist until his senior year of college, when he took a class on the quantum behavior of fields. He felt scandalized at the way physicists brandished quantum fields without having constructed them, so he went into math instead.

Like Dybalski, Dimock, and others, Sussman came to believe that Balaban’s math held the secret to solving Yang-Mills. “He at least had a giant chunk of the ideas, maybe all the key ones,” Sussman said. But checking, much less building on, Balaban’s corpus of work would take a monumental effort far beyond the capacity of the handful of people interested in the problem.

The researchers would need more mathematical firepower to find out how far Balaban’s ideas could go.

## The Arrival of AI

That firepower arrived, abruptly, in 2026. In the spring and summer, AI models solved [several math problems](https://www.quantamagazine.org/why-the-legendary-erdos-problems-are-falling-to-ai-20260803/) of moderate importance. In the fall, they started to come for the Millennium problems as well.

The Millennium problems were established by the Clay Mathematics Institute at the turn of the century. The institute’s advisory board highlighted seven problems it considered to be among the hardest and most important in math, and they put a million-dollar bounty on each.

Before 2026, only one had been solved (in 2003, by Grigori Perelman, who declined the prize money). Then, on September 8, OpenAI announced that one of its AI models had [solved the Navier-Stokes Millennium problem](https://www.quantamagazine.org/ai-has-solved-one-of-maths-1-million-millennium-prize-problems-20260908/), which involved showing that the equations capturing flowing fluids could fail in certain highly contrived circumstances.

OpenAI narrowly beat a duo of mathematicians — Tristan Buckmaster of NYU and Levent Alpöge of Anthropic — who had been closing in on a solution using another AI model, Anthropic’s Claude. Two months later Alpöge struck back, [posting a solution to a second Millennium problem](https://www.quantamagazine.org/update/169564/): the Riemann hypothesis, which relates to patterns in prime numbers.

![A man wearing a grey sweater stands by the water with an evening cityscape behind him.](https://www.quantamagazine.org/wp-content/uploads/2026/12/Ethan-Sussman_crHengameh-Bagherian.webp)

Ethan Sussman suspected that AI would be able to construct the field that holds protons together. He has achieved one such construction.

Hengameh Bagherian

For months, Sussman had suspected that AI would be the perfect tool for the tedious task of extending Balaban’s already lengthy body of work. Based on Balaban, Dybalski, and Dimock’s work, Sussman estimated that a construction of the Yang-Mills field might require 1,000 pages, a preposterous length. (For comparison, the celebrated proof of Fermat’s Last Theorem ran to about 130 pages and took the mathematician Andrew Wiles more than seven years to complete.)

Then, on August 23, Sussman saw Alpöge [post on social media (opens a new tab)](https://x.com/__alpoge__/status/2091639597193368014) a [nearly 100-page mathematical proof](https://www.quantamagazine.org/update/166811/), largely composed by Claude. Suddenly, with AI, producing 1,000 pages didn’t seem so preposterous.

Sussman contacted Alpöge and suggested that Claude might help finish what Balaban started. The two researchers started to collaborate. Alpöge fed Balaban’s work, along with the modern rewritings of it, into the AI model and asked the machine to keep going. “Balaban had given us the skeleton of the argument, and it was just a matter of having the technical finesse to actually carry it out,” Sussman said.

Claude produced a 1,000-page outline. Sussman and Alpöge set to work having the AI fill in the gaps. Once they had a full proof, they planned to have Claude translate it into Lean, a programming language that can essentially certify whether a proof is right.

But on October 26, before they could finish, OpenAI announced [in a blog post (opens a new tab)](https://openai.com/index/building-scientific-understanding-with-academic-communities/) that one of their models had constructed Yang-Mills theory. The company had tried all of the Millennium Problems, and this construction came out as a partial result.

Instead of releasing the work publicly, OpenAI handed it over to an independent committee of senior physicists to “shepherd” the result — a move that angered many mathematicians. They did not need shepherds, Armstrong [wrote (opens a new tab)](https://x.com/scottnarmstrong/status/2114853071226347775?s=20) that day on social media. A spokesperson for OpenAI said that the company is experimenting with different strategies for releasing results they obtain while testing the abilities of their models. The same blog post contained other results that they posted openly.

For two weeks, mathematicians speculated about how far OpenAI might have gotten. “Six years ago, my main worry was that I will never see a solution during my lifetime,” Dybalski told me on November 9, amid swirling rumors. “Now everybody is saying maybe a solution will come tomorrow.”

On November 10, the shepherds [posted (opens a new tab)](https://github.com/yang-mills-group/YM) the Lean code for the OpenAI proof on GitHub, along with a summary detailing what the proof proved. Sussman felt disappointed but vindicated. He’d been telling people for months that one of the AI labs would have Yang-Mills by the end of the year.

## De-Slopification

Mathematicians immediately dug into the release of the OpenAI code. In the English-language summary of the proof, the shepherds confirmed that, roughly speaking, the statistical measurements of the Yang-Mills field do approach unique values as the Lego bricks vanish. Dybalski called this progress on step one “quite substantial.” [John Imbrie (opens a new tab)](https://math.virginia.edu/people/ji2k/), a mathematician who worked with Balaban at Harvard, called it a “huge accomplishment.” (The shepherds did not respond to requests for comment.)

OpenAI also made some progress on step two, letting the field stretch over long distances. They managed to show that statistical measurements would always stay within some range, but not necessarily that they would settle down to unique values. Mathematicians were less impressed with this aspect of the construction. “It’s a bit of a cop-out,” Imbrie said. Kupiainen called it a “soft” method, because it doesn’t really tell you what the field is doing over long distances.

The proof made no progress on the mass gap. Proving the mass gap will likely require a deeper understanding of the field over long distances, which mathematicians suspect will be much harder than understanding the field over short ones.

Because the shepherds originally released only the Lean code, which runs to over 1 million lines, mathematicians raced to translate it into English, also using AI. Armstrong set teams of dozens of agents on the code. Within a few days, he had an English-language “slop” proof running to 287 pages on [his own GitHub page (opens a new tab)](https://github.com/scottnarmstrong/yang-mills-informalization).

[Martin Hairer](https://www.quantamagazine.org/in-noisy-equations-one-who-heard-music-20140812/), a mathematician and Fields medalist with expertise in quantum field theory, [started a project (opens a new tab)](https://github.com/hairer/humanise-yang-mills) to further “humanize” Armstrong’s slop proof with both human and AI input. And Dybalski, Rejzner, and colleagues [launched a collaboration (opens a new tab)](https://github.com/Mathematical-QFT/YM-UV-Regularity) that aims to use publicly available AI models to come up with a proof independent of the big AI labs.

Sussman and Alpöge continued to work on their proof, which swelled to 1,400 pages. They posted this slop proof on November 9 and added a Lean version certifying its correctness on November 20. Like OpenAI’s proof, their proof constructs a unique Yang-Mills field over short distances but does not show whether it is unique over long distances.

On November 25, the shepherds [released (opens a new tab)](https://www.kitp.ucsb.edu/sites/default/files/4th-Statement-About-Quantum-YangMills-Theory_Nov-25.pdf) OpenAI’s slop proof. Now mathematicians are swimming in pages and pages of inscrutable mathematics that must contain answers to at least some of their questions — a situation rather like the one they found themselves in following Balaban’s work. “The Balaban stuff is really hard to read,” Hairer said. “That’s basically why the program petered out in the ’80s, because nobody was willing to make the investment.”

This time, mathematicians are going all in. In part, it’s because they have AI to help them disentangle the inscrutable math. And in part, it’s because OpenAI has completely solved another, simpler quantum field theory, one that may serve as a guiding example.

## A Complete Proof

Since October, many of the world’s top quantum field theory experts have been furiously decoding a proof of a mass gap in a simple theory analogous to Yang-Mills. It’s called the sigma model.

The “sigma model is the one to understand,” Bauerschmidt said.

![A man with curly hair leans against a glass window.](https://www.quantamagazine.org/wp-content/uploads/2026/12/Roland-Bauerschmidt_crUniversitat-Bonn_Bernadett-Yehdou.webp)

Roland Bauerschmidt has organized a group of researchers to try to understand recent AI constructions of famous quantum field theories.

Universität Bonn/Bernadett Yehdou

The sigma-model proof is a gem buried in a landslide of [more than 350 major mathematical results](https://www.quantamagazine.org/update/167703/) OpenAI released on October 6 — a seismic event in the history of math. Bauerschmidt happened to wake up at 2 a.m. and saw the news on his phone. He immediately started reading the AI-written summaries of the problems that had been solved.

“Of course, I did not get any further sleep that night,” he said.

As one leader of a recently founded [collaboration (opens a new tab)](https://probabilistic-qft.org/collaborators/) dedicated to defining quantum field theories, Bauerschmidt immediately knew he would tackle the sigma model first.

Within days of the announcement, he launched an [open group (opens a new tab)](https://github.com/bauerscr/nlsm) for researchers interested in sorting through the 250-page slop proof. Dozens joined. The academics began studying chunks of the proof, with the help of their preferred AI models. “You definitely have to use agents to decode what’s written,” Bauerschmidt said.

Over the following month, the group tried to understand what their agents were telling them about the sigma-model proof. But AI communicates with atrocious mathematical prose. In an online chat the group uses to organize their activity, Bauerschmidt posted a screenshot of an AI-composed fragment of text containing the phrase “If B<sub>cream</sub> is the Cream’s original attainment price …” Another mathematician responded, “Is this real or satire?”

Every Monday the collaboration, which includes postdocs and other early-career mathematicians struggling to find their place in the AI world, meets on Zoom to discuss what they’ve learned. So far, they have a high-level sense of how the proof works: It makes use of the fact that rotations in more than two dimensions are fundamentally different from rotations in two dimensions (switching the order of two rotations can [change the outcome](https://www.quantamagazine.org/the-strange-numbers-that-birthed-modern-algebra-20180906/) in 3D, for instance, but not in 2D).

Some aspects of the sigma-model proof may advance understanding of the Yang-Mills field. But understanding the proof in detail, Bauerschmidt estimates, will take months.

## Changing Tactics

The new advances have several consequences.

First, they immediately certify that Wilson’s renormalization works, giving researchers an unimpeachable license to calculate. [Shu-Heng Shao (opens a new tab)](https://physics.mit.edu/faculty/shu-heng-shao/), a physicist at the Massachusetts Institute of Technology, likened the situation to safely living in a building for 70 years, and only then learning that its foundation is solid and there is no danger of collapse. “It’s definitely reassuring,” he said.

To mathematicians, that relief is more palpable. Previously, researchers in 3D quantum field theory had no realistic models to work with, Sussman said. “Now, we are in the more comfortable state of having models whose properties are only partially understood.”

Second, in the medium term the advances may teach researchers new facts about quantum fields. A few mathematicians had questioned, for instance, whether the sigma model definitely has a mass gap. Now they know it does. Perhaps AI can teach mathematicians and physicists new ways of determining the properties of other quantum fields. “I think AI will help us understand the landscape of quantum field theory much better,” Shao said.

Finally, some researchers hope that these early results might someday become part of a whole new branch of mathematics — a general calculus for all quantum fields, not just Yang-Mills and the sigma model. “I’m sure there is a big picture here,” Bauerschmidt said. “These results are really only scratching the surface.”

Many involved expect that AI will continue to disrupt the fabric of their field.

Already, mathematicians are reorganizing in real time. Instead of working individually or in small groups, they’re forming bigger collaborations. “My vision is that mathematics will become more like open-source software, where ideas can be released publicly right away and then digested as a community,” Bauerschmidt said.

The day-to-day work has also changed. Instead of trying to spark new ideas with pencil and paper, mathematicians are working together, using AI, to pick apart work done by other AI models, a practice Kupiainen likens to “mining.”

All that mathematicians and physicists can say for sure is that a new era has begun. [Nathan Seiberg (opens a new tab)](https://www.ias.edu/scholars/seiberg), a physicist at the Institute for Advanced Study in Princeton, New Jersey, recalls being in school for the introduction of calculators, and later computers. Those were big changes, he said, but this shift feels much bigger.

“I don’t know what to make of it,” he told me. “I will make one prediction. You and I can talk in half a year, and the conversation will be completely different.”