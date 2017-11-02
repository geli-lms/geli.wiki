# Development
_This block collects the best practices for the development of geli._

## Frontend
### General
As we use angular/material2 as our design components, which is still in development, we noticed during our development efforts that sometimes features are incomplete or not working as we need. So we used plain CSS as a workaround, e.g. the lecture component with its list.

### Mobile First
We are using the "mobile first"-scheme, this means we style the website for small viewports (currently about 320px width) first. Then you can apply different stylings for wider viewports.

Example:
```scss
// Import breakpoints-scss
@import '../breakpoints';

.my-div {
  // Style for mobile
  max-width: 100%;

  @include bp(md) {
    // Style for intermediate viewports
    max-width: 60%;
  }

  @include bp(bg) {
    // Style for big viewports
    max-width: 30%;
  }
}
```

## Backend

We use HTTP error codes to return errors to the clients. Throwing an HTTP error is done by using exceptions, e.g.
      throw new BadRequestError('No lecture ID was submitted.');


## Other

### Tinyfy Images
To save space and traffic we should tinyfy all **static** images with eg. https://tinyjpg.com **before** the first commit of the file.  
_We may consider to use a npm-package to scale and deliver different sizes of images._

# Usage
_This block collects the best practices for the usage of the geli platfom._