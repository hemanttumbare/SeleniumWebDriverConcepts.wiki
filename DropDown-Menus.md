# Handling DropDown Menus

`
>`//<select aria-label="Day" name="birthday_day" id="day" title="Day" class="_5dba">`

>`//<select aria-label="Month" name="birthday_month" id="month" title="Month" class="_5dba">`

>`//<select aria-label="Year" name="birthday_year" id="year" title="Year" class="_5dba">`
		
WebElement day = driver.findElement(By.id("day"));

WebElement month = driver.findElement(By.id("month"));

WebElement year = driver.findElement(By.id("year"));
	
Select dayMenu = new Select(day);

Select monthMenu = new Select(month);

Select yearMenu = new Select(year);
		
dayMenu.selectByIndex(1);

monthMenu.selectByValue("6");

yearMenu.selectByVisibleText("2000");
		
System.out.println("Number of options in Day :"+dayMenu.getOptions().size());

List<WebElement> dayList = dayMenu.getOptions();
		
List<WebElement> list = driver.findElements(By.xpath("//select[@id='day']//option")); 

`

[Java_Code_link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/SelectClass/DropDownMenus.java)