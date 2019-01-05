# There are following ways
 ## 1. Manually Download Driver Binaries.
`
>System.setProperty("webdriver.chrome.driver", "./src/main/Resources/chromedriver.exe");

>driver = new ChromeDriver();

>driver.get("https://www.google.com");`

 ## 2. WebDriverManger using Maven Dependency
[GitHub Link](https://github.com/bonigarcia/webdrivermanager)
`
    
>WebDriverManager.chromedriver().setup();
  
>driver = new ChromeDriver();

>driver.get("https://www.google.com");`

Add below dependency to your pom.xml

`
>     <dependency>
>     <groupId>io.github.bonigarcia</groupId>
>     <artifactId>webdrivermanager</artifactId>
>     <version>3.1.1</version>
>     </dependency>`

[Latest_Maven_Dependency_Link](https://mvnrepository.com/artifact/io.github.bonigarcia/webdrivermanager)

[Java Code Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/BasicSelenium/LaunchBrowser.java)

