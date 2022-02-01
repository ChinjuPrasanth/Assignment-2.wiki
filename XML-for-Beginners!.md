# **XML Tutorial for Beginners**

_Let's starts with the history of XML._

_XML commenced in the year 1996 and was first published in the year 1998. World Wide Web Consortium (W3C), is the developer of XML. There are two variations of XML_
1. XML 1.0
1. XML 1.1


# Table of Content


# **Introduction to XML**
* XML stands for Extensible Markup Language similar to HTML.
* XML was designed to store and transport data.
* The XML was designed to be both human-and machine-readable.
* XML tags identify the data and are used to store and organize the data, rather than specifying how to display it like HTML tags, which are used to display data.

**Three important characteristics of XML are:**
1. **XML is extensible**- It allows to create self-descriptive tag, or language, that suits to the application.
1. **XML carries the data, does not present it**- It allows to store the data irrespective of how it will be presented.
1. **XML is public standard**- XML was developed by an organization called the W3C and is available as an open standard.

## XML Usage
1. XML can work behind the scene to simplify the creation of HTML documents for large web sites.
1. It can be used to exchange the information between organizations and systems.
1. It can be used for offloading and reloading of databases.
1. XML can be used to store and arrange the data, which can customize your data handling needs.
1. XML can easily be merged with style sheets to create almost any desired output.
1. Virtually, any type of data can be expressed as an XML document.

## **Difference between XML and HTML**

HTML|XML
---|---|
HTML stands for Hyper Text Markup Language |XML stands for Extensible Markup Language
It is static and not case sensitive.| It is dynamic and case sensitive.
HTML can ignore small errors.|XML does not allow errors.
Pre-defined tags are used.|User-defined tags are used.
It does not carry data, it just display it.|It carries data to and from the database.
There are limited number of tags in HTML.|Any number of tags can be used, its extensible.
In HTML, closing tags are not necessary.|In XML, closing tags are necessary.

## Sample XML code

