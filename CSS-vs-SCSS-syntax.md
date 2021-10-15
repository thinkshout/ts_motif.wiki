Syntax is slightly different from SCSS to CSS. 

## Variables
#### Defining variables
```
SCSS
$blue: #0000FF;
```

```
CSS

:root {
   --blue: #0000FF;
}
```

#### Using variables
```
SCSS
color: $blue;
```

```
CSS
color: var(--blue);
```

## Media Queries

```
SCSS: defined and applied with a mixin

@mixin mq($screen) {
  @if ($screen == "md") {
    @media (min-width: 769px) {
      @content;
    }
  }
}

...

@include mq(md) {
  color: $blue;
}
```


```
CSS: defined and applied with custom css media queries

@custom-media --bp-md (min-width: 769px);

@media (--bp-md) {
  color: $blue;
}
```

## Nesting styles
```
SCSS
.field-name {
  .field-child {
    color: $magenta;
  }
}
```

```
CSS
.field-name {
  & .field-child {
    color: $magenta;
  }
}
```

## What about Mixins?
Use a class instead. If styles need to be repeated, try adding a new utility, or using a reusable twig template.

## What about Extends? 
There are no extends.  