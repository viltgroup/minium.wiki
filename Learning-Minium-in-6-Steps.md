**1. Setup your Minium environment.** You can develop your Minium scripts using Java or Rhino Javascript.
* To use Rhino Javascript, launch Minium Interactive console as explained in [README.md](https://github.com/viltgroup/minium/blob/master/README.md).
* To use the Java version instead, add to your `pom.xml`:

```xml
<properties>
	<minium.version>0.9.0-SNAPSHOT</minium.version>
	<selenium.version>2.33.0</selenium.version>
</properties>

...

<dependency>
	<groupId>com.vilt.minium</groupId>
	<artifactId>minium-core</artifactId>
	<version>${project.version}</version>
</dependency>
<dependency>
	<groupId>org.seleniumhq.selenium</groupId>
	<artifactId>selenium-java</artifactId>
	<version>${selenium.version}</version>
</dependency>
```

**2. Declare a Minium-enabled WebDriver and open a page.** You need to wrap an out-of-the-box Selenium [WebDriver](http://selenium.googlecode.com/git/docs/api/java/org/openqa/selenium/WebDriver.html) with a Minium [WebElementsDriver<?>](http://viltgroup.github.io/minium/apidocs/com/vilt/minium/WebElementsDriver.html) subclass instance:

<sub>**Java**</sub>
```java
DefaultWebElementsDriver wd = new DefaultWebElementsDriver(new FirefoxDriver());
wd.get("https://mail.google.com/mail");
```

<sub>**Javascript**</sub>
```javascript
wd = firefoxDriver();
wd.get("https://mail.google.com/mail");
```

**3. Declare necessary elements using Minium API.** For that, you can use almost every jQuery function for element selection, or Minium specific functions like withName, withLabel, below, etc.

<sub>**Java**</sub>
```java
static import com.vilt.minium.Minium.$;

// ...

DefaultWebElements usernameFld = $(wd, "input").withLabel("Username");
DefaultWebElements passwordFld = $(wd, "input").withLabel("Password");
DefaultWebElements logInBtn    = $(wd, ":submit").withValue("Sign in");
```

<sub>**Javascript**</sub>
```javascript
usernameFld = $(wd, "input").withLabel("Username");
passwordFld = $(wd, "input").withLabel("Password");
logInBtn    = $(wd, ":submit").withValue("Sign in");
```

**4. Interact with elements.** Minium includes several `Interactions` classes that provide static methods for elements interaction:

<sub>**Java**</sub>
```java
static import com.vilt.minium.Minium.Interactions.*;

// ...

fill(usernameFld, "minium@vilt-group.com");
fill(passwordFld, "miniumrocks!");
click(logInBtn);
```

<sub>**Javascript**</sub>
```javascript
fill(usernameFld, "minium@vilt-group.com");
fill(passwordFld, "miniumrocks!");
click(logInBtn);
```

**5. Repeat steps 3. and 4. as many times you want!**

**6. Close Minium WebDriver.**

<sub>**Java**</sub>
```java
wd.quit();
```

<sub>**Javascript**</sub>
```javascript
wd.quit();
```