# Create the files

1. install apachefriends xampp

2. start the apache server and the php server

3. Navigate to the folder `C:\xampp\htdocs`

4. Create a new file here called `ToBeScraped.html`

5. Add the following content:

```html
<html>
<header>
<style>
    .div-1 {
        background-color: green;
    }
    .div-2 {
        background-color: red;
    }
    .div-3 {
        background-color: yellow;
    }
</style>
</header>

<body>

<div id="firstdiv" name="firstdiv" class="div-1"> Hi, I am the first Div </div>

<div id="seconddiv" name="seconddiv" class="div-2">
<h2 class="div-3"> Hi, I am the second Div |
<-> <span class="div-4"> with h2 , span , and br tags </span> </h2>
<br> End of second div </br>
<h2 class="div-3"> To learn more about tags: <br>
<a href="https://www.w3schools.com/tags/"> HTML Tags. </a></h2>
</div>

</body>
</html>
```

6. Access to your web page from your web browser and make sure your page works

## PowerShell ISE Deliverables

**Run and obtain the results from 9-13. Share screenshots that include both the code and the result.** (Access to your web page as WEB PAGE, and not as the file. Using Invoke-WebRequest is a must.)

### 7. Get the link count from your web page

```powershell
$scraped_page = Invoke-WebRequest -Uri http://10.0.17.6/ToBeScraped.html

# Get a count of the links in the page
$scraped_page
```

### 8. Get the links as HTML elements

```powershell
# Display links as HTML Element
$scraped_page.Links
```

**Output:**
```
innerHTML : HTML Tags.
innerText : HTML Tags. |
outerHTML : <A href="https://www.w3schools.com/tags/">HTML Tags. </A>
outerText : HTML Tags.
tagName   : A
href      : https://www.w3schools.com/tags/
```

### 9. Get the links and display only the URL and its text

```powershell
# Display only URL and its text
$scraped_page.Links | Select href, outerText
```

**Output:**
```
outerText : HTML Tags.
href      : https://www.w3schools.com/tags/
```

### 10. Get outer text of every element with the tag h2

```powershell
$h2s = $scraped_page.ParsedHtml.body.getElementsByTagName("h2") | Select outerText
$h2s
```

**Output:**
```
outerText
---------
Hi, I am the second Div with h2 , span , and br tags
To learn more about tags: ...
```

### 11. Print innerText of every div element that has the class as "div-1"

```powershell
# Print innerText of every div element that has the class as "div-1"
$divs1 = $scraped_page.ParsedHtml.body.getElementsByTagName("div") | Where {
    $_.getAttributeNode("class").Value -like "*div-1*"
} | Select innerText

$divs1
```

**Output:**
```
innerText
---------
Hi, I am the first Div
```

## Notes

- All PowerShell commands must use `Invoke-WebRequest` to access the web page
- Access the page via HTTP (web server), not as a local file
- Screenshots should include both the code and the execution results
- The lab demonstrates HTML parsing, element selection, and web scraping fundamentals in PowerShell
