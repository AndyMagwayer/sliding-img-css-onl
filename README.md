# sliding-img-css-onl
A little piece of interactivity I’m asked to implement again and again is flip cards — blocks of content that turn about when hovered or tapped to reveal content on their reverse side. 
In this project i try to do as more i can with glip hover effects on css only

i really hope what it will usefull for u and u will get smth new for u

![Image alt](https://github.com/AndyMagwayer/sliding-img-css-onl/blob/main/maxresdefault.jpg)


this project shuld not to be copyright by someone else, all issues and about question ask in my instagram page

![Image alt](https://github.com/AndyMagwayer/sliding-img-css-onl/blob/main/Pure-CSS-Flip-Card.gif)

## Reduce flipping motion without hiding the reverse face

[main.css](main.css) specifies `.flip-card` transition `.6s .1s`, and the hover/focus selectors rotate it 180 degrees. A reduced-motion variant may remove the transition while retaining the state change so the Book button remains visible when focused. Test keyboard entry and exit without the animation; suppressing rotation itself would leave the reverse content inaccessible visually.
