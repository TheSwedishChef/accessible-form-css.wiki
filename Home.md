# Welcome to the accessible-form-css wiki!

## What's this all about?
It's about having a framework for a functional, responsive and accessible standard for HTML forms. The end-goal is an HTML/CSS/JS framework that can be dropped into any web application to supply end-users with accessible and usable forms.

## Who's doing this?
Me! I'm Chris... but I really need your help too. I'm pretty good with writing accessible HTMl, maintainable LESS/CSS and things regarding Usability or Accessibility like WAI-ARIA, but I REALLY suck at Javascript. I'm using jQuery, and I want to stick with a library I know and people use.

## Where we at now?
I've based the prototype on https://html5boilerplate.com, and added jQuery, FontAwesome and an accessible Datepicker JS so far, but I'm far from done. I've set up the `index.html` to load a form which contains as many HTML elements and their common usages as I could think, but I'm probably missing some. I've setup some JS to enable easy control of form options to keep testing easy. While I'm no code expert, I'm trying to keep all of my commits without bugs before pushing anything, so the repo always remains functional. So go ahead - download it, run it in your browser, play with the options and see what this is all about.

## Reference points
I'm using several bits of UX research to design & build this beast:
* https://www.cxpartners.co.uk/our-thinking/form_design_guidelines_crib_sheet_free/
* http://www.lukew.com/ff/entry.asp?1502

## 3rd Party Resources so far
* http://www.oaa-accessibility.org/examplep/datepicker1/
* http://fontawesome.io
* https://html5boilerplate.com (and everything that comes with)
* http://jquery.com
* http://lesscss.org

## Needed now:
*** Community opinions, collaboration and feedback on improving current DOM & Style SPECIFICALLY FOR ACCESSIBILITY**

**In no particular order:**
* Make datepicker work on day/month/year set of `<select>` elements
* Refine / abstract datepicker styling
* Refine styling in general for consistency
* add a way to show value changes to `input[type='range']`
* indicate required fields
* consider the UX of a datepicker on `input[type='week']`, `input[type='time']`, `input[type='datetime']` and `input[type='datetime-local']`


## Longer term needs
In no particular order:
* add optional & smart live JS syntax validation & errors for `email, color, number, tel`
* add accessible color picker for `input[type='color']`
* Eventually, add a `<form>` level `.af-dark` class to augment the default 'light' design for a dark web page background color (like LAST thing)
* reduce the amount of custom classes needed in-general (probably by making the JS & LESS smarter)
* add password strength indicator DOM & styling
* Implement all error handling (styling & DOM are there... probably something out there worth using?)

## Questions right now
* add search icon to `input[type='search']` fields
* TIME picker (?)