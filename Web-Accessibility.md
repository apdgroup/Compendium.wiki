## Content

* Font size should never go below the equivalent of `14px` and a base size of `16px` should be used in most cases.  When possible use relative units (such as percents or ems).
* (Level AA) Text needs to support a zoom of at least 200% without loss of content or functionality.
* Avoid using blinking text.  Any animated text should have a means of pausing (See Dynamic content).
* Pages should use only one `H1` tag with lower degree headings contained within headings of the next highest degree, without skipping heading levels:

        <!-- Good -->
        <h1>Welcome to my blog</h1>
        <h2>About my blog</h2>
        <h3>How I started my blog</h3>
        <h3>Who is it for?</h3>
        <h3>Where is it going?</h3>
        
        <!-- Bad -->
        <h1>Welcome to my blog</h1>
        <h4>It's a great blog</h4>
        <h1>About my blog<h1>
        <h4>How I started my blog</h4>

* Table elements have the following guidelines:
    1. Use the `caption` tag when able.
    2. Use `th` headings with the `scope` attribute to indicate which data cells they apply to.
    3. Avoid using absolute sizing on tables/cells.  Let the browser window determine the table width whenever possible.

            <table>
                <caption>Shelly's Daughters</caption>
                <tr>
                    <th scope="col">Name</th>
                    <th scope="col">Age</th>
                    <th scope="col">Birthday</th>
                </tr>
                <tr>
                    <th scope="row">Jackie</th>
                    <td>5</td>
                    <td>April 5</td>
                </tr>
                <tr>
                    <th scope="row">Beth</th>
                    <td>8</td>
                    <td>January 14</td>
                </tr>
            </table>

## Links / Navigation

* Navigation elements should be within a `<nav>` tag or inside a element with the ARIA role `navigation`:

        <!-- Use the HTML5 Nav tag -->
        <nav class="main-nav">
            <ul>
                <li><a href="link.html">Link One<a/></li>
                <li><a href="link.html">Link Two<a/></li>
            </ul>
        </nav>
        
        <!-- Or at lest use the ARIA role -->
        <ul class="main-nav" role="navigation">
            <li><a href="link.html">Link One<a/></li>
            <li><a href="link.html">Link Two<a/></li>
        </ul>

