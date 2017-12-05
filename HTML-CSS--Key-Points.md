1. 1. For repetition consider li element(list)
1. 2. Margin: outside box/container-space
1. 3. Padding: Inside box/container-space
1. 4. Element which has default padding/margin: ul, li, ol, dl
1. Block level element: has default structure,appears once in a line 
1. Inline element foes along with the text
1. Block level element can't reside inside inline element
1. 5. Use * selector for resetting all element properties
1. 6. padding/margin format:  padding/margin: 5px 5px 5px 5px; //top right bottom left
1. 7. Aligning block level elements horizontally use- display: inline-block;
1. 8. Aligning block level elements horizontally use- float: left/right/none;. Always make all the siblings to float: left if elements needs to be aligned left properly and make parent container overflow as hidden.
1. 9. Use "text-align:center;" for parent selectors (make sure the children selectors have value (display: inline-block;)
1. 10. Use span only for few words.
1. 11. form action="http://ihome.ust.hk/~rossiter/cgi-bin/show_everything.php"  - tells which file will call on action perform(Submit)
1. 12. method="get" : used only for small texts, value gets passed in url
1. 13. method="post": used for large text in pages, value does not get passed in url
1. 14. input type="button" - normal button while input type="submit" is submit button
1. 15. HTML5 form element: 
1. input type="number"
1. input type="date"
1. input type="time"
1. input type="color"
1. input type="range"
1. 16. If you use the POST method, you will see nothing.
1. If you use the GET method when submitting the form, you will see everything you submitted by the form in the QUERY_STRING and the REQUEST_URI.
1. 17. Create circle using css: add width and height as same. and set border-radius 50%
1. 18. Precedence which tells which rule will apply first for CSS:
1. a. style selector(inline-style ie. <div style="color:red">
1. b. id selector(#myId{})
1. c. class selector(.myClass{})
1. d. element selector(a{} ,div{})

## CSS
While writing CSS class is preferable than id for reuse purpose
em is the relative size unit. 1 em means same font size as of default(body- font size)
Style closest to element takes priority
e.g: inline style takes higher priority than the internal/external css style
line-height is relative to the font-size. line-height:1.2 means 1.2 times of font size gap between two lines

**Pseudo selector**
Pseudo Class(single colon): section p:first-child{} - refers selection of first child of paragraph under section
Pseudo element(double colon): p::first-letter{}- refer first character/letter of all the paragraphs
a:visited{}
a:hover{}
***
**Gradient:**
background-image: linear-gradient(start color,end color)
e.g: background-image:linear gradient(#ffffff,#999999)
For left to right: background-image:linear gradient(to right,#ffffff,#999999)
***
**Opacity and Transparency:**
***
**CSS Layout Model**
Margins- whitespace around an element,
Padding - space between content and border,
Border around an element
Never add fixed height
Width and height can only be added on block level element
With no positioning applied- content of document flow in source order as in the html
**Float:** allows element to flow around each other,text wrapping around image,create columns in layout. Float requires
clearing to stop the element from further floating up
Can't add top /bottom margin for inline element
To clear the float you can add another div after the one which uses float. Add clear:left/right/both for added new div
We can utilize the clear fix for this:

`.class:after{content:"";display:table;clear:both}`
***
**Box Sizing:** Even if we add padding box size will remain same.
e.g `box-sizing:border-box`
_For applying box-sizing universal_
`*,*:before,*:after {box-sizing:inherit}`
***
### CSS positioning:
position:relative - creates outer container to position other element 
position : absolute- means position w.r.t relative block
position: static means will be positioned w.r.t browser frame
position: fixed means will be positioned at specified coordinate 
z-index:1 - the higher number z index element will appear in front of lower number z index

### #CSS wrapping and size:
1. Always provide outer page wrapper width
2. Preferred way of defining outer container width is fluid(%)
3. Don't forget to clear float from parent container if child is using float by :overflow: hidden;
#### HTML -5- Canvas
<canvas> tag is used to draw graphics, on the fly, via scripting (usually JavaScript)
getContext() method returns an object that provides methods and properties for drawing on the canvas
fillStyle	Sets or returns the color, gradient, or pattern used to fill the drawing
strokeStyle	Sets or returns the color, gradient, or pattern used for strokes
shadowColor	Sets or returns the color to use for shadows
shadowBlur	Sets or returns the blur level for shadows
shadowOffsetX	Sets or returns the horizontal distance of the shadow from the shape
shadowOffsetY	Sets or returns the vertical distance of the shadow from the shape

createLinearGradient()	Creates a linear gradient (to use on canvas content)
createPattern()	Repeats a specified element in the specified direction
createRadialGradient()	Creates a radial/circular gradient (to use on canvas content)
addColorStop()	Specifies the colors and stop positions in a gradient object