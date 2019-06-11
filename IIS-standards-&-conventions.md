# Coding conventions

## WordPress/PHP

Here we always stick to [WordPress' own recommendations](https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/ ).

### Securing input and output data

“Filter on input, escape on output” is the motto which we should always follow. [The WordPress documentation](https://developer.wordpress.org/themes/theme-security/data-sanitization-escaping/) is clear about this.

#### Input filtering

We try to collect all input data at the top of the file or function that is using the data, there they should be sanitized and placed in new variables. We never run any functionality on, for instance, $_GET variables unless it's a function used for sanitizing the data. This: my_custom_function( $_GET['name'] ) is not allowed – the data need to be sanitized and placed in a variable before we do anything else with it.

    // https://developer.wordpress.org/reference/functions/sanitize_text_field/
    $san_title   = sanitize_text_field( $_POST['title'] );
    $san_website = sanitize_text_field( $_POST['website'] );
    $san_email   = sanitize_email( $_POST['email'] );

    // http://php.net/manual/en/function.intval.php
    $san_id      = intval( $int );

    // https://codex.wordpress.org/Function_Reference/absint
    $san_id      = absint( $int ); // Sanera negativa integer-värden

#### Escaping output data

“Escape on output” means that the last thing we do before outputting data or writing it to the database is "escaping" it. It doesn't matter if the data is already filtered input data – it should always be escaped.

    // Examples of WordPress built in escape functions
    echo esc_html( $title );
    echo esc_url( $website );

Note: built in WordPress functions such as the_title() doesn't need escaping, that is handled by WordPress.

## Javascript

We use [Airbnb´s Javascript styleguide](https://github.com/airbnb/javascript).

Instead of a full (bloated) framework we recommend sticking to the following libraries:

| Name | URL | Type |
| -----|-----|--------- |
| lazysizes | https://github.com/aFarkas/lazysizes | Lazy loading |
| fetch | (native, with polyfill) | HTTP Requests |
| Keymaster | https://github.com/madrobby/keymaster | Keyboard events |
| Delegated Events | https://github.com/dgraham/delegated-events | Delegated events |
| Hyperapp | https://github.com/jorgebucaran/hyperapp | Component library/Virtual DOM (1kb alternative to React) |
| Core JS | https://github.com/zloirock/core-js | ES6/ES7 features (use with babel) |
| Siema | https://pawelgrzybek.github.io/siema/ | Slide/Carousel lib |
| Ladda | https://github.com/hakimel/Ladda | Button spinners |
| Animate.css | https://github.com/daneden/animate.css | Animations |
| Frappe Charts | https://github.com/frappe/charts | Charts |

## CSS

- SCSS
- Atomic
- BEM

## HTML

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

### Other good reads  
  - https://make.wordpress.org/core/handbook/best-practices/coding-standards/html/
  - http://codeguide.co/#html

## Accessibility

We believe the internet is for everyone. Therefore we try and make our sites as accessible as possible.

- Follow [webbriktliner's](https://webbriktlinjer.se/riktlinjer/?filter=on&guidelineorder=a&freetext-filter=&query-vlwebb-priority%5B%5D=3&query-vlwebb-priority%5B%5D=4&query-vlwebb-priority%5B%5D=5&query-vlwebb-wcag%5B%5D=304&query-vlwebb-wcag%5B%5D=305&query-vlwebb-target%5B%5D=279 "Webbriktlinjer") guidelines for A and AA compliant code
- Start with low hanging fruit and a priority of 1-2-3 in that order.
- Read up on [WCAG 2.1 guidelines](https://webbriktlinjer.se/riktlinjer/1-utga-fran-wcag-2-1-niva-aa/ "WCAG 2.1")
- Test the site using a screenreader
- Test the site by navigating using the keyboard only
- Make sure of the following:
    - Semantics, use the right element for the right thing. Clickable elements must be ```<a>``` or ```<button>```, not ```<div>``` or ```<span>```. In special cases ```role="button"``` may be used.
    - The entire site must be accessible using the keyboard only. Closed panels like drop down menus or modal layers should not be accessible before they're opened. Once they're opened, elements outside should not be accessible until the panel is closed. Return focus to the initially clicked element once the panel is closed. Use focus trap for this behaviour.
    - Use ```role``` and ```WAI-ARIA``` attributes to emphasise the role of the element, to describe how an element is supposed to be interacted with, how elements are updated in the background, the status of elements (e.g. open/closed) etc.
    - Make sure the contrast level between the text and the background is AA compliant. Tool to test this: https://webaim.org/resources/contrastchecker/
    - Do not use text in images
    - All images should have an alt-attribute describing the image e.g. "Picture of person holding a smartphone". This does not comply to background images or decorative elements.
    - Skip to navigation and skip to content navigation must be present

# Other conventions

## URL´s

 - Only lowercase letters in folder structures and filenames, never use example.com/MY_FOLDER/index.php or example.com/camelCase.php.
 - Only use [a-z], [0-9] and [-_.] in folder structures and filenames, never use example.com/webbstjärnan/kurs, 0-9-åringar.html. But of course IDN domains such as webbstjärnan.se are fine.
 - Use rather [-] than [_] in URL´s, folder structures and filenames.

## Git commit messages

 - Describe your changes in imperative mood, e.g. "make xyzzy do frotz" instead of "[This patch] makes xyzzy do frotz" or "[I] changed xyzzy to do frotz", as if you are giving orders to the codebase to change its behavior.
 - Try to commit only "one change" to keep the commits small. If you have to use the word "and" in your commit message you probably did too many changes in one commit.
 - Treat your commits as separate entities. So if you would delete an old commit, the surrounding commits' messages would still make sense.