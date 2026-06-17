###### Concept

# Dedicated `References` section with entries to link to in README.md files

* README files are usually meant to be informative, but concise

* Using clickable references helps to solidify and contextualize what is said while leaving details to referenced external sources

* Collecting these references with informative titles as an overview at the end of the document improves transparency and readability by saving a reader from having to call the reference itself to see if it might be necessary to call it for immediate understanding of the part in README where it is referred

*[hh lohmann &lt;hh.lohmann@gmail.com&gt;](mailto:hh.lohmann@gmail.com?subject=readme-references)*

<!-- see https://hh-lohmann.github.io/github-readme-pages-switch -->
<p align="center" id="github_readme_pages_switch" style="display:none;">
  <b><i>This page may be displayed more optimal in its
  <a href="https://hh-lohmann.github.io/readme-references">GitHub Pages view</a>
  </i></b>
</p>


## Synopsis

```md

  ... see [latest surveys by ...authors...](#authors-title "see References") for details ...

  ## References

  ### ...authors...: ...title...
    * ...short description / contextualization...
    * <...https://url-for-source...>
```


## Parameters

### Section title: `## References`
Secion header / marking the section begin
  * Note that this will render only a line marked as heading, not a real structural section (see [Details](#details))
  * The "References" section should be at the end of the Markdown document, i.e. logically after the "real" contents. This also eases styling (see [Details](#details)).
    * Possible footers or similar parts following the document content should be realized by a template applied at rendering the Markdown to HTML or by [HTML blocks](#github-flavored-markdown-html-blocks "see References") (with awareness of the [Disallowed Raw HTML extension](#github-flavored-markdown-disallowed-raw-html-extension "see References") that is active in GitHub repo view, but not e.g. on GitHub Pages)

### Section entries: `### ...authors...: ...title...
Entries under [section header "References"](#section-title--references)
  * The actual references
  * The wording of the string for `...authors...: ...title...` is arbitrary, may be especially only a title
    * Should of course be informative but short
    * Must be unique to serve as a link target
  * List items (`*`) below the reference's heading express its properties:
    * `* ...short description / contextualization...`
      * Optional: a short description for the reference or a contextualization, i.e. for what purpose / in which sense the reference is used in the current document
    * `<...https://url-for-source...>`
      * The URL for a reference given as a pure URL embedded in `< >` what triggers Markdown's ["Automatic Links"](#markdown-automatic-links "see References"), i.e. rendering clickable URLs
      * Multiple URL lines are possible if the same resource is available under different URLs - this may help to clarify that different URLs are the same source

### Referring to a reference: `[...](#ref "see References")`
Existing references are referred to by [Markdown links](#github-flavored-markdown-links) to a reference's ID that is derived from the reference's `...authors...: ...publication...` heading (see [Examples](#examples) and [Details](#details))
  * The link title `"see References"` following the reference's id (separated by a space) is optional, but may be helpful for readers for a quick understanding of the link's purpose



## Examples

```md

  ...

  You should always keep in mind that not everything
  [what GitHub added](#github-flavored-markdown-spec "see References")
  is in Markdown's [original specification](#markdown-syntax-documentation "see References").

  ...

  ## References

  ### GitHub Flavored Markdown Spec
    * GitHub's extended [Markdown](#markdown-syntax-documentation)
      version that sets the bias for common
      Markdown interpreters
    * <https://github.github.com/gfm/>

  ### Markdown Syntax Documentation
    * The original Markdown specification by its inventor
      John Gruber
    * <https://daringfireball.net/projects/markdown/syntax>
```


## Demo

Current page ([source code](https://hh-lohmann.github.io/readme-references/README.md))


## Caveats

  * Do not change heading level to achieve a specific layout - this may work only under restricted circumstances and spoil automated processes elsewhere
    * See "Styling" under [Details](#details)

  * Make sure to give each reference an appropriate name to become a unique link target (see [Details](#details))


## Details

  * Entries in the "References" section - the references - are stated as headings of level 3 (`###`) so that usual Markdown interpreters adhering to GFM ([GitHub Flavored Markdown](#github-flavored-markdown-spec "see References")) should render them as an H3 HTML element with an id derived from the literal heading that can be used for links to them in text.
    *  Modern editors like VS Code help you to refer to existing references via auto completion, e.g. following a link marker like `[link](`, typing `#` should a trigger of possible link targets in the current file.

  * Styling
    * Note that Markdown interpreters usually do not render something like structural sections, so parts like a reference entry that is optically and logically a child of the "References" section will be rendered as a sibling
    * Markdown interpreters should render `## References` as an H2 HTML element with id "references" and References entries as H3s, so that using a CSS [subsequent sibling combinator](#mdn-subsequent-sibling-combinator "see References") like `h2#references ~ h3 { display: list-item; font-size: 1.1em; margin: 0 0 0 1em; }` may result in a preferred styling
      * Check for CSS options of your Markdown interpreter
      * Note that GitHub repo view does not support CSS, but the GitHub Pages view of the same repo does


## License

  * Creative Commons CC-BY 4.0 (see [LICENSE.txt](LICENSE.txt))


## References

### GitHub Flavored Markdown Spec
  * GitHub's extended [Markdown](#markdown-syntax-documentation "see References") version that sets the bias for common Markdown interpreters
  * <https://github.github.com/gfm/>

### GitHub Flavored Markdown: Disallowed Raw HTML (extension)
  * contradicts [HTML blocks](#github-flavored-markdown-html-blocks)
  * <https://github.github.com/gfm/#disallowed-raw-html-extension->

### GitHub Flavored Markdown: HTML blocks
  * contradicted by [Disallowed Raw HTML](#github-flavored-markdown-disallowed-raw-html-extension)
  * <https://github.github.com/gfm/#html-blocks>

### GitHub Flavored Markdown: Links
  * <https://github.github.com/gfm/#links>

### Markdown Syntax Documentation
  * The original Markdown specification by its inventor John Gruber
  * <https://daringfireball.net/projects/markdown/syntax>

### Markdown: Automatic Links
  * <https://daringfireball.net/projects/markdown/syntax#autolink>

### MDN: Subsequent-sibling combinator
 * <https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/Subsequent-sibling_combinator>


<!-- see https://hh-lohmann.github.io/html-endspacer -->
<p id="endspacer" title="Endspacer - helps to align scrolling and positioning link targets | Click (touch) to jump to page top" align="center"><a href="#top"><img alt="Endspacer: './markdown-assets/endspacer.png' missing - see https://hh-lohmann.github.io/html-endspacer" src="./markdown-assets/endspacer.png" height="1000" width="100%"><br>[top]</a></p>
