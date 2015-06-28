# Overview
This page describes all of the `mod.ini` options
available to mod/TC authors. Most options are
available to both mods and TCs, with the exception
that *the skin feature is available to TCs only*.

# Introduction

First, take a look at the [complete mod.ini
sample][fullmod] to get a sense of the new mod.ini
format's capabilities.

[fullmod]: http://wiki.wxlauncher.googlecode.com/hg/sample.mod.ini

About the old format, there are two important points:
 * **ALL of the mod.ini settings are OPTIONAL.**
   The only requirement is that the `mod.ini` file
   _must_ be present, even if it is blank.
 * **This format is 100% compatible with the old
   mod.ini format.** Therefore, you can use your
   existing mod without any changes, as long as the
   mod has a `mod.ini` file in its mod folder.

# General notes

There are several details that should be
considered when creating a `mod.ini`:

 * Resource files specified in the `mod.ini` do not have to be placed in the same folder as the `mod.ini` itself. They can be in a subfolder instead. Thus you can have a "resources" subfolder in your mod and place all the files there so that they don't clutter your main folder. Separate folders must be specified in the `mod.ini` using a forward slash (`/`, even on Windows), as in `resources/my_image.png`.
 * You can add comments to your file by starting lines with a `#` character. Those lines will be ignored by the launcher when it reads your `mod.ini`.
 * No labels should be left without a value. In other words, all lines in the `mod.ini` that are not comments or section headers (such as `[launcher]`) should follow the format `label = value`.
 * Edit your file with a syntax-highlighting capable text editor, such as:
     * [Notepad++](http://www.notepad-plus-plus.org/) (**Windows**)
     * [TextWrangler](http://www.barebones.com/products/textwrangler/) (**OS X**)
     * [Aquamacs](http://aquamacs.org/) (**OS X**)
     * [Scintilla](http://www.scintilla.org/) (**Linux**)
     * Kate (Check your package manager) (**Linux**)
     * Gedit (Check your package manager) (**Linux**)
     * [Gvim/Vim](http://www.vim.org)  (**ALL**)

# Common sense (aka TLDR)

As noted before, all of the options in the mod.ini
are optional. However, as a courtesy for the
players, you should include at the very least:
 * Mod name (`modname`)
 * Your name (`author`)
 * Mod description (`infotext`)
 * If your mod depends on any mods, use
   `secondarylist` or `primarylist`

To make things easy, you can copy this [basic
mod.ini file](mod.ini), fill it in, and include it
with your mod. It asks for exactly these pieces of
information.

# Sections

This guide follows the mod.ini sections in the
order they appear in the [sample
mod.ini](sample.mod.ini). To make the examples
fit, long lines are abbreviated using ellipses
(...).

As stated in the sample mod.ini, this example
deals with a fictional mod named "The Descent" for
[The Babylon
Project](http://babylon.hard-light.net/).

## `[launcher]`
```
[launcher]
modname        = The Descent
image255x112   = skin/logo.png
image182x80    = skin/logo_small.png
infotext       = The aging behemoth was floating in silence ... towards Earth.
author         = kkmic
notes          = You'll need the zathras mod to play this
warn           = 1
website        = http://www.thedescentmod.com
forum          = http://www.forum.thedescentmod.com
bugs           = http://www.bugs.thedescentmod.com
support        = http://www.support.thedescentmod.com
```

This section is an expanded version of the old
`mod.ini`. It allows you to define basic details
about your mod.

### `modname`

Your "fancy" mod name. There is no length limit,
although you should keep it below 50 characters,
including spaces. This is the name that will
appear in the launcher to identify your mod to the
player.

### `image255x112`

The image that defines your mod. Must be 255x112
pixels. Although you can use any of BMP, PNG, or
GIF formats, you should use BMP if you want to
keep your mod compatible with the Windows
launcher. If you don't specify an image, the
current skin's [modimage255x112](#modimage255x112)
will be used instead.

### `image182x80`

The image that is shown on the mod list. Use it if
you don't like the way the launcher shrinks your
big image or if you want to emphasize some detail
from it. Try not to confuse the user with two
totally different images, though.

### `infotext`

Introductory text for your mod. Summary. Teaser.
Use your imagination.

**Note:** All of the text must be written on a
single line in the mod.ini file. However, if you
want to have a line break in the text (that is,
text on a new line) write `\n` -- see the sample
for an example. Also note that the Windows
launcher does not support this and will just print
the "\n" as they are.

### `author`

Your name. Or your team's name. People who play
your mod should know whose hard work gives them
joy. Or an agonizing death. Depending on your
modding skills.

### `notes`

Notes regarding your mod. Technical details.
Acknowledgements. You name them. Again, must be
one line. See [infotext](#infotext) for details.

### `warn`

Give this a value of `1` if your [notes](#notes)
are of critical importance to the player. 

The effect: a warning sign appears besides your
mod once selected and also in the mod detail
window beside the note itself.

### `website`

Your mod's mighty homepage.

### `forum`

A link to a dedicated forum, forum section, or
thread for your mod. If not specified, the
[Missions and Campaigns
forum](http://www.hard-light.net/forums/index.php?board=124.0)
is used.

### `bugs`

This is where the players should report bugs in
your mod. Might be a dedicated bug tracker, a
simple forum, forum section, or thread.

### `support`

A link to the forum/forum section for support of your mod.

## `[resolution]`
```
[resolution]
minhorizontalres = 1024
minverticalres   = 768
```

This section allows you to specify a minimum
resolution for your mod. All resolutions smaller
than the one you specify will not appear in the
Basic Settings page's "Resolution" drop down box.
This section is useful in cases such as when your
mod doesn't have low-res interface art.

**Caution:** Be extra-careful with typos when using
this section. If you accidentally specify a
super-high resolution (say, 1024x768**0**), then
players will be unable to play your mod.

### `minhorizontalres`

The minimum horizontal resolution supported by
your mod. Default value is `640`, the retail
minimum resolution.

### `minverticalres`

The minimum vertical resolution supported by your
mod. Default value is `480`, the retail minimum
resolution.


## `[multimod]`
```
[multimod]
primarylist  = ;
secondarylist = zathras;
```

This section lists additional mods that need to be
loaded for your mod to work properly.

### `primarylist`
### `secondarylist`

Contains mods listed by [shortname](Defs#modshortname).

The mods listed in these values will be added to
the [-mod][modflag] command line option for the
FS2 Open engine and FRED2 Open editor.

[modflag]:
http://www.hard-light.net/wiki/index.php/Command-Line_Reference#-mod 

To construct the `-mod` option, the the current
mod's shortname is appended to the mods in the
primary modlist, which then has the secondary
modlist appended to it, resulting in `primarylist,
shortname, secondarylist`.

**Note:** `secondrylist` can be used in place of
`secondarylist` because of a bug in the original
Windows launcher. However, it is deprecated and
should not be used. It is provided for
compatibility purposes only.

## `[recommendedlighting]`
```
[recommendedlighting]
name = Descent
recommended flagset = -ambient_factor 75 ... -ogl_spec 60
```

This section allows you to provide a recommended
selection of [lighting
settings](http://www.hard-light.net/wiki/index.php/Command-Line_Reference#Lighting)
for the player. *This will replace the "Baseline
recommended" entry in the lighting presets GUI.*
These settings are _not_ graphics settings. They
are just the knobs for adjusting the level of
ambient light, how shiny ships are, and the like.

### `name`

The name that wxLauncher will use to label these
settings in the GUI. Limited to 32 characters.

### `flagset`

The flags to be set.

## `[skin]` *(TCs only)*
```
[skin]
windowtitle = Astrid CIC
windowicon = skin/astrid.png 
banner = skin/welcome_page_banner.png
welcometext = <p><b>Welcome to wxLauncher ... </p>
modimage255x112 = skin/modimage.png 
modimage182x80 = skin/modimage_small.png
iconok = skin/icon_ok.png
iconwarn = skin/icon_warn.png
iconwarnbig = skin/icon_warn_big.png
iconerror = skin/icon_error.png
iconinfo = skin/icon_info.png
iconinfobig = skin/icon_info_big.png
iconhelp = skin/icon_help.png
iconhelpbig = skin/icon_help_big.png
iconideal = skin/icon_ideal.png
newssource = hlp
```

The skin section is where you can change the
launcher's appearance. You can alter several
visual elements (window title bar text, window
icon, etc) without having to distribute a
custom-built launcher. You can also choose to
specify only part of the skin. Any parts that you
don't specify will be provided by the default
launcher skin. *Only TCs can skin the launcher.*

### `windowtitle`

The text in the title bar of the launcher window.
Use only letters and numbers if possible. There is
no official character limit, but keep the text to
a reasonable size. Since this is a window title
bar, all formatting will be ignored.

### `windowicon`

Launcher's window icon. Must be in Windows icon
(ICO) format.

*Note:* Skinning the window icon is currently not
supported on OS X.

### `banner`

The welcome page banner. Must be in PNG format.
Recommended size is `600x150`, with maximum width of
630 pixels and required height of 150 pixels. Will
be centered in the welcome page.

### `welcometext`

The text found on the welcome page. Can contain
basic HTML tags (such as
`<b><br><ul><p><a><ol><u><i><emphasis><strong>`)
-- see [the wxWidgets wiki][wxwiki] for a complete
list.

[wxwiki]: http://docs.wxwidgets.org/2.8/wx_wxhtml.html#htmltagssupported 

### `modimage255x112`

The image that is shown in the mod info dialog
when a particular mod doesn't have a image
defined. Must have the same resolution as the
ordinary mod image (255x112).

### `modimage182x80`

The image that is shown in the mod list when a
particular mod doesn't have a image defined. Must
have the same resolution as the mod list-sized
image (182x80). If this image is not provided, it
will be generated automatically by scaling down
the `modimage255x112` image, if it is provided.

### `iconok`

Icon used in the status bar to indicate that a
operation (like news retrieval) succeeded. Must be
in PNG format. Must be 24x24 pixels in size.

### `iconwarn`

Icon used in the status bar to indicate that a
non-critical operation (like news retrieval)
failed. Must be in PNG format. Must be 24x24
pixels in size.

### `iconwarnbig`

Icon used in the modinfo window to indicate that
the note specified by the mod author is important
and must be read. Must be in PNG format. Must be
64x64 pixels in size.

### `iconerror`

Icon used in the status bar to indicate that a
critical operation (like launching the game)
failed. Must be in PNG format. Must be 24x24
pixels in size.

### `iconinfo`

Icon used in the status bar to indicate various
miscellaneous details. Must be in PNG format. Must
be 24x24 pixels in size.

### `iconinfobig`

Icon used in the mods page to bring attention to
information there. Must be in PNG format. Must be
64x64 pixels in size.

### `iconhelp`

Icon used when asking the player for network
access for retrieving the news. Must be in PNG
format. Must be 32x32 pixels in size.

### `iconhelpbig`

Icon used when asking the player for network
access for retrieving the news. Must be in PNG
format. Must be 64x64 pixels in size.

### `iconideal`

Icon that is currently not used but may eventually
be used to mark recommended flags. Must be in PNG
format. Must be 24x24 pixels in size.

### `newssource`

The name of the source that wxLauncher should get
its news from. Current supported values are `hlp`
and `diaspora`, with unrecognized values resulting
in the default value `hlp` being selected. More
values will be added as more TCs ship with
wxLauncher.
