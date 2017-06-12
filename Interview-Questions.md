## Level 1
#### What is semantic HTML?
* Sematic - relating to meaning in language or logic
* Semantics is the study of the meanings of words and phrases in a language
* Semantic elements = elements with a meaning
* A semantic element clearly describes its meaning to both the browser and the developer
* For examples - Non-semantic elements: &lt;div&gt; and &lt;span&gt; - Tells nothing about its content.
* example of semantic element:
```
<h1> - <h6>
<p>
<article> - specifies independent, self-contained content
<aside> - like a sidebar
<details> - additional details that the user can view or hide
<summary> - Visible section of details
<figcaption> - caption for a <figure> element
<figure> - for diagram photos, illustration etc.
<footer> - specifies a footer for a document or section
<header> - specifies a header for a document or section.
<main> - main content of a document
<mark> - highlighted text
<nav> - defines a set of navigation links
<section> - grouping of content, typically with a heading
<time> - human readable date and time
```

#### Name some new tags introduces in HTML5
##### Sematic/Structural Elements
|Tag|Description|
|--|--|
|&lt;article&gt;|Defines an article in a document|
|&lt;aside&gt;|Defines content aside from the page content|
|&lt;bdi&gt;|Isolates a part of text that might be formatted in a different direction from other text outside it|
|&lt;details&gt;|Defines additional details that the user can view or hide|
|&lt;dialog&gt;|Defines a dialog box or window|
|&lt;figcaption&gt;|Defines a caption for a &lt;figure&gt; element|
|&lt;figure&gt;|Defines self-contained content|
|&lt;footer&gt;|Defines a footer for a document or section|
|&lt;header&gt;|Defines a header for a document or section|
|&lt;main&gt;|Defines the main content of a document|
|&lt;mark&gt;	Defines marked/highlighted text|
|&lt;menuitem&gt;|Defines a command/menu item that the user can invoke from a popup menu|
|&lt;meter&gt;|Defines a scalar measurement within a known range (a gauge)|
|&lt;nav&gt;|Defines navigation links|
|&lt;progress&gt;|Represents the progress of a task|
|&lt;rp&gt;|Defines what to show in browsers that do not support ruby annotations|
|&lt;rt&gt;|Defines an explanation/pronunciation of characters (for East Asian typography)|
|&lt;ruby&gt;|Defines a ruby annotation (for East Asian typography)|
|&lt;section&gt;|Defines a section in a document|
|&lt;summary&gt;|Defines a visible heading for a &lt;details&gt; element|
|&lt;time&gt;|Defines a date/time|
|&lt;wbr&gt;|Defines a possible line-break|


* eg:
```
&lt;font size="6"><b&gt;This is the page title</b></font&gt; //computer will not understand weather is it a title or not
&lt;h1&gt;This is the page title</h1&gt; //computer will understand this is a title
```
* Accessibility : Many visually impaired people rely on speech browsers to read pages back to them. These programs cannot interpret pages very well unless they are clearly explained. In other words semantic code aids accessibility
* Search engines need to understand what your content is about in order to rank you properly on search engines. Semantic code tends to improve your placement on search engines, as it is easier for the "search engine spiders" to understand.

### what is html4, xhtml and html5? and what is doctype?
* HTML - Hypertext Markup Language, XHTML - Extensible Hypertext Markup Language

* **html4**
* recommaneded by w3c in 1998
* less strict
* complext doctype and charset
```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML4.01//EN" "http://www.w3c.org/TR/html4/DTD/strict.dtd">
<html>
<head>
  <meta http-equiv="Content-Type" content="text/html charset=UTF-8">
  <title>HTML4</title>
</head>
<body>

</body>
</html>
```

* **XHTML**
* recommnded in 2000 by w3c
* more restrict
* doctype is manadatory
* element must be closed
* properly nested
* Element and atribute must be lower case
* must have one root element
* attribtue must be quoted
* html, head, title, body - manadatory
* empty element must be closed - <br /> correct, <br> wrong
* attribute minimization is forbidden - checked="checked" - correct, checked - wrong
* converting html to xhtml - follow above rules and add xmlns attribute to the html 
* Complex doctype and charset
```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML1.0 Strict//EN" "http://www.w3c.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html>
<head>
  <meta http-equiv="Content-Type" content="text/html charset=UTF-8">
  <title>HTML4</title>
</head>
<body>

</body>
</html>
```
* Both html 4 and xhtml are of 3 types - strict, transitional, frameset
* strict - not include presentational and deprecated element like font, frameset not allowed
* transitional - include presentational and deprecated element like font, frameset not allowed
* frameset - equivalent to transitional and frameset allowed
* Format:
```
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML4.0Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<!DOCTYPE [Top Element] [Availability] "[Registration]//[Organization]//[Type] [Label]//[Language]" "[URL]">
[Top Element] - Indicates the top level element type declared in the DTD; for HTML it is <html>
[Availability] - field indicates whether the identifier is a publicly accessible object (PUBLIC) or a system resource (SYSTEM) such as a local file or URL.
Registration] - Indicated by either a plus ("+") or minus ("-"). A plus symbol indicates that the organization name that follows is ISO-registered. A minus sign indicates the organization name is not registered. The IETF and W3C are not registered ISO organizations and thus use a "-".
[Organization] - This is the "OwnerID" - a unique label indicating the name of the entity or organization responsible for the creation and/or maintenance of the artifact (DTD, etc.) being referenced by the DOCTYPE. The IETF and W3C are the two originating organizations of the official HTML/XHTML DTDs.
[Type] - This is the "Public Text Class" - the type of object being referenced. There are many different keywords possible here, but in the case of an HTML/XHTML DTD, it is "DTD" - a Document Type Definition.
[Label] - This is the "Public Text Description" - a unique descriptive name for the public text (DTD) being referenced. If the public text changes for any reason, a new Public Text Description string should be created for it.
[Language] - This is the "Public Text Language"; the natural language encoding system used in the creation of the referenced object. It is written as an ISO 639 language code (uppercase, two letters.) HTML/XHTML DTDs are usually (always?) written in English ("EN".)
[URL] - This is the optional explicit URL to the DTD being referenced.
```
#### SGML
* Standard Generalized Markup Language
* 

