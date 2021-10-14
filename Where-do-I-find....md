In a Drupal project, go from the project root to `web/themes/custom/[your theme name]. Within your custom theme, you'll find:

## [Tokens](https://github.com/thinkshout/ts_motif/tree/develop/tokens/src)
[theme_name] > tokens > src
Tokens are JSON files that define the foundation of the design system. Each token is turned into a variable using Style Dictionary. The tokens are also used to tell Tailwind how we want to define our base utility classes for the site. 

Tokens include:
- spacer sizes: used for heights, widths, padding and margin
- colors: used for text color and background color
- screen sizes: Tailwind utility classes can be applied at a breakpoint. This lets tw know when those breakpoints should happen
- font weights and sizes: these are used to define our typography styles later on

## [CSS](https://github.com/thinkshout/ts_motif/tree/develop/assets/css)
assets > css 

### 00_base
Base includes:
- Generated CSS custom properties (variables). 
- html overrides
- a tailwind file
- custom utilities for your project

Custom utilities might include a custom layout style, or component spacing that will be reused on the site, and involves combining a few base styles into one across break points. 

For example, you could add custom card padding that combines utility classes to create a consistent styles across breakpoints.
This applies padding left and right `sm`, padding top `md`, padding bottom `lg`, and at the `md` breakpoint applies medium padding left and right, and `xl` padding top and bottom.  
```
.p-card {
  @apply px-sm pt-md pb-lg md:px-md md:py-xl;
}
```

### 01_primitives
Primitives are micro-components. They 


### 02_components

### 03_pages

## [JS](https://github.com/thinkshout/ts_motif/tree/develop/assets/js)
assets > JS 

## [Templates](https://github.com/thinkshout/ts_motif/tree/develop/templates)
[theme_name] > templates

### _includes

### _samples



![File structure of the theme directory](https://user-images.githubusercontent.com/19519395/137401721-0bf8feff-1615-43ec-a4ac-fd6a10f33f8f.png)

