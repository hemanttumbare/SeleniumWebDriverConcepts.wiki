# Get Window Handle and Switch to New Window using that.

`
`
String parentWindow = driver.getWindowHandle();`

//Get list of all open window

`Set<String> windowSet = driver.getWindowHandles();`

//Switch to Google SignIn Window

	`if(!window.equalsIgnoreCase(parentWindow)) {
		driver.switchTo().window(childWindow);
		break;
  	}`

`
[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/WindowHandle/WIndowHandle.java)