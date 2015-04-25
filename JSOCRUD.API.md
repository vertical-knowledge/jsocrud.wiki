<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Class: jsocrud](#class-jsocrud)
  - [
jsocrud
](#jsocrud)
      - [new jsocrud()](#new-jsocrud)
    - [Methods](#methods)
      - [<static> get(object, path, defaultReturnValue) → {Object|Array|String|Boolean|Number}](#static-getobject-path-defaultreturnvalue-→-object|array|string|boolean|number)
      - [<static> insert(object, path, value) → {Object}](#static-insertobject-path-value-→-object)
      - [<static> parsePath(validatedPath) → {Array}](#static-parsepathvalidatedpath-→-array)
      - [<static> remove(object, path) → {Object}](#static-removeobject-path-→-object)
      - [<static> set(object, path, value) → {Object}](#static-setobject-path-value-→-object)
      - [<static> validatePath(path) → {String}](#static-validatepathpath-→-string)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: jsocrud</h1>
<section>
<header>
<h2>
jsocrud
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="jsocrud"><span class="type-signature"></span>new jsocrud<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>jsocrud module</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js">jsocrud.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L7">lineno 7</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="get"><span class="type-signature">&lt;static> </span>get<span class="signature">(object, path, defaultReturnValue)</span><span class="type-signature"> &rarr; {Object|Array|String|Boolean|Number}</span></h4>
</dt>
<dd>
<div class="description">
<p>Gets the value from the given object at the given path</p>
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
<td class="name"><code>object</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Object from which data is to be retrieved</p></td>
</tr>
<tr>
<td class="name"><code>path</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>Path in the object where the desired data exists - Example: [&quot;foo&quot;][2].bar</p></td>
</tr>
<tr>
<td class="name"><code>defaultReturnValue</code></td>
<td class="type">
<span class="param-type">Object</span>
|
<span class="param-type">Array</span>
|
<span class="param-type">String</span>
|
<span class="param-type">Boolean</span>
|
<span class="param-type">Number</span>
</td>
<td class="description last"><p><em>Optional</em> default return value if this.get() retrieves
undefined or an error occurs. User beware: if undefined is passed as this argument,
this function will act as if no default return value was set.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js">jsocrud.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L89">lineno 89</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Value in the object at the specified path</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Object</span>
|
<span class="param-type">Array</span>
|
<span class="param-type">String</span>
|
<span class="param-type">Boolean</span>
|
<span class="param-type">Number</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="insert"><span class="type-signature">&lt;static> </span>insert<span class="signature">(object, path, value)</span><span class="type-signature"> &rarr; {Object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Attempts to insert the given value into the given object at the given path.
If attempting insert a deep value, all layers to that path must already exist in the object.</p>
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
<td class="name"><code>object</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Object in which to insert the value</p></td>
</tr>
<tr>
<td class="name"><code>path</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>Path in the object to set the value - Example: [&quot;foo&quot;][2].bar</p></td>
</tr>
<tr>
<td class="name"><code>value</code></td>
<td class="type">
<span class="param-type">Object</span>
|
<span class="param-type">Array</span>
|
<span class="param-type">String</span>
|
<span class="param-type">Boolean</span>
|
<span class="param-type">Number</span>
</td>
<td class="description last"><p>Value to insert into the object</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js">jsocrud.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L66">lineno 66</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Object after insertion</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Object</span>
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
<span class="param-type">String</span>
</td>
<td class="description last"><p>Validated path - Example: [&quot;foo&quot;][2].bar</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js">jsocrud.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L35">lineno 35</a>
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
<h4 class="name" id="remove"><span class="type-signature">&lt;static> </span>remove<span class="signature">(object, path)</span><span class="type-signature"> &rarr; {Object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Deletes data from an object at the specified path</p>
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
<td class="name"><code>object</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Object from which data is to be deleted</p></td>
</tr>
<tr>
<td class="name"><code>path</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>Path in the object to delete - Example: [&quot;foo&quot;][2].bar</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js">jsocrud.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L139">lineno 139</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Object after removal</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Object</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="set"><span class="type-signature">&lt;static> </span>set<span class="signature">(object, path, value)</span><span class="type-signature"> &rarr; {Object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Sets the given value in the given object at the given path</p>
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
<td class="name"><code>object</code></td>
<td class="type">
<span class="param-type">Object</span>
</td>
<td class="description last"><p>Object in which value will be set</p></td>
</tr>
<tr>
<td class="name"><code>path</code></td>
<td class="type">
<span class="param-type">String</span>
</td>
<td class="description last"><p>Path in the object to set the value - Example: [&quot;foo&quot;][2].bar</p></td>
</tr>
<tr>
<td class="name"><code>value</code></td>
<td class="type">
<span class="param-type">Object</span>
|
<span class="param-type">Array</span>
|
<span class="param-type">String</span>
|
<span class="param-type">Boolean</span>
|
<span class="param-type">Number</span>
</td>
<td class="description last"><p>Value to set in the object</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js">jsocrud.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L117">lineno 117</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Object after setting value</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Object</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="validatePath"><span class="type-signature">&lt;static> </span>validatePath<span class="signature">(path)</span><span class="type-signature"> &rarr; {String}</span></h4>
</dt>
<dd>
<div class="description">
<p>Validates the given path. Adds a leading &quot;.&quot; if necessary.</p>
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
<td class="description last"><p>Path in an object - Example: [&quot;foo&quot;][2].bar</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js">jsocrud.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L14">lineno 14</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Validated path string</p>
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
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>