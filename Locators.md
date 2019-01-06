# Selenium Locators
### 1. By ID  : 
`WebElement popUpClose = driver.findElement(By.id("push-modal-close"));`[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/Locators/ById.java)
### 2. By XPath : 
`WebElement popUp = driver.findElement(By.xpath("//div[@id='push-modal-close']"));

WebElement searchBox = driver.findElement(By.xpath("//input[@name='token']"));

Xpath=//input[@type='text']				

Xpath=//label[@id='message23']

Xpath=//input[@value='RESET']

Xpath=//*[@class='barone']

Xpath=//a[@href='http://demo.guru99.com/']

Xpath=//img[@src='//cdn.guru99.com/images/home/java.png']


WebElement productLink = driver.findElement(By.xpath("//a[text()='Products']"));		

WebElement carInsu = driver.findElement(By.xpath("//div[starts-with(text(),'Car')]"));

Xpath=//*[contains(@href,'google.com')]	


WebElement carInsu1 = driver.findElement(By.xpath("//a[contains(text(),'Claims') and @href='/Personal-Banking/ims.page?#toptitle']"));


WebElement fbUserNameLabel = driver.findElement(By.xpath("//input[@id='email']//preceding::label[@for='email']"));

Xpath=//*[@type='text']//following::input

Xpath=//*[text()='Enterprise Testing']//ancestor::div

Xpath=//*[@id='java_technologies']/child::li

Xpath=//*[@type='submit']//preceding::input

Xpath=//*[@type='submit']//following-sibling::input

Xpath=//*[@id='rt-feature']//parent::div`

[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/Locators/ByXpath.java)
### 3. By CSS
`WebElement searchBoxbyId = driver.findElement(By.cssSelector("input#Search"));
 
 WebElement searchBoxByClass = driver.findElement(By.cssSelector("input.ui-autocomplete-input"));

 WebElement applyOnlineBtn = driver.findElement(By.cssSelector("div.btn.inline-btn.services"));

 WebElement closeBox = driver.findElement(By.cssSelector("div.slvj-close-icon"));

 WebElement products = driver.findElement(By.cssSelector("a[rel='ct_ctnr'][href='/Personal-Banking/products.page?']"));
 
WebElement applyonline = driver.findElement(By.cssSelector("a[rel*='ctnr'][href$='/Personal-Banking/apply-online/index.page?']"));

WebElement wayToBank = driver.findElement(By.cssSelector("a[href^='/Personal-Banking/connect.page']"));

WebElement getInTouch = driver.findElement(By.cssSelector("a[rel$='_ctnr'][href='/customer-care.page?']"));

WebElement carInsLink  = driver.findElement(By.cssSelector("a:contains('Customer Care Numbers')"));`

[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/Locators/CSS.java)
### 4. By Name : 
`WebElement searchBox = driver.findElement(By.name("token"));`[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/Locators/ByName.java)
### 5. By Link Text : 
`WebElement products = driver.findElement(By.linkText("Products"));`[Java_Code_link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/Locators/ByLinkAndPartialLinkText.java)
### 6. By Partial Link Text : 
`WebElement wayToBank = driver.findElement(By.partialLinkText("Ways to"));`[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/Locators/ByLinkAndPartialLinkText.java)
### 7. By Class Name
`WebElement searchBox = driver.findElement(By.className("pl-login-box"));` [Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/Locators/ByClassName.java)
### 8. By TagName
`List<WebElement> listOfAnchortags = driver.findElements(By.tagName("a"));`[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/Locators/ByTagName.java)
### 9. By IdOrName
### 10. By All
### 11. By Chained
