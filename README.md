![CodeToTheCore banner](docs/banner.png)

# Cornell Robertson (Cortel) · Traffikin Records

Producer, audio engineer and builder. I make music under Traffikin Records, and I build the tools I make it with.

## What I've built (2026)

**Traffikin DAW**: a digital audio workstation in C++20 / JUCE (about 12,600 lines, 139 automated engine tests).
Recording, editing, mixing with VST3 plug-ins, MIDI and a 64-pad beat machine, tempo maps, loudness-checked export, and
**AI ASSIST**: plain-words requests (or Claude) that split stems (Demucs), gain stage, master for streaming, make a vocal sit
(sets EQ + compression from measurement), sort takes by voice fingerprint, and write out lyrics offline, explaining every move.

**35 audio plug-ins** (VST3 + Standalone, about 15,800 lines of C++): EQs, dynamics, delays, reverbs (FDN, plate and spring
models), synths, samplers, metering and teaching tools; all pass pluginval at strictness 5. Plus **13 Go command-line tools**.

**CORE RIDER**: an Unreal Engine 5.8 game about NYC e-bike delivery riders on real streets (OpenStreetMap + real elevation):
20 levels from real rides (the Brooklyn, Manhattan and Queensboro bridges, the door zone, right hooks), traffic with 377 working
lights, automated regression tests that play every level on autopilot. About 6,100 lines of game C++ and 10,900 lines of Python
tools (map building, Blender, level export).

**Fresh CoreTrenz**: a streetwear store platform (Node/Express, PostgreSQL, React): checkout, roles and 2-step login, shipping
labels, partner brands, a closet and fit journal, a buying log with receipts, creator codes, and an offline pop-up shop mode
(about 15,600 lines; 101 API tests; CI with tests, lint and secret scanning).

**Traffikin Academy 2026**: a 13-course, 140-lesson audio-engineering program written for 2026, taught with my own DAW and plug-ins.

## Tools
C++ (JUCE, Unreal) · Go · Python · JavaScript (React, Node) · PostgreSQL · Blender · Git / GitHub Actions · built with AI pair-programming (Claude Code): the product, design, testing and direction are mine.
