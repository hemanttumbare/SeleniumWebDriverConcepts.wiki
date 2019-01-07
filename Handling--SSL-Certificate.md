## Use DesiredCapabilities (Deprecated) Or FirefoxOptions/ChromeOptions

### Chrome
`DesiredCapabilities cap = new DesiredCapabilities();

cap.setAcceptInsecureCerts(true);
		
ChromeOptions chromeOpt = new ChromeOptions();

chromeOpt.merge(cap);
		
driver = new ChromeDriver(chromeOpt);`

### FireFox
`FirefoxOptions firefoxOpt = new FirefoxOptions();

firefoxOpt.setAcceptInsecureCerts(true);

driver = new FirefoxDriver(firefoxOpt);`

[Java_Code_Link](https://github.com/hemanttumbare/SeleniumWebDriverConcepts/blob/master/HandleSSLCertificate/SSLCetificate.java)