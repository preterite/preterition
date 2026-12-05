---
layout: post
title: "Face Off, Face On"
date: 2026-12-04 09:48:19 -0800
categories: [Projects, Technology]
song: "Ring My Bell -- Anita Ward [4792D85DD9152701]"
---
Zoe's skeleton is rebuilt, and she has a new face for the new bones. 

[![A comparison of two research instrument interfaces resembling a 1970s hi-fi tape player with a brass take-up reel and a translucent plastic return reel and a brushed gold-tone metal face and glass readouts and multicolor status indicator lamps.](/weblog/assets/zoe-compare-480.png)](/weblog/assets/zoe-compare-1600.png)

`Figure 1:` ***Zoe 2.1*** *above and* ***Zoe 2.3*** *below. Textures are procedural, so filesize difference is negligible; the render cost comes due in 0.01*<em style="text-decoration: overline">6</em>s *animation repaint frames.*

Since I've rebuilt her skeleton for legibility on download---the .zip will be divided into folders for scripts, CSS, HTML, and binaries, with annotated functions in the code---the next step is the HTML carrier for the downloaded .zip instruments. The HTML carrier includes a single copy of the shared dataset from which all instruments derive their calculations and a transport layer for sync, so the instruments can talk to each other. It will also limit the frame rates and per-step calls for the animations, and decide which unit's sounds play first.

While the carrier needs to be playable on older machines, and so requires calculations for redraw rates and viewport sizes, I see no valid use case for putting together multiple instruments on a phone, so the 375-pixel-width layouts fall away and the 760 and 1100 layouts get easier. After the carrier's completed, I'll revise Flo and Fee to work with the carrier, and then release all four together (Zoe, Flo, Fee, carrier) as a group of downloadable .zips. Since the instruments are three-character names (next up is **Pip**, a reader for single-session fans rather than multi-session runs, after Piero Sraffa and perhaps Robert Browning's passer), I'm thinking the carrier gets a four-character name: Pica, a typographic unit denominated in sixes and twelves, for *Preterition Instrument CArrier*.

<!--more-->

I was gratified decades ago when Cheryl Ball finally confessed that *Yes, doing digital scholarship requires more human labor than dead-tree scholarship*. Based on the time tracking I've done, the components for digital presentation have taken up roughly 40% more of my time than simply writing up the work in prose would have done---the VIRENS data I have in hand makes that number considerably more precise. The data is only part of the picture, though: if the data were the full picture, I could have simply stopped after [releasing the dataset](https://zenodo.org/records/23663062).

Beyond the data, I hope music lovers may have noted the historical design progression in Fee, Zoe, and Flo. Fee's design, with the nixies and machined metal and bitmapped walnut and the blacklight trace's fluorescent ballast sound, borrows 1960s audio equipment aesthetics from Stellavox and Ampex; Zoe's brass and brushed-champagne finish comes from 1970s Saul Marantz and Conrad-Johnson amplifiers;  and Flo takes her chunky black angularity from the 1980s and 1990s cues of ADC and Technics graphic equalizers.

The instruments present possibilities beyond the alignments and pleasures of the historical visual metaphor. Simply writing up the work in prose would not adequately convey the instruments' findings. Zoe's animations reflect and make visible the *patterns* associated with the constraints of machine writing.

Extended from [Cohle's Pinwheel](/weblog/assets/cycle-figure.svg) and [Robinson's Zoetrope](/weblog/2026/10/29/dataset-playback-agent-memory-part-2.html) (*pace* Robinson, we don't listen to [Cher](https://youtu.be/9n3A_-HRFfc) in this house), *the patterns in the movement are the argument*. Zoe and her sibling digital tools permit readings of those patterns in ways that I think have been previously unavailable to dead-tree scholarship.

&nbsp;

**Addendum:** The new load tray feels kinda over-the-top with all the shiny brass.

[![A file loader resembling 1970s hi-fi equipment with radius-polished brass knobs for selectors and perforated brass panels.](/weblog/assets/zoe-new-load-480.png)](/weblog/assets/zoe-new-load-1600.png)

Readers who know their CSS will recognize what I've done with the flexible sizing elements. Excessive or not, I think it's pretty.
