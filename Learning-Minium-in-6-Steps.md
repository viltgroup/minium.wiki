**1. Setup your Minium environment.** You can develop your Minium scripts using Java or Rhino Javascript.
* To use Rhino Javascript, launch Minium Developer as explained in [README.md](https://github.com/viltgroup/minium/blob/master/README.md).
* To use the Java version instead, add to your `pom.xml`:

```xml
<properties>
	<minium.version>1.1.0</minium.version>
	<selenium.version>2.46.0</selenium.version>
</properties>

...

<dependency>
	<groupId>io.vilt.minium</groupId>
	<artifactId>minium-webelements</artifactId>
	<version>${minium.version}</version>
</dependency>
<dependency>
	<groupId>org.seleniumhq.selenium</groupId>
	<artifactId>selenium-java</artifactId>
	<version>${selenium.version}</version>
</dependency>
```

**2. Declare a Minium-enabled WebDriver and open a page.** You need to wrap an out-of-the-box Selenium [WebDriver](http://selenium.googlecode.com/git/docs/api/java/org/openqa/selenium/WebDriver.html) with a Minium `Browser<?>` subclass instance:

<sub>**Java**</sub>
```java
import minium.web.CoreWebElements.DefaultWebElements;
import minium.web.actions.Browser;
import minium.web.actions.WebDriverBrowser;
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;

// ...
WebDriver wd = new ChromeDriver();
Browser<DefaultWebElements> browser = new WebDriverBrowser<>(wd, DefaultWebElements.class);
browser.get("https://mail.google.com/mail");
```

**3. Declare necessary elements using Minium API.** For that, you can use almost every jQuery function for element selection, or Minium specific functions like withName, withLabel, below, etc.

<sub>**Java**</sub>
```java
DefaultWebElements usernameFld = browser.$("input").withLabel("Username");
DefaultWebElements passwordFld = browser.$("input").withLabel("Password");
DefaultWebElements logInBtn    = browser.$(":submit").withValue("Sign in");
```

**4. Interact with elements.** Minium includes several `Interactions` classes that provide static methods for elements interaction:

<sub>**Java**</sub>
```java
usernameFld.fill("minium@vilt-group.com");
passwordFld.fill("miniumrocks!");
logInBtn.click();
```

**5. Repeat steps 3. and 4. as many times you want!**

**6. Close Minium WebDriver.**

<sub>**Java**</sub>
```java
browsee.quit();
```
