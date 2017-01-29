## Build a Custom Theme

### Getting Started

* Download or fork or clone this repository locally.
* Run `npm install` within the directory (you'll need to have [node.js](http://nodejs.org/) installed).
* Add build options:
  * Open up your editor, then copy and paste the following code into it:

    ```js
    {
      "color"     : "#4183C4",
      "image"     : "url(data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGQAAABkAgMAAAANjH3HAAAACVBMVEUaGhohISElJSUh9lebAAAB20lEQVRIx4XWuZXDMAwE0C0SAQtggIIYoAAEU+aKOHhYojTrYP2+QfOW/5QIJOih/q8HwF/pb3EX+UPIveYcQGgEHiu9hI+ihEc5Jz5KBIlRRRaJ1JtoSAl5Hw96hLB1/up1tnIXOck5jZQy+3iU2hAOKSH1JvwxHsp+5TLF5MOl1/MQXsVs1miXc+KDbYydyMeUgpPQreZ7fWidbNhkXNJSeAhc6qHmHD8AYovunYyEACWEbyIhNeB9fRrH3hFi0bGPLuEW7xCNaohw1vAlS805nfsrTspclB/hVdoqusg53eH7FWot+wjYpOViX8KbFFKTwlnzvj65P9H/vD0/hibYBGhPwlPO8TmxRsaxsNnrUmUXpNhirlJMPr6Hqq9k5Xn/8iYQHYIuQsWFC6Z87IOxLxHphSY4SpuiU87xJnJr5axfeRd+lnMExXpEWPpuZ1v7qZdNBOjiHzDREHX5fs5Zz9p6X0vVKbKKchlSl5rv+3p//FJ/PYvoKryI8vs+2G9lzRmnEKkh+BU8yDk515jDj/HAswu7CCz6U/Mxb/PnC9N41ndpU4hUU7JGk/C9PmP/M2xZYdvBW2PObyf1IUiIzoHmHW9yTncliYs9A9tVNppdShfgQaTLMf+j3X723tLeHgAAAABJRU5ErkJggg==)",
      "tiled"     : true,
      "attach"    : "scroll",
      "hidePopup" : true,
      "webkit"    : false
    }
    ```

  * Make the desired modifications to these settings. See the Build Options section for more details.
  * Save that file into the Quora-Dark root directory as `build.json`.
  * These options allow you to customize the quora dark build.
* Now run `grunt` to build your custom file.
* The file will be named as follows `quora-dark-{color}.build.css`.
* Open the newly created file and copy &amp; paste the contents into your browser's Stylish editor.

### Build Options

#### color
* Add your desired base color.
* This value can any value css color (hex, rgb, or hsl).
* Any non-alphanumeric characters will be replaced when added to the build file name.

#### image
* Add any image url or base64 encoded image; it must be wrapped within a `url()`.
* Please refer to the [[Image]] wiki page for specifics on getting around the Content Security Policy.
* Set this to `none` for no image.

#### tiled
* When `true`, the background image is set to repeat `repeat auto left top`.
* When `false`, the background image is centered & resized `no-repeat cover center top`.

#### attach
* When set to `"scroll"` the background image is set to scroll with the page.
* When not set to scroll, the background image will be fixed.

#### hidePopup
* When `true` this will include css to hide the text selection popup.
* When `false` the text selection popup will not be affected.

#### webkit (previously chrome)
* When `false`, the resulting css file will include the outer `@-moz-document ... { ... }` wrapper for Firefox.
* When `true`, the resulting css file will not include the outer wrapper to make it easier to copy &amp; paste the style into the webkit Stylish editor.
* Note: This option is ignored when building a style to be added to userstyles.org.

### Grunt tasks
* All tasks create a css file within the repository's root directory.

#### Grunt (default)
* Run `grunt` to build the custom theme using the `build.json` settings.
* This is similar to the way that userstyles.org builds the style from your selections, except you'll need to manually copy &amp; paste the file contents into the browser's stylish editor.
* This method simply removes the requirement of using the userstyles.org site.

#### Grunt clean
* Run `grunt clean` to run the [`perfectionist`](https://github.com/ben-eb/perfectionist) script and reformat the css. The script will:
  * Wrap selectors at 80 characters.
  * Reindent the css.
  * Remove extra carriage returns.

#### Grunt minify
* Run `grunt minify` to build your custom theme using the `build.json` settings, then minify the css.
* The main issues with doing this are:
  * **Pasting this style into the Chrome editor (maybe all webkit editors) will truncate the style, so this method is not useful**.
  * In Firefox, you will be limited to not being able to easily find & edit the style to customize it even further, within the stylish editor.

#### Grunt user
* Run `grunt user` to create a style that can be directly copy & pasted into the https://userstyles.org/styles/104706 style.
* Editing of the userstyles.org site styles is currently reserved for the [owners](https://github.com/orgs/StylishThemes/teams/owners) of the StylishThemes organization.

#### Grunt usermin
* Run `grunt usermin` to create a style that can be directly copy & pasted into the https://userstyles.org/styles/104706 style.
* Note: This minified css appears to work on userstyles.org without any issues, but when the user tries to view the css there ("Show CSS" toggle), it gets truncated (horizontally).

#### Grunt watch
* Adds a watch task to the quora-dark.css file.
