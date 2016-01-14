Sometimes you don't want to lint all parts of your CSS, for example imported normalize stuff which often does some magic to make browsers behave.
For this you can use inline comments `/* csslint ignore:start */` and `/* csslint ignore:end */` to mark parts of the stylesheet to be ignored.

Here's an example (which would need some processing to actually inline the normalize.css):
```css
/* csslint ignore:start */
@import('normalize.css');
/* csslint ignore:end */

body {
  background: #333;
  color: #eee;
}
```