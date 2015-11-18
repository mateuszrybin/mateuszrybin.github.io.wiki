bitcoin.org is designed in a way that makes it easy to add pages and redesign existing pages or components. To do it you need to know how the website is constructed. 

But before going further lets explain why its designed this way. If you for example want to redesign the homepage, on a normal website you will need to read the stylesheet and figure out which styles belongs where. Problem is that you want to add something to the page and something weird happens. You maybe used the same class name as some other object or the global rules are interfering. 

bitcoin.org is tottly module when it comes to the design. The very few global rules that are applied you can find in _site.less file. So when you create a new page you know that no style is applied. There are no weird surprises. But if you are not a webdesigner you can easily add all the styles or even make it custom where you can request surent part of the styles, like the *title styles*.

There are two design modes:

- **Static Design Mode** - This mode deals with headers, footer and other *components*. You will work inside _less/components(css) and _includes/layout/components(html) folders. In this mode you design components that are injected into the _layouts/base.html file.

- **Dynamic Design Mode** - This mode deals with pages. You add or redesign page inside _templates and add css style files to _less/content folder. 


## Static Design Mode

### Add a new header
1. Add a file to \_includes/layout/components/ with the name header_[aGoodName].html
2. Add a file to \_less/components/ with the same name, just end with .less
3. Change the line in class="site_header" inside _layouts/base.html to point to your new header.

### Rules in Static Mode
- You are not allowed to write any global css rules.
- Use em's or rem's, don't use pixels.
    - For borders and font-size its allowed to use pixels. 
- Don't use ID. Use class instead.
- Name all classes this way: `header_[aGoodName]--menu--list--item`

##