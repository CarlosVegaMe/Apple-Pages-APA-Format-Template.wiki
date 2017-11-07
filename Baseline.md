# Baseline
This guide goes over downs and falls of super and subscripts in apple, and provide additional alternatives such as unicode symbols (`mc²=e`) and useful tips.

### Example 1, using baseline styles (Super/SubScript)
<img src="img/ex2.png" style="height: 200px;"/>


In this image, FreeSerif is compared to Times New Roman, both using SuperScripts. Using baseline change in Pages has downs and ups. However, the downside is the important caveat. If the style is changed to text style twice, then all of the work will be lost. A second caveat is that the typography does not align horizontally and most likely changes depending on the font type. Thus, making the second example an alternative.

### Examples of Unicode
<img src="img/ex1.png" style="height: 200px;"/>

In this image, FreeSerif is compared to Times New Roman, both using Unicode SuperScripts. Unicodes are the better alternative. In these examples, the FreeSerif aligns equally vertically and horizontally. However this is not true for Times New Roman. The last downfall is that not all unicode symbols exist as super or subscripts.

# Unicode
## Unicode – Method 1
<img src="img/Unicode2.png" style="height: 400px;"/>


The simplest method to add unicodes is by using Apple's Emoji & Symbols Character Viewer. To view the toolbar use the `^⌘Space` or select on your menu the following:  

<code>Menu Bar > Edit > Emoji & Symbols ^⌘Space</code>

<img src="img/Unicode3.png" style="width: 100%;"/>

The window above will appear. In the search field type `superscript` or `subscript`, this will result with numbers and symbols. Place your curser where the symbol is desired within the text, on the Character Viewer, click on the symbol (twice if needed).


## Unicode – Method 2
<img src="img/Unicode1.png" style="height: 300px;"/>

The second method creates rules for symbol and text substitution. In simple, rules can be created where, if one types `A^2`, following a space, this text will be converted to `A²`. This is handy if this is needed for multiple baseline characters.

First you will want to open preferences in Apple Pages' by pressing `⌘,` together or by selecting the following in your menu:

<code>Pages > Preferences</code>

<img src="img/Unicode5.png" style="width: 100%;"/>

Next you will want to open the `Auto-Correction` tab and individually add each rule using the Character Viewer as shown in Method 1. My personal preference in text that is replaced follows the syntax of `_numberOrLetterSymbol` for subscripts and `^numberLetterSymbol` for Superscripts.
