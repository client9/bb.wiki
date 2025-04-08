## What is this?

First: Bootstrap is amazing. Thank you to the all the people involved in it's creation.

I wasn't planning on forking Bootstrap, but I guess I did.  After hacking on a private branch, the changes just became too much, and unlikely to ever get merged (and some have zero change of every being merged.).   For some of the more useful changes, I'll file tickets or drop a note on the discussion board for reference.

You probably don't want to use this project, but if some of the *ideas*  are useful, go for it!


## Why CSS Frameworks are Hard

Really hard.

* Every value
* Every line
* Every rule
* and the order of rules

is a public API.  And then add in browser bugs and a browser support matrix.  

Given this, it's difficult for Bootstrap to make major changes.  Plus it's not a full time (paying) job for anyone.

## Major Goals

### CSS first

Got: Bootstrap is a SCSS first system.  A lot of SCSS variables are used and raw values are emited in the final CSS.  To understand what the CSS is doing, you need to go into SCSS source code.

Want: A CSS first system, where properties are used instead of raw values.  This is especially important in themes, below.

### Make changes without source code

Got: Bootstrap is a SCSS first system.  If you want to make changes, you need to use the Bootstrap source code and recompile.  This requires SCSS in the build pipeline.

Want: Make major changes with simple configuration, no source code changes.

### Pay Only What You use

Got: Turning on or off major (or minor) features requires SCSS.

Want: Turn on or off features *without* touching source code.

Tailscale has a "magical system" which is too magical and too low level.

### Make Customization and Themes Easy.

Got: To make themes, requires a mix of SCSS, custom propreties, and likely some additional raw CSS

Want: Make themes by providing custom properites.  Should be able to make "theme packs" or change themes easily.

## Changes In Progress

### Convert Colors to Modern Format

Converts things like `rgba(0,1,2,0.15)` to `rgb(1 2 3 / 15%)`.  This mostly style but the percentage format sometimes saves a character or two.

### Redo `!important`

Instead of littering the CSS with `!important`, put all rules into a layer.  This should have a lot of space and sanity.

### Convert all media queries to modern format.

Instead of `min-width:` use `width >=`.  For some component this simplifies things.

### Convert small rules to one-liners

Yeah, not the common convention but change simple to rules to be "one-liners":

* It's more visually dense and easily to read.
* Makes rules more "greppable."
* Makes final output closer to a minimized state (i.e. eliminate the need for minimization).

## Various Changes

## Removed Opacity Utilities

It's better to be explicity, than trying to turn opacity on and off.  They also add a lot of complexity which can now be handled by `color-mix` if needed.

* Removed various opacity utilities and variables.
* Removed all "-rgb" variables. These are CSS hacks to do color mixing and transparency, which are no longer necessary

## Unresolved Issues

### Source Maps

My hacks do not natively support source maps.  It should be possible to add them later, but lower in priority for now.
