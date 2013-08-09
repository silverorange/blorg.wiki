The sidebar is composed of multiple gadgets. Multiple gadget types may be
available for a site while only a subset are selected for display in the
sidebar for a particular site instance. All gadgets may have configurable
settings with setting values stored on a per-gadget-instance basis. Two
gadgets of the same type with different configurations may be included in
the same sidebar.

The name _gadget_ is chosen to not conflict with _widget_, the latter of which
is used extensively in [Swat](https://github.com/silverorange/swat). Gadgets
may be referred to in conversation as _giblets_ which will amuse and delight
your contemporaries.

Tables
======
This table contains gadgets selected for a particular site instance, and the
order in which the gadgets should be displayed on the sidebar.

| _GadgetInstance_ |                                                |
|------------------|------------------------------------------------|
| id               | **primary key** id is primary key to allow more than one of the same gadget in a site instance |
| instance         | **references Instance(id)** the site instance  |
| gadget           | string containing the class name of the gadget |
| displayorder     | order of sidebar gadgets for the site instance |

This table contains setting values for a gadget instance.

| _GadgetSetting_ |                                                                      |
|-----------------|----------------------------------------------------------------------|
| gadget_instance | **references GadgetInstance(id)**                                    |
| name            | the name of the setting (should correspond to a gadget setting name) |
| value           | the value of the setting for the gadget instance                     |

Objects
=======
| _BlorgGadget_    | extends SwatUIObject |
|------------------|----------------------------------------------------------
| gadget_instance  | a SwatDBDataObject representing a BlorgGadgetInstance row
| app              | a reference to the application. This allows access to the db, instance, configuration, etc from within the gadget.
| settings         | an array of defined settings
| values           | an array of setting values. These are loaded through the gadget instance.

| _BlorgGadgetSetting_ |                                        |
|----------------------|----------------------------------------|
| name                 | programmatic name                      |
| title                | title for display in a settings editor |
| type                 |                                        |
| default              |                                        |

Directory Structure
===================
Gadgets are made available by placing PHP class definition files in a special
directory (```Blorg/gadgets``` by default). 

The Sidebar
===========
The sidebar is a SwatWidget and is a container for BlorgGadget UI objects. It
can be included in a UI tree or displayed separately as part of a layout.

Gadget Ideas
============
 * ~~active conversations~~
 * ~~search box~~
 * ~~authors~~
 * ~~syndication links~~
 * links
 * recommended posts
 * ~~arbitrary content~~
 * ~~!AdSense ads~~
 * ~~monthly archives~~
 * ~~last.fm recently listened~~
 * ~~digg recently dugg~~
 * ~~tags (tag cloud?)~~