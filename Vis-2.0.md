## Introduction
#### Purpose
This iSENSE visualization is an integral part of the project - arguably the foundation of the site itself. However, of the course of its development, the vis system has been altered by several intelligent minds - each with his/her own vision. These visions have left us with several fragmentations of what started out as clever ideas and have since become quirks forgotten by time - only to be uncovered with a fresh bug report. As bugs are squashed, new patches are place on top of these. Rarely, however, do the quirks actually get rewritten cleanly.

In this document, I will set forth my own vision for the iSENSE visualization system. It is my hope that I can offer both stylistic and structural guidance for future developers to build upon - ideally reducing the number of quirks and improving the long term stability of the system itself.

The pillars of the updated vis system include:
- Flexibility
- Elegance
- Stability
- Consistency
- Sustainability

## Goals
#### Making Vis Pretty
###### User Interface
###### Internal Style Guide
#### Features

#### Sustainability
It is my hope that we can use this reduction in the size of the vis code as an opportunity to write automated tests to reduce the burden on our development team, and to increase our commit confidence. Ideally this will **not** be a replacement for our manual testing and release protocol, but rather a supplemental system designed to notify developers as they are working on patches the kinds of hot-spots of breakage they should focus their development around. Finally, this will be a large step towards making it possible for the whole development team to subscribed to the test driven development model. Right now, the vis and user interface teams are limited in their ability to do so, but the overall goal is that some day, each patch will address at least one issue and will not be accepted without a test for each issue (or whatever the logical breakdown of what needs to be tested happens to be).

## Conclusions