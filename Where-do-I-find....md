In a Drupal project, go from the project root to `web/themes/custom/[your theme name]. Within your custom theme, you'll find:

## [Tokens](https://github.com/thinkshout/ts_motif/tree/develop/tokens/src)

_[theme_name] > tokens > src_

Tokens are JSON files that define the foundation of the design system. Each token is turned into a variable using Style Dictionary, and updated in _generated-variables.css. The tokens are also used to tell Tailwind how you want to define your base utility classes for the site. 

Tokens include:
- spacer sizes (e.g., --spacer-sm): used for heights (h-sm), widths (w-sm), padding(p-sm) and margin (m-sm)
- colors (e.g., --color-black): used for text color (text-black) and background color (bg-black)
- screen sizes (e.g., md): Tailwind utility classes can be applied at a breakpoint. This lets tw know when those breakpoints should happen (md:text-black)

A sample tokens file:

```
{
  "color": {
    "black": { "value": "#000000" },
    "white": { "value": "#FFFFFF" },
    "gray": {
      "lt": { "value": "#ededed" },
      "dk": { "value": "#444" }
    }
  }
}
```

## [CSS](https://github.com/thinkshout/ts_motif/tree/develop/assets/css)
_assets > css _

This file structure is similar to atomic design. Base holds the foundation (lego colors and sizes), Primitives define our more complex design system pieces (custom legos), Components are reusable combinations of our standard and custom legos. 

Using utilities and primitives means the amount of custom code needed for components will be a lot less. 

**Recommendation:** Add tailwind and utility class styles in the twig template to make the markup readable, and the CSS directory clean.  

### 00_base
Base defines utilities for the site. 

Base includes:
- Generated CSS custom properties (variables). Style Dictionary turns our JSON into custom properties. This file gets overwritten, so don't alter it.
- html overrides
- a tailwind file
- custom utilities for your project

Custom utilities might include a custom layout style, or component spacing that will be reused on the site, and involves combining a few base styles into one across break points. 

For example, you could add custom card padding that combines utility classes to create a consistent styles across breakpoints.
This applies padding `sm`, and at the `md` breakpoint applies medium padding.
  
```
.p-card {
  @apply p-sm md:p-md;
}
```

### 01_primitives
Primitives are micro-components. They are used throughout the site to build other components, and are made up of 2 or more utilities and tokens. 

They include:
- Buttons and links
- Design elements
- And typography

Here's a sample of what it could look like to define a typographic style. `@apply` is used to use tailwind classes, font size and line height use CSS custom properties, and it includes a hover and focus style. 
```
.h2 {
  @apply font-semibold;
  font-size: var(--font-size-3xl);
  line-height: var(--line-height-taut);

  @media (--bp-md) {
    font-size: var(--font-size-4xl);
  }

  a,
  a & {
    @apply hover:underline focus:underline;
  }
}
```


### 02_components
Components are more complex design system elements, like a card or modal. They are used throughout the site, and are mostly built from utilities for layout and spacing, and primitives for typography and buttons. Any additional styles that are needed are added here. 


### 03_pages
Page styles. 

## [JS](https://github.com/thinkshout/ts_motif/tree/develop/assets/js)
assets > JS 
Project JavaScript

## [Templates](https://github.com/thinkshout/ts_motif/tree/develop/templates)
_[theme_name] > templates_

### _includes
The `_includes` directory is for templates that are reusable and "included" throughout the site. You can reuse a twig template by using this syntax. Variables are automatically passed to the included template as long as they're defined with the same name in the parent twig template. 
`{% include('@ts_motif/_includes/styleguide.html.twig') %}`

This directory is also the home of the styleguide template. 

### _samples
Starter twig templates that match the design starter Figma file. 

