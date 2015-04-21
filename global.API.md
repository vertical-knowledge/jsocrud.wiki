<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Global</h1>
<section>
<header>
<h2>
</h2>
</header>
<article>
<div class="container-overview">
<dl class="details">
</dl>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="get"><span class="type-signature"></span>get<span class="signature">(object, path, defaultReturnValue)</span><span class="type-signature"> &rarr; {Object|Array|String|Boolean|Number}</span></h4>
</dt>
<dd>
<div class="description">
<p>Get the value from an object at the specified path</p>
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
<span class="param-type">*</span>
</td>
<td class="description last"><p><em>Optional</em> default return value if get() retrieves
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
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L57">lineno 57</a>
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
<h4 class="name" id="get"><span class="type-signature"></span>get<span class="signature">(object, path, defaultReturnValue)</span><span class="type-signature"> &rarr; {Object|Array|String|Boolean|Number}</span></h4>
</dt>
<dd>
<div class="description">
<p>Get the value from an object at the specified path</p>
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
<span class="param-type">*</span>
</td>
<td class="description last"><p><em>Optional</em> default return value if get() retrieves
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
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L57">lineno 57</a>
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
<h4 class="name" id="insert"><span class="type-signature"></span>insert<span class="signature">(object, path, value)</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Attempt to insert the given value in the given object at the given path.
If trying insert a value multiple layers down, the previous layers must already exist.</p>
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
</td>
<td class="description last"><p>Object in which to insert the value</p></td>
</tr>
<tr>
<td class="name"><code>path</code></td>
<td class="type">
</td>
<td class="description last"><p>Path in the object to set the value - Example: [&quot;foo&quot;][2].bar</p></td>
</tr>
<tr>
<td class="name"><code>value</code></td>
<td class="type">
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
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L34">lineno 34</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Returns true if successful, else false</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="insert"><span class="type-signature"></span>insert<span class="signature">(object, path, value)</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Attempt to insert the given value in the given object at the given path.
If trying insert a value multiple layers down, the previous layers must already exist.</p>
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
</td>
<td class="description last"><p>Object in which to insert the value</p></td>
</tr>
<tr>
<td class="name"><code>path</code></td>
<td class="type">
</td>
<td class="description last"><p>Path in the object to set the value - Example: [&quot;foo&quot;][2].bar</p></td>
</tr>
<tr>
<td class="name"><code>value</code></td>
<td class="type">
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
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L34">lineno 34</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Returns true if successful, else false</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="remove"><span class="type-signature"></span>remove<span class="signature">(object, path)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L96">lineno 96</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="remove"><span class="type-signature"></span>remove<span class="signature">(object, path)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L96">lineno 96</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="set"><span class="type-signature"></span>set<span class="signature">(object, path, value)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Updates a value in an object at the specified path</p>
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
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L80">lineno 80</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="set"><span class="type-signature"></span>set<span class="signature">(object, path, value)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Updates a value in an object at the specified path</p>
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
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L80">lineno 80</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="validatePath"><span class="type-signature"></span>validatePath<span class="signature">(path)</span><span class="type-signature"> &rarr; {*}</span></h4>
</dt>
<dd>
<div class="description">
<p>Attempt to make sure path begins with &quot;[&quot; or &quot;.&quot;</p>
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
</td>
<td class="description last"><p>path Path in an object - Example: [&quot;foo&quot;][2].bar</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js">jsocrud.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L8">lineno 8</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">*</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="validatePath"><span class="type-signature"></span>validatePath<span class="signature">(path)</span><span class="type-signature"> &rarr; {*}</span></h4>
</dt>
<dd>
<div class="description">
<p>Attempt to make sure path begins with &quot;[&quot; or &quot;.&quot;</p>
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
</td>
<td class="description last"><p>path Path in an object - Example: [&quot;foo&quot;][2].bar</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js">jsocrud.js</a>
<span>, </span>
<a href="https://github.com/vertical-knowledge/jsocrud/blob/master/jsocrud.js#L8">lineno 8</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">*</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>