# Actions Class Operations
### build().perform() : 
>>>Requires to perform more the one action together
### perform() : 
>>>For only single action 

`
>Actions action =new Actions(driver);
		
>action.dragAndDrop(drag, drop).build().perform();

>action.clickAndHold(drag).moveToElement(drop).release(drag).build().perform();
		
>action.contextClick().perform();;

>action.keyDown(Keys.SHIFT).perform();

>action.keyUp(Keys.SHIFT).perform();

>action.moveToElement(progressBar).perform();
`

[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/ActionsClass/ActionClass.java)