## Parsing errors should be fixed

The most important rule, as far as CSS Lint is concerned, is to ensure there are no parsing errors in the CSS. Parsing errors usually mean you mistyped a character and caused the code to become invalid CSS. These errors may cause the browser to drop a property or an entire rule. Parsing errors are always presented as errors by CSSLint, the most important issues to fix. 

## Possible Errors

The following rules point out potential errors in your CSS.

* [[Beware of box model size]]
* [[Require properties appropriate for display]]
* [[Disallow duplicate properties]]
* [[Disallow empty rules]]
* [[Require use of known properties]]
* [[Avoid un-anchored hovers ]]

## Compatibility

The following rules flag for compatibility problems across browsers and browser settings.

* [[Disallow adjoining classes]]
* [[Disallow box-sizing]]
* [[Require compatible vendor prefixes]]
* [[Require all gradient definitions]]
* [[Disallow negative text-indent]]
* [[Require standard property with vendor prefix]]
* [[Require fallback colors]]
* [[Disallow star hack]]
* [[Disallow underscore hack]]
* [[Bulletproof font-face]] (new in v0.9.10)

## Performance

The following rules are aimed at improving CSS performance, including runtime performance and overall code size.

* [[Don't use too many web fonts]]
* [[Disallow @import]]
* [[Disallow selectors that look like regular expressions]]
* [[Disallow universal selector]]
* [[Disallow unqualified attribute selectors]]
* [[Disallow units for zero values]]
* [[Disallow overqualified elements]]
* [[Require shorthand properties]]
* [[Disallow duplicate background images]]

## Maintainability & Duplication

These rules help to ensure your code is readable and maintainable by others.

* [[Disallow too many floats]]
* [[Don't use too many font-size declarations]]
* [[Disallow IDs in selectors]]
* [[Disallow !important]]

## Accessibility

These rules are designed to pick out possible accessibility issues.

* [[Disallow outline:none]]

## OOCSS

These rules are based on the principles of OOCSS.

* [[Disallow qualified headings]]
* [[Headings should only be defined once]]

## Translation
* [Read these Rules in Korean](https://github.com/hyunchulkwak/csslint/wiki/%EA%B7%9C%EC%B9%99)