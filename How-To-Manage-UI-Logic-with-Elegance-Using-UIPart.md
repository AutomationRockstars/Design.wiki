## Why to use UIPart

UIPart allows to define all the logic required to reliably find WebElement with simple and elegant interface.

```
@InitialPage(url="http://google.com")
@Name("Google initial page")
@FindBy(id = "searchform")
public interface GoogleHome extends UiPart{
	
@Timeout(30)
        @Name("Search query")
	@FindBy(className="q")
	TextInput query();
	
	@Name("Search button")
	@FindBys({
           @FindBy(className="btnK"),
	   @FindBy(className="btnG")}
	Button search();
	
}
```
#### UIPart
Extending UIPart makes _GoogleHome_ an base element that will be found on the page and used as anchor to find all WebElements defined inside it. It greatly speeds up searching and allows to narrow down looking for element inside particular widget. For example a button with the same class name can be found using this common identifier with specified in different UIPart interfaces. Because example above is using id _searchForm_ the context of finding textbox and button is within this form.

#### InitialPage 
InitialPage is used to open the browser and load the specified URL. Both browser type and URL can be provided with configuration parameter(add link)

#### Timeout
Timeout is using WebDriverWait mechanism seemlessly.

#### FindBys
Our seach form is a bit tricky. After tyoing some text the button can change its class, to be sure we are specifying both. It is very useful to write backward compatible locators.
 
##  Why Interface

Interface prevents from putting some custom logic for handling UI recognition eg. Thread.sleep(). All whats needed to work on even most complex web pages can be delivered with annotations. 

## Why Annotations

## WebElement, UiObject, Lists and Other Types
## Looking into Non-Visible Elements
## Discovery via Filter when all else fails
## The Magic
