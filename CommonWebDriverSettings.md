# Common WebDriver Settings 
## Required as per usage

`
>// Maximize the window

>>driver.manage().window().maximize(); 
		
>// Assign implicit wait to driver

>>driver.manage().timeouts().implicitlyWait(10,TimeUnit.MINUTES);
		
>// Delete all Cookies

>>driver.manage().deleteAllCookies();
		
>// Depending on your requirement assign page load setting

>>driver.manage().timeouts().pageLoadTimeout(30, TimeUnit.SECONDS);`
