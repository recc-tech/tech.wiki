## Introduction

This article explains how ProPresenter is currently configured to send well-formatted slides to the projectors in the sanctuary as well as the MCR.

## Background

This tutorial walks you through setting up themes and looks: https://www.youtube.com/watch?v=P40sThZeqmY.

Here are the main concepts from that tutorial:
- _Screens._ ProPresenter can send output to multiple destinations, or _screens_. For example, one screen might be for the live audience and another for the livestream.
- _Themes._ A _theme slide_ defines the final appearance of a slide: the position of the text, the background (if any), the text colour, the font and font size, etc. A _theme_ is a collection of theme slides.
- _Looks._ A _look_ defines, for each _screen_:
    1. what _layers_ get sent to that screen (text, background, etc.) and
    2. the _theme slide_ to use for that screen.

## Current Configuration

### Screens

| Screen     | Destination                 |
| ---------- | --------------------------- |
| Auditorium | Projectors in the sanctuary |
| NDI        | MCR for the livestream      |

To see the screen configuration, go to Screens (at the very top of the page) > Configure Screens... You should very rarely need to make any changes here.

### Theme

There is a custom "RECC Message" theme with the following theme slides:

| Theme Slide                | Background                                        | Text            |
| -------------------------- | ------------------------------------------------- | --------------- |
| RECC Lyric                 | Transparent                                       | Black, all caps |
| RECC Message               | White                                             | Black           |
| RECC Scripture             | White                                             | Black           |
| RECC Lower Third Lyric     | Transparent with semiopaque lower third rectangle | White, all caps |
| RECC Lower Third Message   | Transparent with semiopaque lower third rectangle | White           |
| RECC Lower Third Scripture | Transparent with semiopaque lower third rectangle | White           |

To edit the theme, go to More (the ... icon next to the reflow editor) > Theme Editor.

### Looks

| Look           | Auditorium Theme Slide | Auditorium Layers | NDI Theme Slide            | NDI Layers |
| -------------- | ---------------------- | ----------------- | -------------------------- | ---------- |
| Lyrics Text    | RECC Lyric             | Slide + media     | RECC Lower Third Lyric     | Slide only |
| Lyrics Cleared | ?                      | Media only        | ?                          | None       |
| Message Notes  | RECC Message           | Slide + media     | RECC Lower Third Message   | Slide only |
| Scripture      | RECC Scripture         | Slide + media     | RECC Lower Third Scripture | Slide only |
| No NDI         | None                   | Slide + media     | None                       | None       |

To edit the looks, go to Screens (at the very top of the page) > Edit Looks...

## Adjusting the Appearance of the Slides

If a slide doesn't look right, first check that you're using the correct look. Every look can be activated by a corresponding macro. You can also drag a macro onto a slide so that the macro is activated when you switch to that slide. *Every* slide in the presentation other than videos should have a macro to set the correct look, otherwise we risk using the wrong look after switching slides. For example, if you switch from lyrics to an announcement slide without changing looks, it leaves behind the semiopaque lower third rectangle on the NDI output.

If you're confident you're using the right look but still aren't satisfied with the appearance of a certain slide, check which theme slide is being used by the current look and adjust that theme slide.
> :warning: Warning :warning:
>
> Do not edit the appearance of the slides directly as this may mess up the appearance of the output for one screen or the other. For example, if you set a background on the slide itself, then the NDI output will no longer be transparent.