* "Skip Navigation" links should be provided as the first link within the page.  This will allow keyboard uses get to the main content without having to tab through the navigation on every page.

        <body>
        <a href="#maincontent" class="skip">Skip to main content</a> 
        <!-- [ page header and navigation -->
        <main id="maincontent">
        <h1>Heading</h1>
        <p>This is the first paragraph</p>
        
* "Skip Navigation" links can be made invisible to users not using the keyboard by add CSS to only showing it on `active` / `focus` / `hover`.
        
        .skip {
            position: absolute;
            top: -1000px;
            left: -1000px;
            height: 1px;
            width: 1px;
            text-align: left;
            overflow: hidden;
        }

        a.skip:active, a.skip:focus, a.skip:hover {
            left: 0; 
            top: 0;
            width: auto; 
            height: auto; 
            overflow: visible; 
        }

* Content links like "Read More", "View All" and "Click Here" need to give the full context to what they are linking to.  If possible use a descriptive link text, example: "View all latest articles".  If the design doesn't not allow for it then use text only available to screen readers.
        
        <!-- bad, doesn't give any context -->
        <a href="detail.html">Read More</a>
        
        <!-- full descriptive link -->
        <a href="details.html">Read more about us</a>
        
        <!-- hidden description in link (Founation or Bootstrap) -->
        <a href="detail.html"><span class="sr-only">About Us </span>Read More</a>

* The above is also true for links that are just visual, such as icons.

        <a href="edit.html"><i class="fa fa-pencil-square-o" aria-hidden="true"></i><span class="sr-only">Edit profile details</span></a>
        
* The `tabindex` attribute can be used control how the tab key will navigate through the site.  However it should only be used when it is 100% necessary.

        <!-- A vaule of 1 or greater: re-orders the tab navigation.  Avoid using this! -->
        <button tabindex="3">Third tab button</button>
        <button tabindex="2">Second tab button</button>
        <button tabindex="1">First tab button</button>
        
        <!-- A value of 0: adds non-tab elements to the tab key navigation -->
        <div tabindex="0">You can now select this element with the tab key</div>
        
        <!-- A value of -1: removes the element from the tab navigation -->
        <a href="#" tabindex="-1">You can't select this element with the tab key</a>

* Do not set the CSS `outline` value to `0` or `none`.  This is used by keyboard users to show what elements are currently selected.  Styles for hover effects should also in most cases be applied to focus.

        /* This is BAD, don't do it! */
        :focus { outline: 0; }
        
        /* This is good */
        a:hover, a:focus { color: blue; }
        

* All links must be a minimum size that makes them easy to click on and be spaced from other links.

## Images

* All images must have an `alt` attribute.  Any text in the images should be within the `alt` attribute.
		
		<!-- descriptive Alt attribute on an image -->
		<img src="welcome.png" alt="Welcome to our site">
		
		<!-- images used for decoration with no function/information should use empty Alt attributes -->
		<img src="pattern.jpg" alt="">
		
* If a large ammount alternative text is needed then a link to a document can be provide in the `longdesc` attribute.  Note however this is not globally standard, so the linked document should be accessible elsewhere in the page.

		<img src="flags.jpg" alt="Flags of the United Kingdom" longdesc="flags.htm">
		<a href="flags.htm">Flags of the United Kingdom</a>
	
*  Imagines that are self-contained unit of content (such as graphs and diagrams) should be defined in a `figure` tag with descriptive text in a nested `figcaption` tag.  These images don't need the `alt` attribute.

		<figure>
			<img src="acme.jpg">
			<figcaption>Acme Corporation</figcaption>
		</figure>

* (Level AA) If a visual presentation can be made using text alone then do not use an image.  Logos are exempted.


## Forms

* All fields in a form should have a corresponding `label` tag.  The label needs to have a `for` attribute that matches the fields `ID`.

		<label for="name">Name</label>
		<input id="name" type="text" name="textfield">

* If there is no space for a visible label then use the `aria-label` attribute.

		<input type="text" name="search" aria-label="Search keyword">
		<button type="submit">Search</button>

* If an extended description is needed then use the `aria-describedby` attribute.
		
		<button aria-describedby="options-desc">Open Calendar</button>
		<p id="options-desc">
			This calendar shows all your selected booking dates.  You can edit your bookings here.
		</p>
		
* Use the `fieldset` tag to group together fields checkbox and radio options.  Include a `legend` tag with a description for the grouping.

		<fieldset>
			<legend>Choose a shipping method:</legend>
			<input id="overnight" type="radio" name="shipping" value="overnight">
			<label for="overnight">Overnight</label><br>
			<input id="twoday" type="radio" name="shipping" value="twoday">
			<label for="twoday">Two day</label><br>
			<input id="ground" type="radio" name="shipping" value="ground">
			<label for="ground">Ground</label>
		</fieldset>
		
* Validation errors must provide informative feedback messages.  Do not only use colour to indicate errors.  Fields that have errors should have the attribute `aria-invalid="true"`.
		
		<label for="username">Username</label>
		<input type="text" name="user" id="username" value="John" aria-describedby="user-desc" aria-invalid="true">
		<span id="user-desc" class="error">Error: That username is already taken.</span>

## Dynamic content

* Elements that hold content that will dynamically change should use the ARIA `live` attribute.  In most cases this should have the value of `polite`, meaning that the user will only be informed of the change once they are idle.  The live attribute can also have the value `assertive`, though this should be used in rare cases like error messages.

        <div class="chat-log" role="log" aria-live="polite"></div>

* Buttons and other inputs that control dynamic content should use the `aria-controls` attribute to indicate which sections of the page they control.

        <button aria-controls="results">Load results</button>
        <div id="results"></div>
        
* Any content or functionality that is loaded in via JavaScript needs to have a non-Javascript alternative, or if not possible then at minimum it should fail gracefully.

        <h2>Search results</h2>
        <div class="show-results" aria-live="polite">
            <noscript>Sorry, you search results can't be displayed due to your browser not supporting JavaScript.</noscript>
        </div>

* Use the ARIA live role `status` on loading messages.  An update will be given whenever the contents of the message changea, including hide/show.

        <div class="loading-status" role="status" aria-live="polite"></div>
        
        <script>
            // jQuery example
            var $loadingStatus = $('.loading-status');
            $.ajax({
                url: 'ajax/request',
                beforeSend: function() {
                    $loadingStatus.html('Loading');
                },
                error: function() {
                    $loadingStatus.html('Error loading data');
                },
                success: function() {
                    $loadingStatus.html('Success');
                }
            });
        </script>

* Content that updates dynamically for more than 5 seconds must provide the ability to pause, stop, or hide that dynamic content. If a pause or hide link is provided, ensure that it is available in an accessible way.        
* For displaying content in modals/lightboxes/popups these requirements must be followed:
    1. Use the `dialog` ARIA role
    2. Label the dialog properly with ARIA attributes such as `labelledby` and `describedby`.
    3. The dialog needs at least one focusable control, such as "Close", "OK" or "Cancel" buttons.  When the dialog is opened the keyboard foucs needs to switch to the first of these controls.
        
            <div id="update-dialog" role="dialog" aria-labelledby="dialogTitle" aria-describedby="dialogDesc">
                <h2 id="dialogTitle">Your personal details were successfully updated</h2>
                <p id="dialogDesc">You can change your details at any time in the user account section.</p>
                <button aria-controls="update-dialog">Close</button>
            </div>
        
        
## Tools and Resources

### WCAG documentation

* [W3C WCAG 2.0 Guidelines](https://www.w3.org/TR/WCAG20/)
* [WebAIM](http://webaim.org/)
* [WCAG 2.0 checklists](https://www.wuhcag.com/wcag-checklist/)
* [WCAG 2.0 tutorial](http://www.oneguidelineaday.com/)
* [ Australian government accessibility web guide](http://webguide.gov.au/accessibility-usability/accessibility/)

### Online Tools

* [Wave web accessibitlity evaluation tool](http://wave.webaim.org/)
* [WebAIM Contrast checker](http://webaim.org/resources/contrastchecker/)
* [Juicy Studio Readability test](http://juicystudio.com/services/readability.php)

### Downloads

* [Vischeck, simulates colorblind](http://www.vischeck.com/)
