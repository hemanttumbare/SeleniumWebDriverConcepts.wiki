## Get Attribute Value for a Tag

`<a rel="ct_ctnr" href="/Personal-Banking/products.page?" target="">Products</a>`

>>`WebElement products = driver.findElement(By.xpath("//a[text()='Products']"));

>>String href = products.getAttribute("href");`
## Get Inner Text for a Tag
>>`WebElement products = driver.findElement(By.xpath("//a[text()='Products']"));

>>String innerText = products.getAttribute("innerText");`

[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/SimpleTricks/GetAttributeValueOfTag.java)

