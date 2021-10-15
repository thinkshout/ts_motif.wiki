## What are tokens?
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

## How do they work?