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
#### Flexibility
Vis 2.0 will contain several new and exciting features to enhance the iSENSE experience. It is our goal to provide users with a flexible tool set to suit their needs. As these needs are many and diverse, it is beneficial to approach these a generally as possible. Some of tools that are targeted for Vis 2.0 include the following:
####### Grouping Overhaul
Beyond just updating the user interface for the Grouping tools, groups will now support additional configurations. Some of these include - numbers as grouping fields, enumerated text-fields, and multi-level (sub)grouping.

####### Data Clipping (Dynamic Selection)
The ability to reduce a data set to a selection of point in a visualization, and to carry that selection into another visualization. This will further improve the users ability to visualize the data he/she wants.

####### Single Click Statistical Analysis (Regression Update)
We're aiming to launch an advanced regression tool that will attempt to best fit you data with the click of a button. Along with redoing the regression tools, this should simplify the user experience for statiscal analysis tools.

#### Elegance


#### Consistency
###### Identical Vis Pages
###### Internal Style Guide


#### Sustainability
It is my hope that we can use this reduction in the size of the vis code as an opportunity to write automated tests to reduce the burden on our development team, and to increase our commit confidence. Ideally this will **not** be a replacement for our manual testing and release protocol, but rather a supplemental system designed to notify developers as they are working on patches the kinds of hot-spots of breakage they should focus their development around. Finally, this will be a large step towards making it possible for the whole development team to subscribed to the test driven development model. Right now, the vis and user interface teams are limited in their ability to do so, but the overall goal is that some day, each patch will address at least one issue and will not be accepted without a test for each issue (or whatever the logical breakdown of what needs to be tested happens to be).

## Conclusions