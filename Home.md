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

Want: A CSS first system, where properties are used instead of raw values.  This is especially important in themes, discussed later.

An example is colors, where `blue` is defined.  And then `primary` is used with the raw color value.  Actually this value is used in many places in BS, but the CSS variabe `blue` is *not* used.  I'm not even sure why `blue` is even defined.   To understand what the color is, one needs to look at the SCSS code.

```css
--bs-blue:    #0d6efd;
--bs-primary: #0d6efd;
--bs-btn-bg:  #0d6efd;
```

As a CSS-first, custom properties are used, making it clear how colors are being used.  No need to look at SCSS.

```css
--bs-blue:    #0d6efd;
--bs-primary: var(--bs-blue);
--bs-btn-bg:  var(--bs-primary);
```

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

## Various Changes

Mostly complete.

## Remove "subtle" types

Use a theme if you want different colors.

### Remove fixed "-light" and "-dark" variants.

IMHO these are obsolete by using themes, and logical types (e.g. "-primary")

### Convert media queries for Heading and Display to clamp

Status: Works great.

```
h1, .h1 {
  font-size: calc(1.375rem + 1.5vw);
}
@media (min-width: 1200px) {
  h1, .h1 {
    font-size: 2.5rem;
  }
}
```

Could be 
```
font-size: clamp(1.375rem, 1.375rem+1.5vw, 2.5rem);
```

### Redo `!important`

[Maybe in BS6](https://github.com/twbs/bootstrap/commit/4d08a84eb19715e6e2968fd6efb08500b7dd6c83#diff-faf5c61d83af49020af8943c05226ca59b56525abac2c3c29298def71d9bea81)!   That's a more complicated set of layers, but removes a lot of the !importan stuff.

Status: Done.  Works great.

Instead of littering the CSS with `!important`, put all rules into a [@layer](https://developer.mozilla.org/en-US/docs/Web/CSS/@layer).  This should have a lot of space and sanity.

### Fix themes support for NavBar

Navbar in BS 5.3.X has broken theme support.

[See comment on Github](https://github.com/twbs/bootstrap/issues/41310#issuecomment-2767656755)

Fixed.

### Grayscale/Dark Mode is too light.

The default grayscale is too bright (or doesn't go dark enough).


### Convert small rules to one-liners

Status: Mostly done, not critical.

Yeah, not the common convention but change simple to rules to be "one-liners":

* It's more visually dense and easily to read.
* Makes rules more "greppable."
* Makes final output closer to a minimized state (i.e. eliminate the need for minimization).

### Convert all media queries to modern format.

Status: Done. Works great.

Instead of `min-width:` use `width >=`.  For some component this simplifies things.

### Convert Colors to Modern Format

Status: Mostly done. There are a few more that need converting.

Converts things like `rgba(0,1,2,0.15)` to `rgb(1 2 3 / 15%)`.  This mostly style but the percentage format sometimes saves a character or two.

### Change Column Floating point output 

Status: Done.

Grid collumns have excessive long values such as `33.33333333%`.

Convert to `33.33%` or `calc(100% / 3)`

### Removed Opacity Utilities

Status: Mostly done.. One or two RGBA issues remain.

It's better to be explicity, than trying to turn opacity on and off.  They also add a lot of complexity which can now be handled by `color-mix` if needed.

* Removed various opacity utilities and variables.
* Removed all "-rgb" variables. These are CSS hacks to do color mixing and transparency, which are no longer necessary

### Flex shortcut

Status: Done. Works great.

`flex: 0 0 auto`  to `flex: none`

### Remove webkit-sticky

Status: Done. Works great.

Removed `-webkit-sticky`  I could find no references to it online, so I assume it's obsolete.  "works for me"

## Unresolved Issues

### Source Maps

My hacks do not natively support source maps.  It should be possible to add them later, but lower in priority for now.

### Breakpoints need adjusting for modern devices.

NOTE: Maybe [Maybe BS6 changed "XXL" to "2XL"](https://github.com/twbs/bootstrap/commit/ca2d5f613913eea1fb7e38c948878c684c12d3c0)

WIP. 
| Device | Resolution  |
|--------|-------------|
| iPhone SE   | 375 x 667 |
| iPhone 14   |  390 x 844 |
| iPhone 16   | 363 x 852 |
| iPhone Pro Max |  428-932x |
| iPad Mini   | 768x1024     |
| iPad Air    |  820 x 1180  |
| iPadPro 11  | 834 x 1194   |
| iPadPro 13  | 1024 x 1366   |

```
BreakpointSmall: 576px
BreakpointMedium: 768px
BreakpointLarge: 992px
BreakpointXLarge: 1200px
BreakpointXXLarge: 1400px
```

Ever wonder why on iPad you don't get the desktop version?  Here's why:

* Large could be made say 1024... then iPad Mini would get full use of the screen.
* XLarge could be 1180
* XXLarge maybe.. 1366

Anyways WIP.  Haven't checked latest Samsung or Google devices.

### Breakpoint Max Sizes need adjusting

The container classes:

* All are defined when width is greater than a certain breakpoint
* Then a max-width is defined, which is a multiple of 12 to help in math/rounding in 12 column layout
* Large has min-width: 992, but then defines a max-width at 960.
* I can't figure out why the max-width is set to the value it is.  There doesn't seem to be any consistency.

Thoughts:

* Keeping the multiple of 12 is a good idea.
* Change to `calc(breakpoint - (breakpoint % 12))` (TBD if works in CSS or if raw value is needed)
* Use as a much screen as you can.
* And let the caller set additional margins as needed.


