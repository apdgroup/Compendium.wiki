
# Front-end Wiki			 
 
#### This document contains guildelines and code snippets for the client technology practice of APD interact

---
              
## General
* We encourage readability over file-size saving (Whitespace and comment helps readability)
* We use server-side or build process such as grunt or Gulp to automatically minify the clients-side files
* HTML markup must be tested against the [W3C validator](http://validator.w3.org). (We don't guarantee code 100% W3C compliance)
* JavaScript must be passed by [JSLint](http://www.jslint.com)
* Code indentation should be done using four space which is equivalent to 'soft tabs'
* No uppercase and space in file and folder names, use hyphens instead
* Choose plugins that support the browsers in scope and make sure it is not depreciated
* Code and design with accessibility, page speed, progressive enhancement and maintainability in mind

---

## Browser Support

| Browsers | Supported versions |
| -------- | ------------------ |
| Chrome | Last Two Versions |
| Firefox | Last Two Versions |
| Safari | Last Two Versions |
| Opera | Last Two Versions |
| Mobile Safari | Last Two Versions |
| IE Mobile | Last Two Versions |
| Internet Explorer | Versions 9+ |
| Android Browser | Versions 2.3+ |

---
            
## Libraries often used in projects

| Name | Developer(s) | Description | Website | Cheatsheet |
| ---- | ------------ | ----------- | ------- | ---------- |
| __jQuery__ | jQuery Team | DOM manipulation | [jquery.com](https://jquery.com/) | [HTML](http://oscarotero.com/jquery/) |
| __Foundation 5.5__ | ZURB | Responsive framework | [foundation.zurb.com](http://foundation.zurb.com/sites/docs/v/5.5.3/) | [HTML](https://sudheerdev.github.io/Foundation5CheatSheet/) |
| __Foundation 6.0__ | ZURB | Responsive framework | [foundation.zurb.com](http://foundation.zurb.com/sites/docs/) |  |
| __Modernizr__ | Faruk Ateş | HTML5/CSS3 feature detection | [modernizr.com](https://modernizr.com/) | [HTML](http://ricostacruz.com/cheatsheets/modernizr.html) |
| __Bower__ | Twitter and GitHub contributors | Client-side Package management | [bower.io](http://bower.io/) | [PDF](http://www.truelab.eu/cheatsheets/truelab_bower_cheatsheet.pdf) |
| __Grunt__ | Contributors | JavaScript task runner | [gruntjs.com](http://gruntjs.com/) | [PDF](http://jessewarden.com/archives/node-bower-grunt-cheat-sheet-v1-jessewarden.com.pdf) |
| __Font Awesome__ | Dave Gandy | Icon toolkit | [fortawesome.github.io](http://fortawesome.github.io/Font-Awesome/) | [HTML](https://fortawesome.github.io/Font-Awesome/cheatsheet/) |
| __Slick Carousel__ | Ken Wheeler | Carousel plugin | [kenwheeler.github.io/slick](http://kenwheeler.github.io/slick/) | - |

---

## Machine setup

| Tool | Installer |
| -------- | ------------------ |
| Ruby v2.0.0+ | [rubyinstaller.org](http://rubyinstaller.org) |
| Node v4.3.2+ | [nodejs.org](https://nodejs.org/en/download/) |
| Npm | Npm is bundled with Node |
| Compass | `npm install -g compass` |
| Bower | `npm install -g bower` |
| Yeoman | `npm install -g yo` |
| MAMP | [mamp.info/en/](https://www.mamp.info/en/) |

---

## HTML
* A proper Doctype which triggers standards mode in your browser should always be used

        <!-- HTML5 Doctype -->
        <!doctype html>

* All markup should be delivered as UTF8 as it is the most friendly for internationalisation (The meta charset tag
should always be included before the title tag)

        <!-- HTML5 Character Encoding -->
        <meta charset="UTF-8">

* Add the viewport meta tag to ensure proper rendering on mobile devices

        <!-- Ensure touch zooming -->
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <!-- If you need to disable zooming capabilities (meaning users are only able to scroll) 
        implement the viewport meta tag as follow instead -->
        <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, userscalable=no">    

* Always prevent IE compatibility                
      
        <!-- IE10 does not support plugins, such as Flash, in Metro mode.
        Prompt users to switch to "Desktop Mode" in IE10 Metro -->
        <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1,requiresActiveX=true">
        <!-- Disable link highlighting upon tap in IE10 -->
        <meta name="msapplication-tap-highlight" content="no" />
        <!-- Kill IE6's pop-up-on-mouseover toolbar for images that can interfere with certain -->
        <meta http-equiv="imagetoolbar" content="false">
                 
* All styles must be separated from content (No inline styling)                

        <!-- BAD -->
        <p style="color:blue;">Some text</p>
		
        <!-- BETTER: Apply a style to the HTML in a CSS file  -->
        <link rel="stylesheet" type="text/css" href="style.css" />
        <p class="blue">Some text</p>
                 
* Avoid using behavioural markup in HTML (No inline JavaScript)
                 
        <!-- BAD -->
        <input type="text" name="date" onchange="validateDate()" />
		
        <!-- BETTER: document.getElementById('date-js').onchange = validateDate; -->
        <input type="text" name="date" id="date-js" />    
  
* All element tags must be in lowercase   
* Minimise unnecessary DOM depth in your page (Minimising browser reflow and helping code readability)

        <!-- OK -->
        <article>
          <div>
            <div>
              <div>
                <h1>My title</h1>
                <p><span>My paragraph...</span></p>
              </div>
            </div>
          </div>
        </article>
		
        <!-- BETTER -->
        <article>
          <h1>My title</h1>
          <p>Lorem ipdum...</p>
        <article>

* Avoid scaling image in HTML
* Make favicon.ico small (preferably under 1kb)
* Keep all JavaScript includes at the bottom of the HTML as much as possible – just before the closing body tag (there is some exception such as mordenizr.js which need to be loaded before the DOM in order to work)
* All element tags must be closed
* All img element must have an alt attribute which must be filled in double quotes around attributes
* `href` must be the first attribute in a link element and should never be empty (add a # sign when you don't know the path)

        <a href="#" title="...">...</a> 

* Use actual p elements for paragraph delimiters as opposed to multiple br tags
* Input element must have a label element associated with a for attribute
        
        <form action="#">
          <label for="male">Male</label>
          <input id="male" type="radio" name="gender" value="male">
        </form>

---

## WAI-ARIA
* Use WAI-ARIA landmark roles to help screen reader users understand and navigate a page – e.g.

		role="banner"
		role="complementary"
		role="conteninfo"
		role="form"
		role="main"
		role="navigation"
		role="search"

* Use WAI-ARIA form attribute top help screen reader users to use forms - e.g.

		required="true"
	
* Use live regions to inform screen reader users of dynamic text changes – e.g.

		<div aria-live="polite" aria-atomic="true">...</div>
		
* Follow the [WAI-ARIA 1.0 Authoring practices](http://www.w3.org/TR/wai-aria-practices/) when implementing JavaScript widgets such as sliders, tooltips and tab panels.

PS: Keep the [HTML5 feature accessibility](http://www.html5accessibility.com) support in mind.

		
---

## CSS
* Selector names must be in lowercase
* Avoid using IDs
* Do not use `!important` declaration!
* There is a space after the colon – e.g.

        width: 100%;

* Short declaration form must be use when possible – e.g.

		/* LONG FORM */ 
		body { 
			background-attachment: fixed; 
			background-color: #ffffff; 
			background-image: url(...); 
			background-position: right top; 
			background-repeat: repeat-x; 
			border-color: #336699; 
			border-style: solid; 
			border-width: 1px; 
			margin-bottom: 0px; 
			margin-left: 5px; 
			margin-right: 5px; 
			margin-top: 10px; 
			font-family: georgia,"times new roman",serif; 
			font-size: 14px; 
			font-weight: bold; 
			line-height: 1.2em; 
		}

		 /* SHORT FORM */ 
		 body { 
			 background-color: #fff url(...) repeat-x fixed right top; 
			 border: 1px solid #369; 
			 margin: 10px 5px 0; 
			 font: bold 14px/1.2em georgia,"times new roman",serif; 
		 }
		 
* Properties must be ordered alphabetically – e.g.

		body { 
			background-color: #fff; 
			font-size: 2em; 
			height: 100%; 
			width: 100%; 
		}
		
* Use CSS sprites generously. Arranging the images in the sprite horizontally as opposed to vertically usually results in a smaller file size (We like using the a called [SpriteMe](http://spriteme.org/))
* When using transparent PNG as a repeated background image, make sure the image size is larger than 1x1 pixels – e.g. 2x2 pixels
* Preferably use `px` as the unit of measurement to define font size (Since IE6 is over and IE7 support resizing pixel based text, we don't need to use `em` in this purpose anymore) – e.g.

		/* OK */ 
		body { 
			font-size: 0.813em; 
		} 

		/* MORE UNDERSTANDABLE */ 
		body { 
			font-size: 13px; 
		}
		
* Preferably use `em` as the unit of measurement to define line-height  (It is preferred because it doesn't inherit a percentage value of its parent element, but instead is based on a multiplier of the font-size) –e.g.

		/* BAD (Equivalent to 13px font-size and 20px line-height, but only if the browser default text size is 16px) */ 
			body { 
			font-size: 0.813em; 
			line-height: 1.25em; 
		} 

		/* EASIER */ 
		body { 
			font-size: 13px; 
			line-height: 1.5; /* 13 * 1.5 = 19.5 ~ Rounds to 20px */
		}


* We encourage using the @font-face approach when implementing custom Font – e.g.

		@font-face { 
			font-family: 'MyFontFamily'; 
			src: url('myfont-webfont.eot'); /* IE9 Compat Modes */ 
			src: url('myfont-webfont.eot?iefix') format('eot'), /* IE6-IE8 */ 
			url('myfont-webfont.woff') format('woff'), /* Modern Browsers */ 
			url('myfont-webfont.ttf') format('truetype'), /* Safari, Android, iOS */ 
			url('myfont-webfont.svg#svgFontName') format('svg'); /* Legacy iOS */ 
			font-weight: normal; 
			font-style: normal; 
		}

* We encourage using the SCSS syntax over the SASS one as SCSS encourage proper nesting.
* When using a CSS preprocessor syntax, nest selectors only when necessary.
* Modularize your SCSS for better maintainability and redability.
* Each @import statement import one SCSS file. – e.g.		

		/* SETTINGS */ 
		@import "settings/helpers"; 
		@import "settings/icon-font"; 
		@import "settings/mixins"; 
		@import "settings/reset";
		@import "settings/variable"; 

		/* PAGE LAYOUT/STRUCTURE */ 
		@import "layout/content"; 
		@import "layout/footer"; 
		@import "layout/header"; 
		@import "layout/grid"; 
		@import "layout/navigation"; 
		@import "layout/sidebar"; 

		/* COMPONENT */ 
		@import "component/carousel"; 
		@import "component/map"; 
		@import "component/pagination"; 
		@import "component/thumbnail";


PS: Make use of the CSS Selectors Level 3 as it introduces a whole new very helpful set of [CSS Selectors](http://www.w3.org/TR/css3-selectors/#selectors), also keep the [CSS Browsers compatibility](http://caniuse.com/) in mind.
		
---

## CSS (Naming convention)
We believe in the benefit of using a variant of the RSCSS (Reasonable Standard Cascading Style Sheets) approach.
The RSCSS is a variant of the [BEM methodology](https://en.bem.info/method/). RSCSS rely on having 4 blocks ideology: __elements__, __components__, __layouts__ and __variants__.

* A __layout__ element is made to structure the page and define an area, it is sometime associated with a grid system – e.g.

		/* It must be named with a word or more and separated by a dash as well as prefixed by the word "layout"  */	
		.layout-header { } /* The website header area */ 
		.layout-main-content { } /* The main content area */ 
		.layout-featured-content { } /* The featured content area */
		.layout-footer { } /* The website footer */
		
* A __component__ is an individual piece of the UI/functionality – e.g.

		/* It must be named with two words or more separated by a dash  */
		.search-form { } /* A search form */
		.article-card { } /* A news article card */
		.shopping-card { } /* A shopping card */
		
* __Components__ may have style variants – e.g.

		/* Their classes will be prefixed by a dash  */
		.article-card { 
			&.-wide { /*...*/ } 
			&.-short { /*...*/ } 
			&.-disabled { /*...*/ } 
		} 
		.search-form { 
			&.-compact { /*...*/ } 
			&.-prefixed { /*...*/ }
		}
		
* An __element__ is a small part of a component – e.g.

		/* It doesn't have to be named otherwise it must be named with one word or concatenated without dashes  */
		.article-link { 
			.title { /*...*/ } 
			.count { /*...*/ } 
			.firname { /*...*/ } 
			.lastname { /*...*/ } 
		} 
		.vote-button { 
			.title { /*...*/ } 
			.up { /*...*/ } 
			.down { /*...*/ } 
			.count { /*...*/ }
			p { /*...*/ }
		}

* __Elements__ may have style variants – e.g.

		/* Their classes will be prefixed by a dash (-)  */
		.shopping-card { 
			.title { 
				&.-small { /*...*/ } 
				&.-large { /*...*/ } 
			} 
		}

PS: This naming convention must be compromised when using a framework that rely on a different convention. - e.g. Boostrap relayed.		
		
---

## JavaScript

* Use [strict](http://www.w3schools.com/js/js_strict.asp) coding style `"use strict"`;
* Use single quotes around attributes – e.g.
	
		// BAD
		document.getElementById("date-js");
		
		// BETTER 
		document.getElementById('date-js');

* Configuration variables and constant variable should be tidy at the top of the file.
* Use single var pattern when possible

        // OK
        var foo = 'Data'; 
        var bar;
        var baz = 'Extra data';

		// BETTER 
		var foo = 'Data', 
            bar, 
            baz = 'Extra data';

* Use [camel case](https://en.wikipedia.org/wiki/CamelCase) to name variables.  Make sure the variable name is long enough to be descriptive, but not too long – e.g.

		// BAD
		var a = ['apple', 'orange', 'pear'],
		    user_age = 38,
		    username = 'Dady Cool';
		
		// GOOD
		var fruits = ['apple', 'orange', 'pear'],
		    userAge = 38,
		    userName = 'Dady Cool';

* [Boolean variables](https://en.wikipedia.org/wiki/Boolean_data_type) name should be prefixed by the keyword 'is' – e.g.

        // BAD
        var nameValid = true;

        // GOOD
        var isNameValid = true;
          
* [Constant variables](https://en.wikipedia.org/wiki/Constant_(computer_programming) name should be in uppercase and work seperated by an underscroe – e.g.

        // BAD
        var emailFolder = 'emails';

        // GOOD
        var EMAIL_FOLDER = 'emails';

* Don't change a variable type after initial declaration  – e.g.

		// Don't so this
		var myString = 'This is a string'; 
		myString = 50;

* Short form must be used when possible – e.g.		

		var lunch = new Array(); 
		lunch[0]='Dosa'; 
		lunch[1]='Roti'; 
		lunch[2]='what the heck is this?';

		// SHORT FORM 
		var lunch = ['Dosa', 'Roti', 'what the heck is this?'];
		
		------------
	
		x = x + y 
		x = x - y 
		x = x * y 
		x = x / y 
		x = x % y

		// SHORT FORM 
		x += y 
		x -= y 
		x *= y 
		x /= y
		x %= y
		
		------------
		
		if(variable == false){...}
		
		// SHORT FORM 
		if(!variable){...}
		
		------------
		
		var direction; 
		if(x > 100){ 
			direction = 1; 
		} 
		else { 
			direction = -1; 
		}

		// SHORT FORM 
		var direction = (x > 100) ? 1 : -1;
		
		------------
		
		if (variable1 !== null || variable1 !== undefined || variable1 !== '') { 
			var variable2 = variable1; 
		}
		
		// SHORT FORM 
		var variable2 = variable1 || '';
		
		------------
		
		'myString'.charAt(0); // Return 'm'
		
		// SHORT FORM 
		'myString'[0]; // Return 'm'
		
		------------
		
		if (variable == 'value1'){ 
			/* ... */
		} 
		else if (variable == 'value2'){ 
			/* ... */
		} 
		else if (variable == 'value3'){ 
			/* ... */
		} 
		else {
			/* ... */
		}
		
		// BETTER TO USE SWITCH STATEMENT TO HANDLE MULTIPLE CONDITION
		switch (variable) { 
			case: 'value1': 
				/* ... */
				break; 
			case: 'value2': 
				/* ... */
				break; 
			case: 'value3': 
				/* ... */
				break; 
			default: 
				/* ... */
				break; 
		}
		
* Minimize global variable (Generally one is a good number for your application namespace)
* Caching length in a variable during loops improve the speed – e.g.
		
		// OK 
		var names = ['George', 'Ringo', 'Paul', 'John']; 
		for(var i=0; i<names.length; i++){ 
			doSomethingWith(names[i]); 
		}

		// BETTER 
		var names = ['George', 'Ringo', 'Paul', 'John']; 
		for(var i=0, j=names.length; i<j; i++){ 
			doSomethingWith(names[i]); 
		}
		
* Make use of 'try-catch' to prevent errors from displaying to the user
		
		try { 
			// Block of code to try 
			nonExistentFunction(); 
		} catch (error) { 
			document.write('An error has occurred... ' + error); 
		} finally { 
			// block of code to be executed regardless of the try / catch result 
		}
		
* Make use of the [documentFragment](https://developer.mozilla.org/fr/docs/Web/API/Document/createDocumentFragment) when possible instead of repeating single DOM node injection (improve memory efficiency and minimise browser reflow) – e.g.

		// Create the fragment 
		var frag = document.createDocumentFragment();
		
		// Create numerous elements 
		for(var i = 0; i < 100; i++){ 
			var list = document.createElement('li');
			li.innerHTML = 'List item number ' + i; 
			frag.appendChild(li); 
		}
		
		//Add the fragment node called 'frag' to a DOM element 
		Document.getElementsByTagName('ul').appendChild(frag);
		
* Make use of `console.time()` and `console.timeEnd()`.  It is a fast and easy way to perceived JavaScript performance) – e.g.

		// Comparing two functions 
		var iterations = 1000000;
		
		console.time('Function #1'); // Function #1: log start timestamp 
		for(var i = 0; i < iterations; i++ ){ 
			functionOne(); 
		}; 
		console.timeEnd('Function #1') // Function #1: log end timestamp
		
		console.time('Function #2'); // Function #2: log start timestamp 
		for(var i = 0; i < iterations; i++ ){ 
			functionTwo(); 
		}; 
		console.timeEnd('Function #2') // Function #2: log end timestamp
		
		// Console Output: 
		// Function #1: 17059.242ms 
		// Function #2: 799.880ms
		
We don't encourage to use [CoffeeScript](http://coffeescript.org/) for any development. Instead a well structured JavaScript code with proper object oriented structure gives us similar flexibility and has a lower learning curve than CS has.


## JavaScript (Code organisation and concepts)

* Make use of the [module design pattern](http://addyosmani.com/resources/essentialjsdesignpatterns/book/#detailmodule), and object literal notation.
  * We encourage to use the Revealing Module Pattern which is useful if you require specific properties or methods to be private
  * We encourage to use the module using Object Literal notation which make scoping easy and mostly used if you don't require specific properties or methods to be private).
* Learn further about module pattern here – e.g.

		// A USE CASE OF THE REVEALING MODULE PATTERN 
		var myRevealingModule = (function () { 
			var privateVar = 'Thomas', 
				publicVar = 'Hey there! ', 
				privateFunction = function () { 
				console.log('Name is ' + privateVar ); 
			}, 
				publicSetName = function (strName) { 
				privateVar = strName; 
			}, 
			publicGetName = function () { 
				privateFunction(); 
			}; 
			return { 
				setName: publicSetName, 
				greeting: publicVar, 
				getName: publicGetName 
			}; 
		})(); 
		
		// Outputs: Name is Thomas 
		myRevealingModule.getName(); 
		
		// Overwrite: privateVar='Thomas' by privateVar='Peter' 
		myRevealingModule.setName('Peter'); 
		
		// Outputs: Name is noe Peter 
		myRevealingModule.getName(); 
		
		-------------
		
		// A USE CASE OF OBJECT LITERAL NOTATION 
		var module = { 
			myProperty: 'someValue', 
			myConfig: { 
				useCaching: true, 
				language: 'en' 
			},
			saySomething: function () { 
				console.log('Hello! '); 
			},
			// output a value based on the current configuration 
			reportMyConfig: function () { 
				console.log('Caching is: ' + ( this.myConfig.useCaching ? 'enabled' : 'disabled')); 
			},
			// override the current configuration 
			updateMyConfig: function (newConfig) { 
				if (typeof newConfig === 'object') { 
					this.myConfig = newConfig; 
					console.log( this.myConfig.language ); 
				} 
			}
		};
		
		// Outputs: Hello! 
		module.saySomething(); 
		
		// Outputs: Caching is: enabled 
		module.reportMyConfig();
		
		// Outputs: fr 
		module.updateMyConfig({ 
			language: 'fr', 
			useCaching: false 
		});
		
		// Outputs: Caching is: disabled 
		module.reportMyConfig();

* To enforces a sense of organization in both your JavaScript and your HTML we encourage using the extended version of the ["DOM-based Routing"](http://www.paulirish.com/2009/markup-based-unobtrusive-comprehensive-dom-ready-execution/) technic created by Paul Irish in 2009 and [extended](https://viget.com/inspire/extending-paul-irishs-comprehensive-dom-ready-execution) by Jason Garber in 2010 (Used for refresh page situations only) – e.g.		

		// JS 
		var SITENAME = SITENAME || {}
		
		SITENAME = { 
			common : { 
				init : function(){...) // application-wide code 
			},
			articles : { 
				init : function(){...}, // controller-wide code 
				show : function(){...} // action-specific code 
			},
			contact : { 
				init : function(){...}, // controller-wide code 
				geolocate : function(){...}, // action-specific code 
				mapping : function(){...} // action-specific code
			}
		}
		
		UTIL = { 
			exec: function( controller, action ) { 
				var ns = SITENAME, //Rename it with your constructor 
					action = ( action === undefined ) ? 'init' : action;
				if (controller !== '' && ns[controller] && typeof ns[controller][action] == 'function') { 
					ns[controller][action](); 
				}
			},
			init: function() {
				var body = document.body, 
					controller = body.getAttribute('data-controller'), 
					action = body.getAttribute('data-action');
				UTIL.exec('common'); 
				UTIL.exec(controller); 
				UTIL.exec(controller, action);
			}
		};
		
		// fire off UTIL.init 
		body.onload = UTIL.init; 
		// or rely on jQuery's $(document).ready() to do it 
		// $(document).ready(UTIL.init);

--------
		
		<!—- HTML: A page with this body tag: --> 
		<body data-controller="articles" data-action="show">
		
		<!— Would load these functions in this order --> 
		SITENAME.common.init(); 
		SITENAME.articles.init(); 
		SITENAME.articles.show();
		
PS: We will probably rely on an [MV*](https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller) framework for single page apps such as [Angular](https://angularjs.org/), [Knockout](http://knockoutjs.com/), [Backbone](http://backbonejs.org/), [Ember](http://emberjs.com/) to name just a few.

---

## jQuery

* Let Google host jQuery for you (Decreased latency and get a better caching) – e.g.

		<script src="//ajax.googleapis.com/ajax/libs/jquery/1.11.2/jquery.min.js" ></script> 
		
* It is preferable to use short form to declare the jQuery document ready event – e.g.
		
		// LONG FORM
		$(document).ready(function(){...}); 
		
		// SHORT FORM 
		$(function(){...}); 
		
		// BETTER (short form + handling conflics with other libraries such as Prototype) 
		(function($){ 
			$(function(){...}); 
		})(jQuery); 

* All variables that are used to store or cache jQuery objects should have a name prefixed with a $
* Always cache your jQuery selector returned objects in variables for reuse – e.g.

		var $myDiv = $('.myDiv');  
		$myDiv.on('click', function(){...}); 

* Avoid using the element type in your selector and don't use universal `*` selectors  – e.g.

		// SLOW 
		var $products = $('div.products'); 
		
		// FASTER 
		var $products = $('.products'); 
		
		// SLOW 
		$('.container > *'); 
		
		// FASTER 
		$('.container').children(); 
		
		// SLOW 
		$('.container p'); 
		
		// FASTER 
		$('.container').find('p'); 

* Use string concatenation and append outside of loops  (Improving memory efficiency and minimising browser reflow) – e.g.

		// SLOW 
		var $myList = $('#list');
		for(var i = 0; i < 10000; i++){ 
			$myList.append('<li>' + i + '</li>'); 
		}
		
		// FASTER 
		var $myList = $('#list'), 
			list = ''; 
		for(var i = 0; i < 10000; i++){ 
			list += '<li>' + i + '</li>'; 
		} 
		$myList.html(list); 
		
		// EVEN FASTER 
		var $myList = $('#list'), 
			array = [];  
		for(var i = 0; i < 10000; i++){ 
			array[i] = '<li>' + i + '</li>'; 
		} 
		$myList.html(array.join('')); 
		
		// THE FASTEST 
		// Use of DocumentFragment, see JavaScript section above

* We advice to detach any existing element to work with them ([detach](http://learn.jquery.com/performance/detach-elements-before-work-with-them/) only work from jQuery 1.4). e.g.

		// SLOW 
		var $myList = $('.list-container').find('ul'); 
		// ...lots of things happening with $myList 
		$myList.appendTo('.list-container'); 
		
		// FASTER 
		var $myList = $('.list-container').find('ul'); $myList.detach(); 
		// ...lots of things happening with $myList 
		$myList.appendTo('.list-container'); 

* Don't act on absent elements – e.g.

		// BAD (jQuery will run three functions before it realizes there's nothing in the selection) 
		var $mySelection = $('.nosuchthing'); 
		$mySelection.slideUp(); 
		
		// GOOD 
		var $mySelection = $('.nosuchthing'); 
		if ($mySelection.length) { 
			$mySelection.slideUp(); 
		}

* Avoid using anonymous functions (They're difficult to debug, maintain, test, or reuse) – e.g.		

		// OK 
		$('.myLink').on('click', function(){...}); 

		// BETTER 
		var myLinkClickHandler = function (){...}  
		$('.myLink').on('click', myLinkClickHandler); 

		// OK 
		$(function() { 
			$('.magic').on('click', function() { 
				$('.yayeffects').slideUp(function () { 
					// ... 
				});
			});
			$('.happiness').on('load',url + ' #unicorns', function () { 
				// ... 
			}); 
		}); 

		// BETTER 
		var PI = { 
			onReady: function () { 
				$('.magic').on('click', PI.candyMtn); 
				$('.happiness').on('load', PI.url + ' #unicorns', PI.unicornCb ); 
			}, 
			candyMtn: function () { 
				$('.yayeffects').slideUp(PI.slideCb); 
			}, 
			slideCb: function () {...}, 
			unicornCb: function () {...}, 
			url: function () {...} 
		}; 
		
		$(PI.onReady);
		
* Avoid mixing CSS with jQuery – e.g.

		// BAD 
		$('.mydiv').css({'color': 'red', 'font-weight':'bold'}); 
		
		// BETTER 
		$('.mydiv').addClass('error'); 
		
		
* Avoid using `.getJson()` or `.get()`, instead use the `$.ajax()` form
* Avoid using HTTP requests on HTTPS sites. Prefer schemaless URLs (leave the protocol http/https out of your URL)
* Avoid putting request parameters in the URL, use data object setting instead – e.g.
		
		// LESS READABLE 
		$.ajax({ 
			url: 'something.html?param1=test1&param2=test2', 
		});
		
		// MORE READABLE 
		$.ajax({ 
			url: 'something.html',  
			data: {param1: 'test1', param2: 'test2'} 
		});

* Rather than defining behavior inside every Ajax request, you can bind Ajax events to DOM elements just like you would bind other events. – e.g.
		
		// Setting up a loading indicator using Ajax Events 
		$('.loading-indicator').ajaxStart(function() { 
			$(this).show(); 
		}).ajaxStop(function() { 
			$(this).hide();
		});
		
Full list of Ajax events [here](http://api.jquery.com/Ajax_Events/)