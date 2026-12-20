# sliding-img-css-onl
A little piece of interactivity I’m asked to implement again and again is flip cards — blocks of content that turn about when hovered or tapped to reveal content on their reverse side. 
In this project i try to do as more i can with glip hover effects on css only

i really hope what it will usefull for u and u will get smth new for u

![Image alt](https://github.com/AndyMagwayer/sliding-img-css-onl/blob/main/maxresdefault.jpg)


this project shuld not to be copyright by someone else, all issues and about question ask in my instagram page

![Image alt](https://github.com/AndyMagwayer/sliding-img-css-onl/blob/main/Pure-CSS-Flip-Card.gif)

## Diagnose mirrored text on the back face

[main.css](main.css) gives the back face its own 180° rotation, then turns the parent `.flip-card` another 180°. Both faces hide their reverse side with `backface-visibility: hidden`. If a restyled card shows mirrored text, check those two face rules before changing the photo crop.
