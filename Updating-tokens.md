## To update the generated variables

1. Make the change in the json file in tokens/src. 
2. run `npm run format.tokens`
3. Expect to see an updated CSS custom property (variable) in _generated-variables.css. 

For consistency between projects, please don't change the custom property names. 

**:exclamation: Changing token values changes styles across the site. Avoid changing token values once a site is in production, and if you do, talk to your team and designer first.**