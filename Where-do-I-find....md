In a Drupal project, go from the project root to `web/themes/custom/[your theme name]. Within your custom theme, you'll find:

## :sparkles:[Tokens](https://github.com/thinkshout/ts_motif/tree/develop/tokens/src):sparkles:

_[theme_name] > tokens > src_

Tokens are JSON files that define the foundation of the design system. Each token is turned into a variable using Style Dictionary, and updated in _generated-variables.css. The tokens are also used to tell Tailwind how you want to define your base utility classes for the site. 

Tokens include:
- spacer sizes (e.g., --spacer-sm): used for heights (h-sm), widths (w-sm), padding(p-sm) and margin (m-sm)
- colors (e.g., --color-black): used for text color (text-black) and background color (bg-black)
- screen sizes (e.g., md): This lets tailwind know at what breakpoints a style should be applied (md:text-black)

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
_assets > css_

This file structure is similar to atomic design. Base holds the foundation 🌱 , Primitives define our more complex design system pieces 🌷 , Components are reusable combinations made of base utilities and primitives with maybe a few custom adjustments 💐. 

Using utilities and primitives means the amount of custom code needed for components and pages will be a lot less. 

**Recommendation:** Add tailwind and utility class styles in the twig template to make the markup readable, and the CSS directory clean. See [how that works in the style guide template](https://github.com/thinkshout/ts_motif/blob/d54c1eedb7e263fc2a37141705295ec4125bd50c/templates/_includes/styleguide.html.twig#L141).  

### :seedling: 00_base 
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

### :tulip: 01_primitives
Primitives are micro-components. They are used throughout the site to build other components, and are made up of 2 or more utilities and tokens. 

They include:
- Buttons and links
- Design elements
- And typography

Here's a sample of what it could look like to define a typographic style. `@apply` is used to use tailwind classes.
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


### :bouquet: 02_components
Components are more complex design system elements, like a card or modal. They are used throughout the site, and are mostly built from utilities for layout and spacing, and primitives for typography and buttons. Any additional styles that are needed are added here. 


### :deciduous_tree: 03_pages
Page styles. 

## [JS](https://github.com/thinkshout/ts_motif/tree/develop/assets/js)
_assets > JS_
Project JavaScript

## [Templates](https://github.com/thinkshout/ts_motif/tree/develop/templates)
_[theme_name] > templates_

### _includes
The `_includes` directory is for templates that are reusable and "included" throughout the site. You can reuse a twig template by using this syntax. Variables are automatically passed to the included template as long as they're defined with the same name in the parent twig template. 
`{% include('@ts_motif/_includes/styleguide.html.twig') %}`

This directory is also the home of the styleguide template. 

### _samples
Starter twig templates that match the design starter Figma file. 

## Updating token values

1. Make the change in the json file in tokens/src. 
2. run `npm run format.tokens`
3. Expect to see an updated CSS custom property (variable) in _generated-variables.css. 

For consistency between projects, please don't change the custom property names. 

**:exclamation: Changing token values changes styles across the site. Avoid changing token values once a site is in production, and if you do, talk to your team and designer first.**