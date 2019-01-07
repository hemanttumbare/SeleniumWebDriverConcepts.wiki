## Handle Stale Element
### 1. Refresh The Page and then get the element.
### 2. Use Page Object Model (POM)
### 3. Use Loop

`for (int i = 0; i <= 2; i++) {`

    `try {`

    `driver.findElement(By.xpath("//span[text()='Next']")).click();`

    `break;`

    `} catch (Exception e) {`

    `}`

`}`


[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/StaleElement/StaleElement.java)
