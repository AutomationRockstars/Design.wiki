The ultimate toolchain based on open-source tools to execute any type of tests any way required.

It contains modules for:
- UI (web or mobile based on Selenium and Appium)
- REST (based on Rest assured)
- CLI (based on sshj and expectit)

testing and loads of reporting and CD integration.

## Overview
 
Armor is made up of three components Design, Execution and Reporting.<br>
Design provides APIs for creating testware<br>
Execution takes care of running test cases<br>
Reporting is responsible for integrating with CI/CD pipelines and providing APIs for result visualisation<br>

Armour combines leading open source tools, enhancing their basic functionality.

### Design 

#### UI Testing
![Architecture of UI elements](https://automationrockstars.github.io/image/uiArchitecture.png)
<br>
Selenium WebDriver provides functionality to drive user actions on different browsers. Armor utilizes this functionality  and extends it with 
* plugable driver factory 
* plugable UI object 
* enhanced page object pattern with UI parts

Appium allows to test native and hybrid applications as well as webpages on mobile devices and emulators. Armor extend the power of Appium with Mobile UI Objects that are using text visible on screen to recognise controls. 

SikuliX is a tool to recognise controls using images. Armor allows to mix in this recognition capabilities into page object pattern. Armor also provides selenium grid extension to use SikuliX on remote machines. 

Armor provides best in class test data management allowing to plug different test data services. Test Data entries are available as DTOs by creating interfaces.

### Excecution

Junit

Cucumber-JVM

JBehave

Groovy

Apache Configuration

Hamcrest

### Reporting

Allure is an open source framework to create test execution reports. It is available in Armor out of the box

Testing Events and Processing 

Jenkins Plugin
