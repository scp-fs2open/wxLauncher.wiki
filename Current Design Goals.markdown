# Introduction

This document is to be updated at will new design
goals as time progresses so that it reflects the
design goals of the project for the currently
being developed release.

See the [InitialDesign original design document].

The topics in alphabetical order:
<wiki:toc />

# Install location

The launcher itself will install into its own
folder on the computer separately from any
Freespace 2 or Total Conversion. The launcher will
display the help file to get the user accustomed
to it's principles, then the user can start adding
FS2 installations or TCs to the launcher (and
save them as profiles).


# Installer/Updater

With the help of a [Defs TC/MOD] specified content
server, the launcher will keep track of updates and
new mods/campaigns/etc. for the known FS2 related
content.  The Launcher will also be able to install
new TCs and MODs for the user.  This Launcher is
designed to manage the installation of any FS2 SCP
based mod.

## Install new stuff

The install/update page of the launcher will
display the currently installed TCs and allow
the user to "add TCs" or to search for content
for the existing TCs.  The search will allow the
user to limit the mods by type (campaigns, single
missions, multiplayer missions).
 
# Internationalization

The launcher is to be designed so that it will be
as simple as having a translator translate the UI
strings for a new localization.

# Localization

The launcher is to at minimum support all
languages that were supported by the retail release
version of Freespace 2.

# Mod Control of the Launcher

The mods will continue to control the launcher as 
they do for the current windows launcher current
with a `mod.ini`. Each valid mod must have a file
called `mod.ini` in it, even if it is blank for the
Launcher to recognize it as a mod.  In the case that
the `mod.ini` is blank or a configuration option is
missing the launcher will use its defaults for
branding itself.

## Compatibility

The launcher will be able to use the standard
version of the `mod.ini` to full effect. However,
several new sections are recognized by the
launcher to allow greater control of authors over
their work.

## Changes

Several key elements are added to the `mod.ini`
(as compared to the standard version) as  listed
below:

### The `Launcher` section

 * *author* - The name of the author/authors/team.
   They do deserve the credit after all.
 * *bugs* - A link to the bug forum or a
   bug-reporting system. A must for big projects.
 * *notes* - Notes that appear in the info window
   for the mod.
 * *warn* - A binary flag (0  or 1). Useful when
   the notes specified above are of extreme
   importance to the user. A warning sign will appear
   on the modlist page when the mod is activated and
   also beside the notes in the info window
 * *forcedflagson* - List of flags that are forced
   on. (They can still be turned off in the
   launcher, but a warning to the user will be
   issued)/(They cannot be turned off from the
   launcher itself - USE WITH CARE).
 * *forcedflagsoff* - - List of flags that are
   forced off. (They can still be turned on in the
   launcher, but a warning to the user will be
   issued)/(They cannot be turned on from the
   launcher itself - USE WITH CARE).

### The `recommended settings` section
Similar to the existing "easy setup" section in
the current windows launcher, the _mod.ini_ allows
authors to specify several sets of flags in order
to help the user have a better experience with
their hard work. The _mod.ini_ sections go as
follow:

 * *ideal* - These are the settings that the
   authors feels they offer the best experience to
   the user. 
 * *name* - Name/specifications of the ideal
   flagset. Will be displayed with "Ideal" in
   front of it in the menu
 * *flagset* - List of recommended flags. These
   particular flags will get a special icon on the
   advanced settings page to make them stand out.
 * *custom* - List of custom flags. Will be used
   exactly as set here.
 * *notes* - Notes that are to be displayed when
   the user selects this particular flagset (like
   the recommended resolution, etc)

After the _ideal_ section, the author can define a
number of flagsets with the following options
 * *flagset#* - The flagset number. The numbering
   starts from 1 and must not skip any integer
value. Flagsets will be listed in the launcher in
the order found in the ini file
 * *name* - Name of the flagset. For ease of use.
   The launcher will provide an internal default
if its missing
 * *flagset* - List of flags
 * *custom* - List of custom flags. Will be used
   exactly as set here.
 * *notes* - Notes that are to be displayed when
   the user selects this particular flagset (like
the recommended resolution, etc)

_Be warned that when a user selects a flagset, if
there are any custom flags specified, they will
overwrite the user's current flagset. While
profiles are here to help the user negotiate this
annoyance, use it only if *really* needed_

### The `skin` section
Skin allows an author(especially a TC author) to
control how the launcher looks like. The skinnable
elements will be:
 * Window title
 * Window icon
 * Main banner(the welcome page graphic)
 * Vertical tablist icons
 * The recommended flags icon

_Resource files can be located either in the root
folder of the MOD or in the wxskin folder._

### MOD internationalization
Authors can set the name and description of the
MOD using another language. Just add another
section with the english name of the language as
it's title.

## _mod.ini_ Example

Please see this [minimal sample mod.ini][mod.ini]
or this [full example mod.ini][fullmod].  The full
example uses every single possible setting.

[mod.ini]: http://wiki.wxlauncher.googlecode.com/hg/minimal.mod.ini
[fullmod]: http://wiki.wxlauncher.googlecode.com/hg/sample.mod.ini

# Profiles

Profiles are designed for easy-switching between
various MODs and TCs simply by selecting the
desired profile. The profile will remember:

  * Game executable, resolution, sound and
    joystick settings (everything that is on the
    basic settings page, except for the proxy settings
    - they will be stored in the launcher's
    configuration file)
  * Selected MOD
  * Checked advanced options and custom flags

Also of note:
 * Profile's name will be listed in the launcher
   titlebar. An asterix beside the profile name
   indicates unsaved changes.
 * Profiles are completely optional, by default
   the launcher will use a profile called
   "Default" that the launcher will automatically
   save any settings changes to.  This way the
   launcher is no different than the current windows
   launcher for a end user.  The launcher will also
   remember the last profile it was using so that the
   user can just run the launcher and click play and
   the launcher will start the mod and game.
 * Profiles can be created by cloning (saved)
   settings from one of the existing profiles

## Profile Management
 * Profiles can never be renamed, just deleted
   (and to some extent, cloned).
 * The "Default" profile can never be deleted but
   it can be cloned.
