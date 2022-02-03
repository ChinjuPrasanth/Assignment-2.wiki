# **XML Tutorial for Beginners**

_Let's starts with the history of XML._

_XML commenced in the year 1996 and was first published in the year 1998. World Wide Web Consortium (W3C), is the developer of XML. There are two variations of XML_
1. XML 1.0
1. XML 1.1


# Table of Content

1. [Introduction to XML](#Introduction-to-XML)
1. [Common XML Syntax](#Common-XML-Syntax)
1. [XML Elements](#XML-Elements)
1. [XML Attributes](#XML-Attributes)
1. [XML Namespaces](#XML-Namespaces)
1. [XML Schemas](#XML-Schemas)


# **Introduction to XML**

* XML stands for Extensible Markup Language similar to HTML.
* XML was designed to store and transport data.
* The XML was designed to be both human-and machine-readable.
* XML tags identify the data and are used to store and organize the data, rather than specifying how to display it like HTML tags, which are used to display data.

**Three important characteristics of XML are:**

1. **XML is extensible-** It allows to create self-descriptive tag, or language, that suits to the application.
1. **XML carries the data, does not present it**- It allows to store the data irrespective of how it will be presented.
1. **XML is public standard**- XML was developed by an organization called the W3C and is available as an open standard.

## XML Usage

1. XML can work behind the scene to simplify the creation of HTML documents for large web sites.
1. It can be used to exchange the information between organizations and systems.
1. It can be used for offloading and reloading of databases.
1. XML can be used to store and arrange the data, which can customize your data handling needs.
1. XML can easily be merged with style sheets to create almost any desired output.
1. Virtually, any type of data can be expressed as an XML document.

[Back to top](#Introduction-to-XML)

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

[Back to top](#Difference-between-XML-and-HTML)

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

[Back to top](#Difference-between-XML-and-HTML)

## XML Encoding

1. Encoding is the conversion of Unicode characters to their binary representation. 
1. UTF is used for XML encoding. **UTF** stands for **Universal Transformation Format**.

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

1. To discuss about XML syntax rule, which is used while writing an XML document or an XML application. 
1. It is a very simple and straight forward to learn and code.

![xml syntax](https://github.com/ChinjuPrasanth/Assignment-2/blob/main/XML%20syntax.jpg)


## Syntax rules for XML declaration or XML Prolog:

The syntax for XML declaration is as follows:

**`<?xml version="1.0" encoding="UTF-8"?>`**

_The line of code is explained below:_

1. The first line appearing on the XML editor is  called **XML Prolog or XML declaration**.
1. The XML declaration line is optional i.e, it can be either used or not in an XML document. However, it should be the very first line if used.
1. The **version=”1.0″** is the version of the XML currently used. There are various versions of XML available.
1. The **encoding=”UTF-8″** specifies the character encoding used while writing an XML document, Its default value is “UTF-8”.
1. This declaration is **case sensitive** for example **“xml”** should must be in lower case only.
1. **All XML elements must have an **opening tag and a closing tag**. For example, `<p>This is a paragraph</p>`.**
1. **XML tags are **case-sensitive**. For Example: The tag **`<Hello>`** is different from the tag **`<hello>`**.**
1. **XML attribute values must be quoted**

`<message date="02/02/2022">`

`<to>Kavitha</to>`

`<from>Niharika</from>`

`</message>`

[Back to top](#Common-XML-Syntax)

# XML Elements

* An XML element is everything including from the element's start tag to the end tag.

_An element can contain:_

* Text
* Attributes
* Other elements
* or a mix of the above

*  HTML elements are not properly nested.

**For example**: In HTML, the elements may not be nested properly but it will not cause errors.

`<b><i>This is a bold and italic text format</b></i>`

* **XML elements must be nested properly.**
**For example:** `<b><i>This is a bold and italic text format</i></b>`

_From the above example, "Properly nested" simply means that since the `<i>` element is opened inside the `<b>` element, it must be closed inside the `<b>` element itself._

## **Syntax rules for Root Element**

* Every XML files should have one or more Root elements to avoid error.

_Below is a complete XML document to discuss each component in detail:_

`<?xml version="1.0" encoding="UTF-8"?>`

`<parents>`

   `<to>Son</to>`

   `<from>Father</from>`

   `<subject>Regarding the confirmation of train tickets</subject>`

   `<text>Kindly send me the confirmation email to my mail id</text>`

`</parents>`

1. From the above example the Root element is `<parent>` and all the remaining elements `<to>`, `<from>` etc is the child element and reside within the root element.
1. It is case sensitive.
1. To write comment in XML is similar to a HTML, `<!-- This is a comment text -->`
1. In XML special character have some special meaning similar to a HTML.
1. For avoiding this error use entity character instead of some special character (<, >).

`<emp_info>employee number &lt; 15 </emp_info>   <!-- Valid -->`

## Entity References

* References starts with & and ends with ;.

_XML specification defines five predefined entities represent special characters as follows:_

Character|Entity|Unicode|Description|Standard
---|---|---|---|---
"|`&quot;`|U+0022 (34)|Double quotation|XML 1.0
'|`&apos;`|U+0027 (39)|Apostrophe (Single quotation)|XML 1.0
&|`&apos;`|U+0026 (38)|ampersand sign|XML 1.0
<|`&lt;`|U+003C (60)|less than|XML 1.0
`>`|`&gt;`|U+003E (62)|greater than|XML 1.0

Entity References|Character References
---|---
Type &amp; for &|Type &#97; for a
&lt; for <|&#65; for A
&gt; for >|&#90; for z
&quot; for "|&#50; for 2
&apos; for '|&#57 for 9

## **Syntax rules for XML elements**

1. The XML element should have a closing element.
For example `<text category = “message”>Hi</text>` is correct but <`text category = “message”>Hi` is not correct because it does not contain the closing element and it will show an error and vice-versa.
1. The elements in XML should be nested properly otherwise it will show an error. 
For example `<to><from>Geeks</from></to>` is nested correctly but `<to><from>Geeks</to></from>` is wrong because if `<from>` is opened inside the` <to>` element then this should also end inside of the `</to>` element.
1. It is also case sensitive i.e, the starting and closing element should be in the same case. 
For example `<to>….</to>` is correct but `<to>…..</To>` is not correct and it will prompt an error.

## XML Comments
A comment is used to leave a note or to temporarily edit out a portion of XML code.

**Syntax for writing comment is: <!----Type comment--->**

1. comment can be placed anywhere except inside a tag and at the top or beginning of XML code.
1. It may not be nested one inside the another.
1. It is necessary to close the first comment before opening the next.

[Back to top](#Introduction-to-XML)

# XML Attributes

* Attributes are used to store data related to a specific element.
1. It consists of a name and a value separated by an equal sign.

For Example: <book name="Life is a journey">

1. Attribute is placed within the start tag only, after the name of the element, after a white space ---no comma, semicolon etc.
1. **Attribute names**- not within quotation mark (Case sensitive).
1. **Attribute value**- always within quotation (single or double).
1. Only one value for the same attribute in the same start tag.
* Similar to HTML, XML elements can have attributes.
* XML attributed must be quoted either in 'single' or "double quotes".

**For example**: A person's education can be specified using the `<person>` element as `<person>education="degree"</person` or `<person education='degree'>`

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
XML elements are represented by tags.|XML attribute values must be quoted.
Element names must be alphabetic or numeric character.| XML standard specifies element, may have multiple attributes along with unique attribute name.

[Back to top](#XML-Attributes)

# XML Namespaces

_XML Namespaces provide a method to avoid element name conflicts._

This XML carries HTML table information|This XML carries information about a table(furniture)
---|---
`<table>`|`<table>`
`<tr>`|`<name>Coffee Table</name>`
 `<td>Apples</td>`|`<width>80</width>`
`</tr>`|`<length>120</length>`
`</table>`|`</table>`

**The name conflicts can be solved using "prefix"**

Using prefix h|Using prefix f
---|---
<h:table>|<f:table>
<h:tr>|<f:name>Coffee Table</f:name>
<h:td>Apples</h:td>|<f:width>80</f:width>
</h:tr>|<f:length>120</f:length>
<h:/table|<f:/table>

* When using prefix in XML, a **namespaces** for the prefix must be defined.
* The namespace can be defined by an **xmlns** attribute in the start tag of an element.

* _The namespace declaration has the following syntax:_

1. Elements and attributes name along with namespace have exactly one colon.
1. Colon before text prefix name and colon after text element or attribute name.
1. Each and every prefix name is associated with one URI.
1. Prefix name associated with the same URI are in the same namespace.
1. Full qualified name including prefix, colon is called the **XML qualified name**.

xmlns:prefix="URI"

`<h:table xmlns:h="http://www.w3.org/TR/html4/">`

`<h:tr>`

`<h:td>Apples</h:td>`

`<h:td>Bananas</h:td>`

`</h:tr>`

`</h:table>`

`<f:table xmlns:f="https://www.w3schools.com/furniture">`

`<f:name>Coffee Table</f:name>`

`<f:width>80</f:width>`

`<f:length>120</f:length>`

`</f:table>`

## Uniform Resource Identifier (URI)

* A **Uniform Resource Identifier (URI)** is a string of characters which identifies an **Internet Resource**.
* The most common **URI** is the **Uniform Resource Locator (URL)** which identifies an **Internet Domain Address**.
### Namespaces in real use
* XSLT stands for Extensible Stylesheet Language Transformation.
* XSLT is a language that can be used to transform XML documents into other formats.
* The XML document is a document used to transform XML into HTML.
* The namespace "http://www.w3.org/1999/XSL/Transform" identifies XSLT elements inside an HTML document.
### xmlns attribute with XML namespaces
* Specify all XML namespaces within the root element. Specification given for the that element is valid for all element occurring within scope.

_The namespace declaration Syntax: xmlns:prefix_name="URI"._

<s:student xmlns:s="http://www.way2tutorial.com/some_url1"

 xmlns:res="http://www.way2tutorial.com/some_url2">

  <r:result>

    <r:name>Kevin</r:name>

    <r:sgpa>8.1</r:sgpa>  

    <r:cgpa>8.4</r:cgpa>    

  </r:result>

  <res:cv>

    <res:name>Kevin</res:name>  

    <res:cgpa>8.4</res:cgpa>    

  </res:cv>

</s:student>

[Back to top](#XML-Attributes)

# XML Schemas

1. Just like DTD (Document Type Definition), XML Schema describes the structure of an XML document.
1. XML Schema Definition (XSD), used to describe and validate the structure and the content of XML data. XML schema defined the elements, attributes and data types.

1. Schema element supports namespaces.
1. It is similar to a database schema that describes the data in a database.
1. An XML document with correct syntax is called "Well Formed".
1. An XML document validated against an XML schema is both "Well Formed" and "Valid".

_XML Schema is an XML-based alternative to DTD._

<xs:element name="note">

<xs:complexType>

  <xs:sequence>

    <xs:element name="to" type="xs:string"/>

    <xs:element name="from" type="xs:string"/>

    <xs:element name="heading" type="xs:string"/>

    <xs:element name="body" type="xs:string"/>

  </xs:sequence>

</xs:complexType>

</xs:element>

The Schema above is interpreted like this:

* `<xs:element name="note">` **defines the element called "note"**
* `<xs:complexType>` the "note" **element is a complex type**
* `<xs:sequence>` **the complex type is a sequence of elements**
* `<xs:element name="to" type="xs:string"> `**the element "to" is of type string (text)**
* `<xs:element name="from" type="xs:string">` **the element "from" is of type string**
* `<xs:element name="heading" type="xs:string"> `**the element "heading" is of type string**
* `<xs:element name="body" type="xs:string">` **the element "body" is of type string**

## XML Schemas are more powerful than DTD.

* XML schemas are written in XML.
* They are extensible to additions and they support data types.
* XML Schemas support namespaces.

### Why Use an XML Schema?

1. The XML files can carry a description of its own format with the use of XML schema.
1. Independent groups of people can agree on a standard for interchanging data.
1. Verifying data.
1. XML Schemas Support Data Types.

_One of the greatest strengths of XML Schemas is the support for data types:_

1. Easy to describe document content.
1. Easy to define restrictions on data.
1. Easy to validate the correctness of data.
1. Easy to convert data between different data types.
1. XML Schemas are using XML Syntax.

_Another great strength about XML Schemas is that they are written in XML:_

1. No need of learning a new language.
1. XML editor can be used to edit your Schema files.
1. Manipulate your Schemas with the help of XML DOM.
1. Transform your Schemas with the use of XSLT.

[Back to top](#XML-Tutorial-for-Beginners)







                                                    

