## WebElementsDriver

## WebElements

Minium [WebElements](http://viltgroup.github.io/minium/apidocs/com/vilt/minium/WebElements.html) is for Selenium [WebElement](http://selenium.googlecode.com/git/docs/api/java/org/openqa/selenium/WebElement.html) as jQuery is for [DOM Element](https://developer.mozilla.org/en-US/docs/Web/API/element).

```javascript
wd = firefoxDriver();
// ...
$(wd, ":text").parents("form").find("h2")
```

will translate to the following jQuery expression:

```javascript
$(":text").parents("form").find("h2")
```

## Interactions

The way Minium interacts with WebElemnts is by using, guess it... Interactions.