![Sample XML code](https://github.com/ChinjuPrasanth/Assignment-2/blob/main/sample%20xml%20code.jpg)

## Sample Output for XML code 

![Sample Output](https://github.com/ChinjuPrasanth/Assignment-2/blob/main/output%20of%20xml%20code.jpg)    
                                                                        
## Sample HTML Code

![Sample HTML code](https://github.com/ChinjuPrasanth/Assignment-2/blob/main/sample%20html%20code.jpg)

## Sample Output for HTML code  

![Sample Output](https://github.com/ChinjuPrasanth/Assignment-2/blob/main/output%20of%20html%20code.jpg)

# XML Tree Structure
![XML Tree Structure](https://github.com/ChinjuPrasanth/Assignment-2/blob/main/xml%20tree%20structure.jpg)
_The above image represents as follows:_
1. XML documents are created as **element trees.**
1. An XML tree begins with **root elements** and branches from the root to **child elements.**
1. All elements can have **sub elements.**

![Element trees](https://github.com/ChinjuPrasanth/Assignment-2/blob/main/child.jpg)

_The above code describes as below:_

* The terms parent, child, and sibling are used to describe the relationships between elements.
* Parents have children. Children have parents. 
* Siblings are children on the same level (brothers and sisters).

## XML Encoding

1. Encoding is the conversion of Unicode characters to their binary representation. 
1. UTF is use for XML encoding. UTF stands for Universal Transformation Format.

_Mainly, there are two types of UTF encoding._

* UTF-8 : UTF-8 uses 8-bits to represent the characters.

Example:

`<?xml version="1.0" encoding="UTF-8"?>`

* UTF-16
It uses 16-bits to represent the characters.

Example:

`<?xml version="1.0" encoding="UTF-16"?>`

UTF-8 is the default encoding in XML.

# Common XML Syntax

1. To discuss XML syntax rule which is used while writing an XML document or an XML application. 
1. It is a very simple and straight forward to learn and code.


## Syntax rules for XML declaration or XML Prolog:

Below is the explanation of each point:

`<?xml version="1.0" encoding="UTF-8"?>`

1. This line is called** XML Prolog or XML declaration**.
1. This line is optional i.e, it can be either used or not in an XML document. However, it should be the very first line if used.
1. The version=”1.0″ is the version of the XML currently used. There are various versions of XML available.
1. The encoding=”UTF-8″ specifies the character encoding used while writing an XML document, Its default value is “UTF-8”.
1. This declaration is case sensitive for example **“xml”** should must be in lower case in .
1. All XML elements must have a **opening tag and a closing tag**. For example, `<p>This is a paragraph</p>`.
1. XML tags are **case-sensitive**. For Example: The tag `<Hello>` is different from the tag `<hello>`.

# XML Elements

*  HTML elements may  not be properly nested.
**For example**: In HTML, the elements may not be nested properly but it will not cause errors.

`<b><i>This is a bold and italic text format</b></i>`

* XML elements must be nested properly.
**For example:** `<b><i>This is a bold and italic text format</i></b>`

_From the above example, "Properly nested" simply means that since the `<i>` element is opened inside the `<b>` element, it must be closed inside the `<b>` element itself._

## **Syntax rules for Root Element**

* Every XML files should have one or more Root elements to avoid error.
Below is a complete XML document to discuss each component in detail.

`<?xml version="1.0" encoding="UTF-8"?>`

`<message>`

   `<to>Students</to>`

   `<from>Teacher</from>`

   `<subject>Regarding assignment submission</subject>`

   `<text>All students will have to submit assignment by tomorrow.</text>`

`</message>`

1. In the above example the Root element is `<message>` and all the remaining elements `<to>`, `<from>` etc is the child element and reside within the root element.
1. It is case sensitive.
1. To write comment in XML is similar to a HTML, `<!-- This is a comment text -->`
1. In XML special character have some special meaning similar to a HTML.
1. To use < sign or > sign inside XML element, It'll generate a error because document parse interprets assume it's start new element.
1. For avoiding this error use entity character instead of some special character (<, >).

`<emp_info>employee number &lt; 15 </emp_info>   <!-- Valid -->`

_XML specification defines five predefined entities represent special characters as follows:_
Character|Entity|Unicode|Description|Standard
---|---|---|---|---
"|`&quot;`|U+0022 (34)|Double quotation|XML 1.0
'|`&apos;`|U+0027 (39)|Apostrophe (Single quotation)|XML 1.0
&|`&apos;`|U+0026 (38)|ampersand sign|XML 1.0
<|`&lt;`|U+003C (60)|less than|XML 1.0
`>`|`&gt;`|U+003E (62)|greater than|XML 1.0



## **Syntax rules for XML elements**

1. The XML element should have a closing element for example `<text category = “message”>Hi</text>` is correct but <`text category = “message”>Hi` is not correct because it does not contain the closing element and it will show an error and vice-versa.
1. The elements in XML should be nested properly otherwise it will show an error. For example `<to><from>Geeks</from></to>` is nested correctly but `<to><from>Geeks</to></from>` is wrong because if `<from>` is opened inside the` <to>` element then this should also end inside of the `</to>` element.
1. It is also case sensitive i.e, the starting and closing element should be in the same case. For example `<to>….</to>` is correct but `<to>…..</To>` is not correct and it will prompt an error.

# XML Attributes
* Similar to HTML, XML elements can have attributes.
* Attributes are used to store data related to a specific element.
* XML attributed must be quoted either in 'single' or "double quotes".
For example: A person's education can be specified using the `<person>` element as `<person>education="degree"</person` or `<person education='degree'>`

**Rules for creating an attribute**

There are some rules that should be followed while creating an attribute:

1. An attribute should not repeat itself in a single start or empty-element tag.
1. It should be declared using the attribute-list declaration in the DTD (Document Type Definition).
1. An attribute element is used without any quotation and the attribute value is used in a single (‘ ‘) or double quotation (” “).
1. The attribute name and its value should always appear in pair.
1. An attribute value should not contain direct or indirect entity references to external entities.

## **Difference between XML Elements and Attributes**

XML Elements|XML Attributes
---|---|
Every document must have a one top level element called root element.| XML element can have attributes for identify elements.
XML elements are represented by a tags.|XML attribute values must be quoted.
Element names must be alphabetic or numeric character.| XML standard specifies element may have define multiple attributes along with unique attribute name.




                                                    

