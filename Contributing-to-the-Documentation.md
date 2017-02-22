If you would like to add to the general documentation, Extras (Snippets + Modules) documentation and tutorials then please use the following as a guide:

### Headlines

In general if you want to create a page or add information to an existing page, headlines need to be nested as:

* H2 - Main section heading
* H3 - Sub-heading

**Note:** H1 is declared by the system and shouldn't be used within the page content

### Sectioning

HTML "section" and "article" are not required and as such shouldn't be used

### Tables

Tables when used should use the following set-up:

    <table>
      <thead>
        <tr>
          <th></th>
          <th></th>
          <th></th>
          <th></th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td></td>
          <td></td>
          <td></td>
          <td></td>
        </tr>
      </tbody>
    </table>

If headers are not used, the following applies:

    <table>
      <tbody>
        <tr>
          <td></td>
          <td></td>
          <td></td>
          <td></td>
        </tr>
      </tbody>
    </table>

### Code / Code Blocks

Code can be displayed in two ways: using HTML "pre" or "code" tags

In general, "code" is used inline whereas "pre" is used for blocks of code.

When creating snippet calls, php code, css etc. the code elements need to be changed to their entity numbers. This is to ensure that Evo doesn't run the code that is on the page.

If for example a call is made to Ditto, to demonstrate a call and Ditto is installed, Evo will run the call and not render the code, it will where possible render the output to the page. This is why certain elements need to be changed.

Please use the following table, element to the left, with its number to the right:

<table>
  <tr>
    <td>&#33;</td>
    <td>&amp;#33;</td>
    <td>&#96;</td>
    <td>&amp;#96;</td>
  </tr>
  <tr>
    <td>&#64;</td>
    <td>&amp;#64;</td>
    <td>&#61;</td>
    <td>&amp;#61;</td>
  </tr>
  <tr>
    <td>&#43;</td>
    <td>&amp;#43;</td>
    <td>&#126;</td>
    <td>&amp;#126;</td>
  </tr>
  <tr>
    <td>&#91;</td>
    <td>&amp;#91;</td>
    <td>&#93;</td>
    <td>&amp;#93;</td>
  </tr>
  <tr>
    <td>&#123;</td>
    <td>&amp;#123;</td>
    <td>&#125;</td>
    <td>&amp;#125;</td>
  </tr>
  <tr>
    <td>&#40;</td>
    <td>&amp;#40;</td>
    <td>&#41;</td>
    <td>&amp;#41;</td>
  </tr>
</table>

When creating a code block, you need to surround it using a "pre" tag, for example:

    <pre class="brush: xml"></pre>

Brushes ("brush: xml") that can be used are:
- php
- xml
- jscript

So an example ditto call could be something like this:

    <pre class="brush: xml">&#91;&#33;Ditto? &amp;parents&#61;&#96;5&#96; &amp;extenders&#61;&#96;summary&#96;&#33;&#93;</pre>

Which is then rendered on the page as:

    [!Ditto? &parents=`5` &extenders=`summary`!]

### Miscellaneous Elements

Lists: "ol" + "ul" can be used

Warning (Yellow / Beige):

    <div class="warning"></div>

Information / Tip (Blue)

    <div class="info"></div>

Advanced Tip (Purple)

    <div class="note"></div>

Error (Red) - can be used on various elements

    <span class="error"></span>
    <div class="error"></div>
    <code class="error"></code>