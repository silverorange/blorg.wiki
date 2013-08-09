Introduction
============
A theme can be as simple as an additional CSS file that builds upon the base
layout/css, a completely replacement of the base layout css, or as powerful as
a completely new layout, xhtml template, new views (for Posts, Comments,
Authors).

Components
==========
 * title (required, part of manifest file)
 * shortname (required, part of manifest file)
 * author (part of manifest file)
 * description (part of manifest file)
 * layout class
 * xhtml layout
 * post view
 * comment view
 * www resources
   * css file
   * image resources
   * javascript resources
 * thumbnail 150x100 px (required)
 * screenshot (required)
 * favicon

Theme Shortname
===============
The shortname is used to identify a particular theme. Shortnames should be all
lowercase with multiple words separated by an underscore. Every theme should
have a unique shortname as only one theme with a given shortname may be
installed at one time.

The camel-case variant of a theme shortname is formed by upper-casing any
letter that follows an underscore, upper-casing the first letter and then
removing all underscores. For example, a theme with the shortname **ceo_blues**
would have a camel-case variant of **CeoBlues**. The camel-case variant is
used in some places in the theme specification.

Thumbnail Image
===============
The thumbnail image is 150px by 100px and is required for all themes. The
thumbnail image may be a screenshot, logo or combination of screenshot and
logo.

Directory Structure
===================
All files and directories are optional unless otherwise specified.

 * **themes/[''shortname'']/**
   * **manifest.xml** - Required. Includes title, shortname, description,
     author and license.
   * **thumbnail.png** - Required. Must be 150px by 100px.
   * **screenshot.png** - May be any size,
   * **www/**
     * **styles/**
       * **theme.css** - If this file exists, it is included by the base
         layout class. This is what enables themes to consist entirely of
         CSS. Note: A custom layout class may override this behavior.
     * **images/**
     * **javascript/**
     * **favicon.ico** - If this file exists, it is used by the base layout.
       Note: A custom layout class may override this behavior.
   * **layouts/**
     * **[''CamelCaseShortname'']Layout.php** - If this file exists, it is
       used as the layout class for all pages. It must contain a PHP class of
       the same name as the file. For example, a theme with the shortname
       ''aov'' theme would use the filename ''AovLayout.php'' and the class
       name ''AovLayout''. The layout must be a subclass of BlorgyLayout.
     * **xhtml/**
       * **template.php** - If this file exists, it is used as the xhtml
         template for all pages.
   * **views/**
     * **[''CamelCaseShortname'']AuthorView.php**
     * **[''CamelCaseShortname'']PostView.php**
     * **[''CamelCaseShortname'']CommentView.php**

Distribution Format
===================
Themes are distributed as a ZIP archive of the directory structure.

Installation
============
Themes are installed via a web-based admin tool. Installing a theme unzips the
files into the theme directory, reads the manifest file and creates necessary
symlinks in the www directory.

Mainfest File
=============
```xml
<?xml version="1.0" encoding="UTF-8" standalone="yes" ?>
<theme>
 <title>My Super Awesome Theme</title>
 <shortname>default</shortname>
 <description>
  This is an example theme illustrating the structure of
  the theme manifest file.
 </description>
 <author>Jöe User</author>
 <!-- email field is optional -->
 <email>joe@example.com</email>
 <license>
  Copyright (c) 2008, Jöe User

  All rights reserved.

  Redistribution and use in source and binary forms, with or without
  modification, are permitted provided that the following conditions
  are met:

  ... rest of license goes here ...

 </license>
</theme>
```

Configuration
=============
Should we add configuration of themes?

 * pros: some things like configuring YUI grid layout may be useful
 * cons: makes things more complicated
 * perhaps a ```[theme]``` section in the config that contains stuff like:
   * banner image
   * these may fit better not in the theme section

Creating New Themes
===================
 * There is a base layout class that doesn't include any CSS. It is not part
   of any theme but exists in the Blorgy package. This allows a theme to only
   be a CSS file on top of the base layout.
 * There is a default theme that has implemented CSS (i.e. Wordpress
   default). This is similar to the **generic1** theme on the old
   silverorange blog platform. The default theme builds on the base layout.
   The default theme is named **Default** and is developed, and distributed
   like other themes.
 * Other themes may build from the base layout or may create their own layout
   files. It will not be possible to directly base a theme on the default
   theme; however, the default theme will be written with the intention that it
   will be copied for starting a new theme.