<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: helpers](#class-helpers)
  - [
helpers
](#helpers)
      - [new helpers()](#new-helpers)
    - [Methods](#methods)
      - [<static> convertFirstPathPart(path) → {ValidatedPath}](#static-convertfirstpathpartpath-→-validatedpath)
      - [<static> formatFirstPathPart(pathPart) → {String}](#static-formatfirstpathpartpathpart-→-string)
      - [<static> isEscaped(characterIndex, inputString) → {Boolean}](#static-isescapedcharacterindex-inputstring-→-boolean)
      - [<static> parsePath(validatedPath) → {Array}](#static-parsepathvalidatedpath-→-array)
      - [<static> validatePath(path) → {ValidatedPath}](#static-validatepathpath-→-validatedpath)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: helpers</h1>
<section>
<header>
<h2>
helpers
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="helpers"><span class="type-signature"></span>new helpers<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>helpers for jsocrud</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js">helpers.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js#L20">lineno 20</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="convertFirstPathPart"><span class="type-signature">&lt;static> </span>convertFirstPathPart<span class="signature">(path)</span><span class="type-signature"> &rarr; {<a href="ValidatedPath.html">ValidatedPath</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Convert the first path 'part' of a path into bracket notation</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>path</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>Path (e.g. foo[2].bar)</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js">helpers.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js#L71">lineno 71</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>ValidatedPath containing the correct path, firstPathPart
and pathRemainder</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="ValidatedPath.html">ValidatedPath</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="formatFirstPathPart"><span class="type-signature">&lt;static> </span>formatFirstPathPart<span class="signature">(pathPart)</span><span class="type-signature"> &rarr; {String}</span></h4>
</dt>
<dd>
<div class="description">
<p>Format a pathPart, returning it in bracket notation with previously unescaped
double-quotes now escaped</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>pathPart</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>Component of a jsocrud path to format in bracket notation</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js">helpers.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js#L50">lineno 50</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Formatted first path part (in bracket notation)</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">String</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="isEscaped"><span class="type-signature">&lt;static> </span>isEscaped<span class="signature">(characterIndex, inputString)</span><span class="type-signature"> &rarr; {Boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Look backwards from a position in a string to discern whether or not the character
at the given position is escaped.
Note: This does not look forward in the string from the given position, so be
mindful of cases where that will bite you in the ass (e.g. &quot;\\&quot; character at index 1)</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>characterIndex</code></td>
<td class="type">
<span class="param-type">Number</span>
</td>
<td class="description last"><p>Index of the character to check</p></td>
</tr>
<tr>
<td class="name"><code>inputString</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>Entire string to check</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js">helpers.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js#L31">lineno 31</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>True if the character is escaped else False</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="parsePath"><span class="type-signature">&lt;static> </span>parsePath<span class="signature">(validatedPath)</span><span class="type-signature"> &rarr; {Array}</span></h4>
</dt>
<dd>
<div class="description">
<p>Parse a validated path into components</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>validatedPath</code></td>
<td class="type">
<span class="param-type"><a href="ValidatedPath.html">ValidatedPath</a></span>
</td>
<td class="description last"><p>Validated path data</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js">helpers.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js#L151">lineno 151</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Path components</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="validatePath"><span class="type-signature">&lt;static> </span>validatePath<span class="signature">(path)</span><span class="type-signature"> &rarr; {<a href="ValidatedPath.html">ValidatedPath</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Validates the given path and converts the first path part to bracket notation if necessary</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>path</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>Path in an object (e.g. [&quot;foo&quot;][2].bar)</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js">helpers.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/v1.2/helpers.js#L122">lineno 122</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Validated path data</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="ValidatedPath.html">ValidatedPath</a></span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>