# Default mappings for single properties

##### Default mappings for single properties

###### Default mappings for simple single properties

Default mappings for simple properties are defined on the per-type basis in [default customizations](http://java.net/projects/hj3/sources/svn/show/trunk/ejb/plugin/src/main/resources/org/jvnet/hyperjaxb3/ejb/strategy/customizing/impl/DefaultCustomizations.xml). These mappings are developed based on the XML Schema type hierarchy:

![](attachments/5636266/5767169.gif)

Below is the table describing default mappings for XML Schema build-in types:

<table>
<colgroup>
<col width="33%" />
<col width="33%" />
<col width="33%" />
</colgroup>
<thead>
<tr class="header">
<th><p>#</p></th>
<th><p>Type</p></th>
<th><p>Mapping</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><p>3.2.1</p></td>
<td><p>xsd:string</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column length=&quot;255&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.2.3</p></td>
<td><p>xsd:decimal</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;10&quot; precision=&quot;20&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.2.4</p></td>
<td><p>xsd:float</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;10&quot; precision=&quot;20&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.2.5</p></td>
<td><p>xsd:double</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;10&quot; precision=&quot;20&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.2.6</p></td>
<td><p>xsd:duration</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column length=&quot;127&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.2.7</p></td>
<td><p>xsd:dateTime</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:temporal&gt;TIMESTAMP&lt;/orm:temporal&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.2.8</p></td>
<td><p>xsd:time</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:temporal&gt;TIME&lt;/orm:temporal&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.2.9</p></td>
<td><p>xsd:date</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:temporal&gt;DATE&lt;/orm:temporal&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.2.10</p></td>
<td><p>xsd:gYearMonth</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:temporal&gt;DATE&lt;/orm:temporal&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.2.11</p></td>
<td><p>xsd:gYear</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:temporal&gt;DATE&lt;/orm:temporal&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.2.12</p></td>
<td><p>xsd:gMonthDay</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:temporal&gt;DATE&lt;/orm:temporal&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.2.13</p></td>
<td><p>xsd:gDay</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:temporal&gt;DATE&lt;/orm:temporal&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.2.14</p></td>
<td><p>xsd:gMonth</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:temporal&gt;DATE&lt;/orm:temporal&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.2.15</p></td>
<td><p>xsd:hexBinary</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;&lt;orm:lob/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.2.16</p></td>
<td><p>xsd:base64Binary</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:lob/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.3.3</p></td>
<td><p>xsd:language</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column length=&quot;17&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.3.13</p></td>
<td><p>xsd:integer</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;0&quot; precision=&quot;20&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.3.16</p></td>
<td><p>xsd:long</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;0&quot; precision=&quot;20&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.3.17</p></td>
<td><p>xsd:int</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;0&quot; precision=&quot;10&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.3.18</p></td>
<td><p>xsd:short</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;0&quot; precision=&quot;5&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.3.19</p></td>
<td><p>xsd:byte</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;0&quot; precision=&quot;3&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.3.21</p></td>
<td><p>xsd:unsignedLong</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;0&quot; precision=&quot;20&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.3.22</p></td>
<td><p>xsd:unsignedInt</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;0&quot; precision=&quot;10&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="even">
<td><p>3.3.23</p></td>
<td><p>xsd:unsignedShort</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;0&quot; precision=&quot;5&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
<tr class="odd">
<td><p>3.3.24</p></td>
<td><p>xsd:unsignedByte</p></td>
<td><div class="code panel pdl" style="border-width: 1px;">
<div class="codeContent panelContent pdl">
<pre style="font-size:12px;"><code>&lt;hj:basic&gt;&lt;orm:column scale=&quot;0&quot; precision=&quot;3&quot;/&gt;&lt;/hj:basic&gt;</code></pre>
</div>
</div></td>
</tr>
</tbody>
</table>

## Attachments:

![](images/icons/bullet_blue.gif){width="8" height="8"} [type-hierarchy.gif](attachments/5636266/5767169.gif) (image/gif)

