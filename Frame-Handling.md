# Switching Techniques 

`
`//<iframe class="result" src="https://www.quackit.com/preview/preview_example_code.cfm?r=editorCode4" name="result4"></iframe>`
		
## Using WebElement

>WebElement frameToSwitch = driver.findElement(By.xpath("//iframe[@name='result4']"));

>driver.switchTo().frame(frameToSwitch);
			
## Using Frame Name/Id

>driver.switchTo().frame("result4");
		
## Using Frame index

>driver.switchTo().frame(0);

## Switch back to Parent frame/Page

>driver.switchTo().defaultContent();

## Get list of all frames

>List<WebElement> iframeList = driver.findElements(By.tagName("iframe"));
`

[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/Frames/Iframes.java)