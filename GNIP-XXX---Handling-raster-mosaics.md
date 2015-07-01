====================================================
GNIP XXX - Handling raster mosaics
====================================================
 
********
Overview
********

It is proposed to add functionality to provide 

Proposed By
===========
Emanuele Tajariol
Alessio Fabiani
 
Assigned to Release
===================
TBD
 
State
=====
For Review and Comment
 
**********
Motivation
**********

GeoNode does not currently provide any way for configuring mosaics

********
Proposal
********

It is proposed to

Issues
======

These features should be easily configurable as optional ... i.e. not all GeoNode sites may want to provide them (see GNIP 7), modifications to core geonode classes or methods may make use of these features, but care should be taken make sure they don't cause problems when these modules are *not* configured.


Testing
=======

These modules *should* provide their own unit tests, and any integration tests should be added to maintain or increase coverage as necessary. Tests should be written to verify that 


Alternatives
============
Do nothing. GeoNode does not currently provide this functionality.
 
********
Feedback
********

See the discussion on the geonode-dev list here.

https://groups.google.com/a/opengeo.org/group/geonode-dev/browse_thread/thread/XXXXXXXXXXXXX
 
******
Voting
******