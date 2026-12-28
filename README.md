# sliding-img-css-onl
A little piece of interactivity I’m asked to implement again and again is flip cards — blocks of content that turn about when hovered or tapped to reveal content on their reverse side. 
In this project i try to do as more i can with glip hover effects on css only

i really hope what it will usefull for u and u will get smth new for u

![Image alt](https://github.com/AndyMagwayer/sliding-img-css-onl/blob/main/maxresdefault.jpg)


this project shuld not to be copyright by someone else, all issues and about question ask in my instagram page

![Image alt](https://github.com/AndyMagwayer/sliding-img-css-onl/blob/main/Pure-CSS-Flip-Card.gif)


## Distinguish the keyboard flip from the front-face line animation

Both hover and focus-within rotate `.flip-card` in [main.css](main.css), but only the hover selector narrows `.card-front .img-bg::before` into its 6px accent. When comparing keyboard and pointer behavior, the card rotation can work in both while the front accent changes only with hover. Test focus separately and decide whether the decorative accent should follow both states in a later adaptation.
