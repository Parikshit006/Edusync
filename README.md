# EduSync

**A responsive education landing page built from one HTML document and a stylesheet.**

![HTML](https://img.shields.io/badge/HTML-9A1218?style=flat-square) ![CSS](https://img.shields.io/badge/CSS-313946?style=flat-square) ![Static site](https://img.shields.io/badge/Static%20site-475569?style=flat-square)

[System map](#system-map) · [Layout decisions](#layout-decisions) · [Responsive review](#responsive-review) · [Interaction boundaries](#interaction-boundaries) · [Page tour](#page-tour) · [Preview](#preview) · [Design guide](#design-guide)

EduSync was my first project. The challenge was fitting a headline, partner logos, six feature cards, testimonials and a newsletter form on one page without forcing mobile readers to scroll sideways.

[Open the entry file](project_2/index.html) · [Inspect responsive rules](project_2/styles.css) · [Browse local artwork](project_2/img/images/)

## System map

```mermaid
flowchart TD
 A[Landing page] --> B[Navigation and hero]
 B --> C[Partner logo grid]
 C --> D[Feature cards]
 D --> E[Testimonials]
 E --> F[Newsletter and footer]
```

## Layout decisions

| Section | Design concern | Implementation reference |
| --- | --- | --- |
| Hero | Balance a long heading against the illustration | `.main-section` and `.image-container` |
| Company strip | Keep different logo proportions aligned | `.company-grid` |
| Benefits | Let another card fit without absolute positioning | `.feature-grid` and `.feature-card` |
| Newsletter | Fit the input and send control on narrow screens | `.news-form` and `.news-email` |

The HTML owns the content and the stylesheet owns layout. To add a benefit, duplicate one feature card inside the grid, change its heading and illustration, then check that a longer description does not crowd the next row.

## Responsive review

| Viewport to test | What to inspect |
| --- | --- |
| 375 px | Look for horizontal overflow in the logo strip and email field. |
| 639 and 640 px | Compare the grid immediately around its media query. |
| 729 to 731 px | Check the navigation transition. Both minimum and maximum width rules target 730 px. |
| 900 and 1080 px | Compare the card wrapping and image sizes with the desktop layout. |

## Interaction boundaries

The compact menu button is a visual control. The newsletter uses an email input but has no subscription backend. Before connecting a real service, add a visible label, keyboard-accessible menu behavior and explicit success and error states.

For a quick manual check, tab through the header links and form, then enter a malformed nonempty email address. Check that the browser reports the format issue before submission.

## Page tour

The page introduces the learning platform, presents its benefits and closes with testimonials and a newsletter form. The page is a visual prototype. It does not include a mailing service.

## Preview

Open [project_2/index.html](project_2/index.html) in a browser or serve the site from the repository root.

```sh
python -m http.server 5500 --directory project_2
```

Visit [localhost:5500](http://localhost:5500). No package installation is required.

## Design guide

| Change | File |
| --- | --- |
| Section order, headings and copy | [HTML](project_2/index.html) |
| Layout, spacing and breakpoints | [CSS](project_2/styles.css) |
| Partner marks and photography | [Image assets](project_2/img/images/) |

When editing the layout, compare a narrow phone viewport with a desktop window. Check the navigation, feature grid and newsletter input for overflow.
