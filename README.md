
# 3.3 Lab Practicing Implementation with Frontend Mentor
## Lab Overview
The purpose of this project is to demo utilizing CSS libraries, specifically Bootstrap, in web development. This lab is focused on:
-Recreate CSS styling utilizing Bootstrap.
-Minimize my CSS file usage.
------------------------------------------------
This is features a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). 
It has been recreated using Bootstrap for practice.
------------------------------------------------
## Table of contents

- [Overview](#overview)
  - [Bootstrap](#bootstrap-link)
  - [The challenge](#the-challenge)
  - [GitHub](#links)
  - [My process](#my-process)
  - [Built with](#built-with)
  - [Reflection Questions](#reflection)
  - [What I learned](#what-i-learned)
  - [Useful resources](#useful-resources)
- [Author](#author)

### Bootstrap
Bootstrap is one of many popular CSS Libraries available to help streamline the styling process.
https://getbootstrap.com/docs/5.3/getting-started/introduction 

### Challenges from Original File
## QR Code Component Card
*challenge link:* 

## Blog Preview Card
*challenge link:* https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS

### GitHub Link
https://github.com/ANIO-Official/lab3.2-fm-challenges 

## My process
  I used the same workflow for shifting into using Bootstrap in both challenges.
  The main steps: 
  1. Start from bottom to top editing by each element listed in the CSS sheet.  
  2. Comment out a piece of code small parts at a time as I add in it's Bootstrap alternative. Testing in browser.
  3. Continue until it looks fairly the same as it started but now with minimal CSS code and more Bootstrap.
    -using card components & utilities where necessary
  4. Test the HTML file in Default browser for any other visual bugs.
  5. Create a Boostrap grid layout 1 row, 3 column, 4/12 each in size.
    -Test it above the content that the card will be in and give each column a border. This will be a better
    visual for how it will act and show. 
    -Test that the grid stacks as intended on md (breakpoint)
  6. Place the card into the 2 column of the grid and adjust padding, margins, flex alignment as necessary.
  7. Test responsiveness in new grid layout and adjust padding/alignment/margins as necessary.
  8. Complete.

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Bootstrap CSS Library

## Reflection Questions

  1. **What challenges did you face when refactoring your code to use Bootstrap?**
  Bootstrap is very limited in it's color library, padding, margins, and sizing options.
  I struggled to figure out how to make the card match exactly as before, resulting in me
  deciding to keep some properties in the CSS file. As the original project is very specific
  in colors and measurements. This seems the best for getting closest to matching the original design. 

  2. **How did using Bootstrap utility classes and components simplify your styling process?**
  The most Bootstrap simplified my styling process was with it's grid layout and it's card components.
  I found the card component helpful, in that it erased my need for the grid based or flex box based
  CSS styling to create a singular card. Also the flex utility class was helpful for shifting from CSS
  flexbox to Bootstrap flex capabilities.
  
  3. **In what scenarios might you choose not to use Bootstrap and write custom CSS instead?**
  When I need specific details, within a scoped period of time, of the following details:
  -Margin sizing
  -Padding sizing
  -Preferred Font sizes
  -Company specific colors
  Otherwise, bootstrap is fine for use. Especially with it's components. 
  While you can edit the original Bootstrap values of their utility classes, you will need to use Sass
  to change a lot of it. This can result in longer time needed with a project, making it take longer to
  get to the java code (in my opinion).
### What I learned
I like the components in Bootstrap. But it suffers from it's lack of quick customization for more specific details.
In those cases, it's best to handle those details in CSS. I may use Bootstrap in the future for it's cards, carousels,
and more.

### Useful resources

- [Bootstrap documentation](https://getbootstrap.com/docs/5.3/getting-started/introduction) - This helped me for everything. A true life saver.
- [Adrian Twarog Youtube](https://www.youtube.com/watch?v=Wqu-d_b3K-0&t=75s) - This video helped a lot with further explaining grid in Bootstrap. It also linked to the version 5.0 documentation for Bootstrap which I found a bit easier to understand as it provided an example sheet.
- [Grid Example Sheet 5.0](https://getbootstrap.com/docs/5.0/examples/grid) This version of the visualization was clearer for me to read.


## Author

- LinkedIn - [Amanda Ogletree](https://www.linkedin.com/in/amanda-ogletree-a61b60168)
