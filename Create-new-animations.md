## Indroduction
Sometimes you need to create a new animation. Here is a small overview.
## Create new animations
Each animation has two @keyframes css rules. The first should end with "-in", the second should end with "-out". Here is the basic structure:
```css
@keyframes yourAnimation-in{
   0%{
      /*...*/
   }
   100%{
      /*...*/
   }
}
@keyframes yourAnimation-out{
   0%{
      /*...*/
   }
   100%{
      /*...*/
   }
}
```
## Use new animations
You can easy use your new animation using `data-animation="yourAnimation"`. Now your animated `div` should be something like this:
```html
<div class="animated" data-animation="yourAnimation">
   ...
</div>
```
## Create a pull request
If you want to add your animation to the repository, create a pull request with a css file with your animation.