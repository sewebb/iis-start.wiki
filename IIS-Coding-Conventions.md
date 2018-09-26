### WordPress/PHP

Here we always stick to [WordPress' own recommendations](https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/ ). 

### Javascript

We use [Airbnb´s Javascript styleguide](https://github.com/airbnb/javascript).

### CSS

- SCSS
- Atomic
- BEM

### HTML

In general, we try to keep the amount of HTML to a bare minimum and not to put HTML in other files than HTML- or PHP-files. We keep track of the current HTML5 standards and try to stick to them.

 - Always use double qoutes. `<a href="http://example.com/" title="Description Here">Example.com</a>`
 - Indent using tabs.
 - All elements and attributes is written using lowercase letters.
 - For elements without a closing tag, a slash is not needed. `<br>`
 - No unnecessary placeholder value is needed. `<option value="#" selected>`
 - The type attribute is not needed for `<style>` and `<script>`.
 - Always try to write HTML elements using the following atttribute order:
    - class
    - id, name
    - data-*
    - src, for, type, href, value
    - title, alt
    - role, aria-*

#### Other good reads  
  - https://make.wordpress.org/core/handbook/best-practices/coding-standards/html/
  - http://codeguide.co/#html

## Other conventions

### URL´s

 - Only lowercase letters in folder structures and filenames, never use example.com/MY_FOLDER/index.php or example.com/camelCase.php.
 - Only use [a-z], [0-9] and [-_.] in folder structures and filenames, never use example.com/webbstjärnan/kurs, 0-9-åringar.html. But of course IDN domains such as webbstjärnan.se are fine.
 - Use rather [-] than [_] in URL´s, folder structures and filenames.