resource:
http://www.webdevelopmenthelp.net/2013/04/html5-interview-questions.html#Q1
http://thatjsdude.com/interview/
http://h5bp.github.io/Front-end-Developer-Interview-Questions/
http://www.frontendjournal.com/most-common-technical-interview-question-for-frontend-developers/
https://ldopensource.wordpress.com/2013/04/21/ui-interview-questiions-answers-html5-and-css3/
http://www.tutorialspoint.com/html5/html5_interview_questions.htm

1. What are the various API of HTML5?
Ans: File API, Geoocation API, History API, Forms API, Network Information API, Vibration API, 

5. What are the new features of HTML5
Ans: improve support for imbedding graphics - canvas, audio and video
extension to various API like geolocation, storage, caching
introduction to web worker
several new semantic tags - main, nav, article, section, header, footer, aside
new form control - calender, date, time, email, url, search


6. what embed?
Ans: integration point for an external application or interactive content, 
Attribute: height, width, type, src
eg: &lt;embed type="video/quicktime" src="movie.mov" width="640" height="480">

7. What is iframe?
Ans: An inline element, represent nested browsing context embeded into another HTML page.

&lt;iframe src="https://mdn-samples.mozilla.org/snippets/html/iframe-simple-contents.html" width="400" height="300">
  &lt;p&gt;Your browser does not support iframes.</p&gt;
</iframe&gt;

8. what are the media tags other than audio and video?
Ans: used to embed audio content - 
&lt;audio controls&gt;
  &lt;source src="horse.ogg" type="audio/ogg">
  &lt;source src="horse.mp3" type="audio/mpeg"> 
   &lt;track kind="captions" src="foo.en.vtt" srclang="en" label="English">
    Your browser does not support the audio tag.
</audio&gt;

&lt;video width="320" height="240" controls&gt;
  &lt;source src="movie.mp4" type="video/mp4">
  &lt;source src="movie.ogg" type="video/ogg">
  &lt;track kind="captions" src="foo.en.vtt" srclang="en" label="English">
  Your browser does not support the video tag.
</video&gt;

9. SVG vs Canvas?
Ans:
Canvas

SVG

Pixel-based (canvas is essentially an image element with a drawing API)

Object Model-based (SVG elements are similar to HTML elements)
Single HTML element similar to &lt;img&gt; in behavior	Multiple graphical elements which become part of the Document Object Model (DOM)
Visual presentation created and modified programmatically through script	Visual presentation created with markup and modified by CSS or programmatically through script
Event model/user interaction is coarse—at the canvas element only; interactions must be manually programmed from mouse coordinates	Event model/user interaction is object-based at the level of primitive graphic elements—lines, rectangles, paths
API does not support accessibility; markup-based techniques must be used in addition to canvas	SVG markup and object model directly supports accessibility


10. hat is doctype? Why do u need it?
Ans:  doctype is an instruction to the browser to inform about the version of html document and how browser should render it.
<!DOCTYPE html&gt;
&lt;meta charset="UTF-8">

11. What is the use of data- attribute?
Ans: allow you to store extra information / data in the DOM. u can write valid html with embedded private data. You can easily access data attribute by using javascript and hence a lot of libraries like knockout uses it.
&lt;div id="myDiv" data-user="jsDude" data-list-size="5" data-maxage="180"></div&gt;

12. what is BDO element?
Ans: use to change the direction of html text
&lt;p><bdo dir="rtl">This text will go right to left.</bdo></p&gt;

13. How can u highlight text in html?
Ans: using mark element
&lt;p&gt;Some part of this paragraph is &lt;mark&gt;highlighted</mark&gt; by using mark element.</p&gt;

14. Can u apply css rule to a part of html document?
Ans: by using "scopped" in the style tag.
&lt;div&gt;
&lt;style scoped&gt;
h1 {color:red;}
p {color:blue;}
</style&gt;
&lt;h1&gt;This is a heading</h1&gt;
&lt;p&gt;This is a paragraph.</p&gt;
</div&gt;

15. self closeing tag
Ans: p, li, td, tr, th, html, body, etc. you don't have to provide end tag. Whenever browser hits a new tag it automatically ends the previous tag. However, you have to be careful to escape it.
&lt;p&gt;Some text 
&lt;p&gt;Some more text 
&lt;ul&gt;
  &lt;li&gt;A list item 
  &lt;li&gt;Another list item 
</ul&gt;

16. Why you would like to use semantic tag?
Ans: Search Engine Optimization, accessibility, repurposing, light code.
Many visually impaired person rely on browser speech and semantic tag helps to interpret page content clearly.

Search engine needs to understand page content to rank and semantic tag helps.

17. What is DOM?
Ans: The Document Object Model (DOM) is a programming API for HTML and XML documents. It defines the logical structure of documents and the way a document is accessed and manipulated.
With the Document Object Model, programmers can create and build documents, navigate their structure, and add, modify, or delete elements and content.
 