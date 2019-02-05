# Hugo Templates

The [Hugo][hugo] static site generator uses Google’s [Go][golang] programming language (also known as Golang) to compile HTML files. This theme repository is designed as a submodule to be added to the `/theme/` directory of a Hugo installation.

For more information about installing Hugo with this theme as a submodule, see the main site [README][main-readme] file.

Official [Hugo documentation][hugo-docs] outlines how to [create a theme][creating] and templating basics.

## Content Management

### File Structure

### 

## HTML

Learn more about HTML from the [Mozilla Developer Network][mdn-html]

### Symantic Markup

Avoid using `<div>` tags when a sematic HTML5 element is available, like `<header>`, `<main>`, `<nav>`, `<article>`, `<section>`, `<aside>`, or `<footer>`.

Similarly, only use elements for their intended purpose.

Alternate nesting `<article>` and `<section>` tags to preserve the implicit outline structure.

### Self-Closing Elements

Forego the trailing slash on self-closing elements.

**Correct**: 
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

**Incorrect**: 
```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

### Attributes and Tags

Use the HTML5 doctype
**Correct**: 
```html
<!DOCYTPE html>
```

**Incorrect**: 
```html
<!doctype html>
```

Only use valid HTML elements. All tags should be written in lowercase.

### Quotes and Text Separators Within Values

Use double quotes `"` `"` for HTML attributes.

Do not widow attributes. All attributes should have a value, and all attribute values should be descriptive of the _Manual_ content or feature they are facilitating.

Do not orphan attribute values. Only add attributes and values that are actually referenced in stylesheets and scripts.

When an attribute value is represented by two or more words, use an underscore `_` to space words in `data-`, `id`, and `name` attributes but a hyphen `-` in `class` and other attributes.

**Correct**: 
```html
<header id="site_header" class="site-header">
```

**Incorrect**: 
```html
<header id=site-header class=site_header>
```

### Indentation and Line Length

Indentation should follow the DOM tree. Use four spaces, not tab characters.

Individual lines of code should aspire to be shorter than 80 columns, but never longer 120 columns.

If indentation inhibits polite line length, consider migrating the code block to an intuitive Hugo [partial template][partials].

[creating]: https://gohugo.io/themes/creating/
[golang]: https://golang.org/
[hugo]: https://gohugo.io/
[hugo-docs]: https://gohugo.io/documentation/
[main-readme]: https://github.com/reubenlillie/manual/blob/master/README.md
[mdn-html]: https://developer.mozilla.org/en-US/docs/Web/HTML
[partials]: https://gohugo.io/templates/partials/