# sliding-img-css-onl
A little piece of interactivity I’m asked to implement again and again is flip cards — blocks of content that turn about when hovered or tapped to reveal content on their reverse side. 
In this project i try to do as more i can with glip hover effects on css only

i really hope what it will usefull for u and u will get smth new for u

![Image alt](https://github.com/AndyMagwayer/sliding-img-css-onl/blob/main/maxresdefault.jpg)


this project shuld not to be copyright by someone else, all issues and about question ask in my instagram page

![Image alt](https://github.com/AndyMagwayer/sliding-img-css-onl/blob/main/Pure-CSS-Flip-Card.gif)

## Keep the Book button and line overlay adjacent

In [`index.html`](index.html), every Book button is followed immediately by `.design-container`. The sibling selector `button:hover+.design-container` (also used for active and focus states) changes `--tr` from 90 to 20 and `--op` from .5 to .7 in [`main.css`](main.css). The eight line spans respond to those values without blocking taps because their container has `pointer-events: none`. If the decoration stops responding after adding another element, check the immediate sibling relationship before changing the transition.
