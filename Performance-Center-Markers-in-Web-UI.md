## Overview:
The Performance Center is a useful tool to gather markers surrounding a Dynamics 365 form load. These markers can help you determine answers to questions such as How long did it take for all my sub-grids to load? What was the overall form load time? Was this a cold load vs warm load?

## Differences in a minimal vs customized or expanded form:
For clarification when I describe a minimal form I mean the following:
* No Sub-Grids
* No Activity Pane

What I have seen is the following markers do not exist:
* All Subgrid Load
* Form Full Load
* Complete Load
* Edit-Ready (post-onload)
* Edit-Ready (pre-onload)
* ANY SubGrid- xxx calls

Customized forms normally do include items such as activity pane, notes, sub-grid etc but I wanted to point this out that during your investigation you may attempt to reduce the fields and thus certain markers do not appear.

## Marker Information:
