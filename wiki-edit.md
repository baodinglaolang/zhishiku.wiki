 [转自](http://bbs.sjtu.edu.cn/wiki/YSSYWiki:%E7%BC%96%E8%BE%91%E6%8C%87%E5%8D%97)

编辑一个[[维基]]页面十分容易。只要点击页面上方的“编辑本页”或右侧的[编辑]链接即可修改该页，或点击“讨论本页”然后再点击“编辑本页”来讨论该页面。點擊後您就会看到一个包含那个Wiki页面的可编辑的文字區域。

先将文字复制到您最喜欢的文字编辑器（比如说[[Microsoft Windows|Windows]]的记事本，或[[Microsoft Word|Word]]软件），使用维基规定的格式编辑并检查，然后再复制粘贴回编辑页面中的文本区。建议你先预览一下，上述做法往往更方便，因为你离线（断开互联网）后仍能编辑。

== 编辑要点 ==

;开始编辑
:在一个[[MediaWiki]]页面开始编辑，您只需点击“编辑本页”或者边上的“编辑”链接就可以编辑该页面。这将带您进入「编辑页面」：一个文字框。您需要在其中填写维基文字，从而使服务器生成您所期望的网页。

;做个编辑小结
:您应当在编辑完成后写一个简短的[[Help:编辑摘要|编辑摘要]]。您可以使用一些缩略语使其尽量简短，不过应让他人知道您的意图。

;先预览，再保存
:当您大功告成之时，请按预览键以察看您的作品看起来如何——在您作永久修改之前。在您对预览结果满意之前不要保存。在预览过程中您可能会发现许多错误和笔误，这时您就有机会修改而不是留下永久的错误。

==维基编辑标记==
{{further|Wikipedia:格式指南}}
下方表格的左邊顯示瀏覽效果。也就是说，要使文字实现像左边列一样的效果，輸入右边列的文字就行了。

您或许想在另一个窗口打开本页以做参考。如果您希望实验一下，您可以在[[Wikipedia:沙盒|沙盒]]中实验。

===版式===
{{seealso|Help:编辑章节}}
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
! 您所看到的
! 您所输入的
|-
|
<div style="font-size:150%;border-bottom:1px solid #000000;">一级标题</div>

您可以使用''段落标题''来更好地编排文章结构。
维基的软件会自动将文章中的标题生成一个目录。

<div style="font-size:132%;font-weight:bold;">二级标题</div>

输入更多的“等于号”(=)可以创建更多下一级标题。

<div style="font-size:116%;font-weight:bold;">三级标题</div>

请不要跳跃标题等级，例如一级标题之下直接就是三级标题，而没有二级标题。

请在输入标题时最少使用2个等于号(=)，而不是1个。
|<pre>
== 一级标题 ==

您可以使用''段落标题''来更好地编排文章结构。
维基的软件会自动将文章中的标题生成一个目录。

=== 二级标题 ===

输入更多的“等于号”(=)可以创建更多下一级标题。

==== 三级标题 ====

请不要跳跃标题等级，例如一级标题之下直接就是三级标题。

请在输入标题时最少使用2个等于号(=)，而不是1个。</pre>
|}

===列表===
{{main|Wikipedia:列表格式指南}}
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
! 您所看到的
! 您所输入的
|-
|
另起一行
会变成一个空格。

但一个空行开始一个新段落。
*在使用列表时，换行会影响版面效果。
| <pre><nowiki>另起一行
会变成一个空格。

但一个空行开始一个新段落。
*在使用列表时，换行会影响版面效果。
</nowiki></pre>
|--
| 您可以在不开始新一段的情况下<br />
另起一行。
*请尽量不要使用这种方式。
| <pre><nowiki>您可以在不开始新一段的情况下<br />
另起一行。
*请尽量不要使用这种方式。</nowiki></pre>
|-
|
*符号列表很不错：
**每一行用一个星号（*）开始
***星号越多，表示列表的层级更深入
****新起一行
表示列表结束
*注意符号必须是新一行的第一个字符。
| <pre><nowiki>
*符号列表很不错：
**每一行用一个星号（*）开始
***星号越多，表示列表的层级更深入
****新起一行
表示列表结束
*注意符号必须是新一行的第一个字符。
</nowiki></pre>
|-
|
#数字列表也不错
##很整齐
##容易理解
| <pre><nowiki>#数字列表也不错
##很整齐
##容易理解</nowiki></pre>
|-
|
*您甚至可以使用混合列表
*#还有层次哦
*#*像这样
| <pre><nowiki>*您甚至可以使用混合列表
*#还有层次哦
*#*像这样</nowiki></pre>
|-
|
;定義列表 : 包含許多定義的列表
;條目 : 條目的定義
;另外一条
:其他的定义
| <pre><nowiki>
;定義列表 : 包含許多定義的列表
;條目 : 條目的定義
;另外一条
:其他的定义
</nowiki></pre>
|-
|
:每一行都可以
::缩进
:::好几层呢
| <pre><nowiki>:每一行都可以
::缩进
:::好几层呢</nowiki></pre>
|-
|
 如果一行的开始是空格那么
 它将会以其原始形式
 出现；
 在一个这样的字体中；
 文字不会自动换行；
 如果结束
这在以下情况下会十分有用：
*粘贴格式化文字；
*数学公式；
*文字艺术；

注意: 这可能会拉长页面，影响阅读。
| <pre><nowiki>
 如果一行的开始是空格那么
 它将会以其原始形式
 出现；
 在一个这样的字体中；
 文字不会自动换行；
 如果结束
这在以下情况下会十分有用：
*粘贴格式化文字；
*数学公式；
*文字艺术；

注意: 这可能会拉长页面，影响阅读。</nowiki></pre>
|-
| 一条水平线将页面分隔成了上方
----
和下方。
| <pre><nowiki>一条水平线将页面分隔成了上方
----
和下方。</nowiki></pre>
|}

===链接===
{{main|Help:链接}}<!-- 据讨论意见，简体使用“链接”，繁体则是“連結”。 -->
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
这是一个到名叫[[Wikipedia:关于]]的链接，你也可以写作[[wikipedia:关于]]一樣正確。因为系统会自动将首字母转换为大写。

但是不能链接自己：[[Wikipedia:如何编辑页面]]。
|<pre><nowiki>
这是一个到名叫[[Wikipedia:关于]]的链接，
你也可以写作[[wikipedia:关于]]一樣正確。
因为系统会自动將首字母转换为大写。
但是不能链接自己：[[Wikipedia:如何编辑页面]]。
</nowiki></pre>
|-
|
你可以对链接文字进行样式处理，比如：''[[Wikipedia:关于]]''。
|<pre><nowiki>
你可以对链接文字进行样式处理，比如：
''[[Wikipedia:关于]]''。
</nowiki></pre>
|-
|
[[Wikipedia:野猪]]页面不存在。你可以点击该链接而创建该页面。
|<pre><nowiki>
[[Wikipedia:野猪]]页面不存在。
你可以点击该链接而创建该页面。
</nowiki></pre>
|-
|
您可以用章节标题来链接到某一章节：
*[[Wikipedia:关于#其他]]；
*[[#编辑要点]]链接到本页这一章节。
如果有几个章节标题相同，你可以加上一个数字。[[#样例3]]就链接到第三个叫“样例”的章节。
|<pre><nowiki>
您可以用章节标题来链接到某一章节：
*[[Wikipedia:关于#其他]]；
*[[#编辑要点]]链接到本页这一章节。
如果有几个章节标题相同，
你可以加上一个数字。
[[#样例3]]就链接到第三个叫“样例”的章节。
</nowiki></pre>
|-
|
链接目标相同，但显示不同：[[Wikipedia:关于|Wikipedia:关关关关于]]。若“|”后没有字符直接以“]]”结束，则保存时链接页面名会被自动添加。
*[[Wikipedia:野猪|野猪]]
*[[Wikipedia:野猪 (消歧义)|野猪]]：注意“()”不是“（）”
*[[Wikipedia:关于#其他|]]：这里没有自动生成链接
|<pre><nowiki>
链接目标相同，但显示不同：
[[Wikipedia:关于|Wikipedia:关关关关于]]。
若“|”后没有字符直接以“]]”结束，
则保存时链接页面名会被自动添加。
*[[Wikipedia:野猪|]]
*[[Wikipedia:野猪 (消歧义)|]]：注意“()”不是“（）”
*[[Wikipedia:关于#其他|]]：这里没有自动生成链接
</nowiki></pre>
|-
|
直接键入URL，即可得到外部链接：
*http://uncyclopedia.org ；
*ftp://uncyclopedia.org ；
*telnet://uncyclopedia.org

或者有一个名称：
*[http://uncyclopedia.org 伪基百科]

或者干脆不要名称：
*[http://uncyclopedia.org]，
*[http://uncyclopedia.org]，
*[http://uncyclopedia.org]（自动编号）
|
<pre><nowiki>
直接键入URL，即可得到外部链接：
*http://uncyclopedia.org ；
*ftp://uncyclopedia.org ；
*telnet://uncyclopedia.org
或者有一个名称：
*[http://uncyclopedia.org 伪基百科]
或者干脆不要名称：
*[http://uncyclopedia.org]，
*[http://uncyclopedia.org]，
*[http://uncyclopedia.org]（自动编号）
</nowiki></pre>
|-
|
使用[[Help:重定向|重定向]]，将用户重定向到其他页面。
|<pre><nowiki>
#REDIRECT [[Wikipedia:野猪]]
</nowiki></pre>
|-
|
[[Help:分类|分类链接]]并不会在字里行间出现，但一旦使用，这个页面就会出现相应的分类：[[Category:帮助文档|{{PAGENAME}}]]

在链接前部加上一个冒号，就能链接到指定分类，而不是将页面加入分类：[[:Category:帮助文档|{{PAGENAME}}]]

图像也是如此：[[Image:Wiki.png]]，[[:Image:Wiki.png]]
|<pre><nowiki>
[[Help:分类|分类链接]]并不会在字里行间出现，
但一旦使用，这个页面就会出现相应的分类：
[[Category:帮助文档|{{PAGENAME}}]]
在链接前部加上一个冒号，
就能链接到制定分类，
而不是将页面加入分类。
[[:Category:帮助文档|{{PAGENAME}}]]
图像也是如此：
[[Image:Wiki.png]]，
[[:Image:Wiki.png]]
</nowiki></pre>
|-
|
要得到一本书的站外书源，你可以使用[[Wikipedia:ISBN|ISBN]]链接，例如：ISBN 0123456789X 。
|
<pre>
<nowiki>
要得到一本书的站外书源，
你可以使用[[Wikipedia:ISBN|ISBN]]链接，
例如：ISBN 0123456789X 。
</nowiki></pre>
|}

===控制语法===
有几种格式控制符能让维基代码不经解释地原样显示出来。
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
! style="width:8em" |
!您所看到的
!您所输入的
|-
|'''&lt;nowiki&gt;'''
|
<nowiki>
nowiki标记将[[维基]]代码忽略。它进行文本格式化：除去换行符和多的空       格。不过它仍然要解释特殊字符：&rarr;
</nowiki>
|<pre><nowiki>
nowiki标记将[[维基]]代码忽略。
它进行文本格式化：除去换行符和多的空       格。
不过它仍然要解释特殊字符：&amp;rarr;
&lt;/nowiki&gt;
</nowiki></pre>
|-
|'''&lt;pre&gt;'''
|
<pre>
pre标记忽略[[维基]]代码。
不过它不格式化文      本。
还要解释特殊字符：&rarr;
</pre>
|<pre><nowiki>
<pre&gt;
pre标记忽略[[维基]]代码。
不过它不格式化文      本。
还要解释特殊字符：&amp;rarr;
</pre&gt;
</nowiki></pre>
|-
|'''前导空格'''
|
前导空格是pre的另一种形式。

 每一行开头来个空格，
 文本就不能         被格式化了。
 但它能解释[[维基]]代码和特殊字符&rarr;
|<pre><nowiki>
前导空格是pre的另一种形式。

 每一行开头来个空格，
 文本就不能         被格式化了。
 但它能解释[[维基]]代码和特殊字符：&amp;rarr;
</nowiki></pre>
|-
|'''列表之内'''
|
#<nowiki>新的一行
被nowiki标记包围在
列表里，不作为列表的结束。
</nowiki><pre><nowiki>
你还可以结合pre和nowiki标记，
但也不影响列表

</nowiki></pre>
#列表仍在继续。
|
<pre><nowiki>
#&lt;nowiki&gt;新的一行
被nowiki标记包围在
列表里，不作为列表的结束。
&lt;/nowiki&gt;<pre&gt;&lt;nowiki&gt;
你还可以结合pre和nowiki标记，
但也不影响列表
&lt;/nowiki&gt;</pre&gt;
#列表仍在继续。
</nowiki></pre>
|}

===多媒体===

这是一个简略的介绍，参见以下以获得更多信息：
* [[Wikipedia:图像使用守则]]：怎样上传文件
* [[Help:扩展图像语法]]：了解如何使用图像
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
图片，包含：

[[Image:Wiki.png|中文维基]]

图片可以加框加标题：

[[Image:Wiki.png|frame|中文维基]]
|<pre><nowiki>
图片，包含：
[[Image:Wiki.png|中文维基]]
图片可以加框加标题：
[[Image:Wiki.png|frame|中文维基]]
</nowiki></pre>
|-
|
使用'''media:'''标记可直接链接到媒体文件的地址。
例如：[[media:Sg_mrob.ogg|一个声音文件]]
|<pre><nowiki>
使用'''media:'''标记可直接链接到媒体文件的地址。
例如：[[media:Sg_mrob.ogg|一个声音文件]]
</nowiki></pre>
|}

===字符格式===

{{seealso|Help:HTML}}
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
! 您所看到的
! 您所输入的
|-
|
你可以在文本的两边都加上2个单撇号
（注意是英文使用的撇号），
这时文本就变成了''斜体文本''。

如果各加上的是3个单撇号，
文本就成了'''粗体文本'''。

如果各加上的是5个单撇号，
文本就成了'''''粗斜体文本'''''。

注意：使用4个单撇号不会产生其他特殊效果，
它会在粗体文本外''''多出一对单撇号''''，
并在文本输出效果中显示。
|
<pre><nowiki>
你可以在文本的两边都加上2个单撇号
（注意是英文使用的撇号），
这时文本就变成了''斜体文本''。

如果各加上的是3个单撇号，
文本就成了'''粗体文本'''。

如果各加上的是5个单撇号，
文本就成了'''''粗斜体文本'''''。

注意：使用4个单撇号不会产生其他特殊效果，
它会在粗体文本外''''多出一对单撇号''''，
并在文本输出效果中显示。
</nowiki></pre>
|-
|
您在编辑时也可以使用'''HTML标记''' 。我们希望您能够盡量使用使用Wiki語法編寫，尽量避免不必要的HTML標記。

使用<tt>typewriter
font</tt>字体来输入文本。<br>
这种字体普遍适用于 <code>
computer code</code>。

<span style="color:blue">這是藍色的字</span>。
|<pre>
使用<tt>typewriter
font</tt>字体来输入文本。<br>
这种字体普遍适用于 <code>
computer code</code>。

<span style="color:blue">這是藍色的字</span>。
</pre>
|-
|
您可以使用<strike>删除线</strike>,<s>简易删除线</s>
或者<u>下划线</u><br>
还可以使用小型大写字母，如<span style=
"font-variant:small-caps">
Small capitals</span>。
|<pre>
您可以使用<strike>删除线</strike>,<s>简易删除线</s>
或者<u>下划线</u><br>
还可以使用小型大写字母，如<span style=
"font-variant:small-caps">
Small capitals</span>。
</pre>
|-
|
文本的上标与下标:
X<sup>2</sup>, H<sub>2</sub>O
|<pre>
文本的上标与下标:
X<sup>2</sup>, H<sub>2</sub>O
</pre>
|-
|
<center>居中文本</center>
* 请注意这里使用的是美式拼写："center"，而不是<strike>"centre"</strike>。
|<pre>
<center>居中文本</center>
</pre>
|-
|
<blockquote>
'''块状引用文本'''可以使用在冒号之后，
应用这种格式的段落两边都会缩进，留出空白边缘。
</blockquote>
|<pre>
<blockquote>
'''块状引用文本'''可以使用在冒号之后，
应用这种格式的段落两边都会缩进，留出空白边缘。
</blockquote>
</pre>
|-
|
给其他的编辑可以留下您的注释，
(&lt;!-- --&gt;)内的文字只会在编辑时才能看见。
<!-- 注释：欢迎光临我的维基个人网站 -->

* 如果您希望公布自己的个人观点，应当使用用户讨论页。
|<pre>
给其他的编辑可以留下您的注释，
(&lt;!-- --&gt;)内的文字只会在编辑时才能看见。
<!-- 注释：一二三四五，上山打老虎 -->
</pre>
|}

===表格===
{{main|Wikipedia:表格}}
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
{| border="1" cellspacing="0" cellpadding="5" align="center"
! 这
! 是
|- 
| 个
| 表格
|-
| colspan=2 |
{| border=3
| 表格嵌套
|-
| style="background:#ff3322" | 见否？
|}
|}
|<pre><nowiki>
{| border="1" cellspacing="0" cellpadding="5" align="center"
! 这
! 是
|- 
| 个
| 表格
|-
| colspan=2 |
{| border=3
| 表格嵌套
|-
| style="background:#ff3322" | 见否？
|}
|}
</nowiki></pre>
|}

===数学公式===
{{main|Help:数学公式}}
你可使用[[TeX]]标记来生成数学公式。
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
<math>\sum_{n=0}^\infty \frac{x^n}{n!}</math>
|<pre><nowiki>
<math>\sum_{n=0}^\infty \frac{x^n}{n!}</math>
</nowiki></pre>
|}

===特殊字符===
{{main|Help:特殊字符}}

注意到[[Mediawiki]]本身就支持[[UTF-8]]，许多特殊字符可直接写入文章，而不是以HTML的形式。
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
'''变音及重音符号：'''<br>
&Agrave; &Aacute; &Acirc; &Atilde; &Auml; &Aring; <br>
&AElig; &Ccedil; &Egrave; &Eacute; &Ecirc; &Euml; <br>
&Igrave; &Iacute;
&Icirc; &Iuml; &Ntilde; &Ograve; <br>
&Oacute; &Ocirc; &Otilde;
&Ouml; &Oslash; &Ugrave; <br>
&Uacute; &Ucirc; &Uuml; &szlig;
&agrave; &aacute; <br>
&acirc; &atilde; &auml; &aring; &aelig;

&ccedil; <br>
&egrave; &eacute; &ecirc; &euml; &igrave; &iacute;<br>
&icirc; &iuml; &ntilde; &ograve; &oacute; &ocirc; <br>
&otilde;
&ouml; &oslash; &ugrave; &uacute; &ucirc; <br>
&uuml; &yuml;
| <pre><nowiki>
&amp;Agrave; &amp;Aacute; &amp;Acirc; &amp;Atilde; &amp;Auml; &amp;Aring;
&amp;AElig; &amp;Ccedil; &amp;Egrave; &amp;Eacute; &amp;Ecirc; &amp;Euml;
&amp;Igrave; &amp;Iacute; &amp;Icirc; &amp;Iuml; &amp;Ntilde; &amp;Ograve;
&amp;Oacute; &amp;Ocirc; &amp;Otilde; &amp;Ouml; &amp;Oslash; &amp;Ugrave;
&amp;Uacute; &amp;Ucirc; &amp;Uuml; &amp;szlig; &amp;agrave; &amp;aacute;
&amp;acirc; &amp;atilde; &amp;auml; &amp;aring; &amp;aelig; &amp;ccedil;
&amp;egrave; &amp;eacute; &amp;ecirc; &amp;euml; &amp;igrave; &amp;iacute;
&amp;icirc; &amp;iuml; &amp;ntilde; &amp;ograve; &amp;oacute; &amp;ocirc;
&amp;oelig; &amp;otilde; &amp;ouml; &amp;oslash; &amp;ugrave; &amp;uacute;
&amp;ucirc; &amp;uuml; &amp;yuml;</nowiki></pre>
|-
|
'''标点符号：'''<br>
&iquest; &iexcl; &laquo; &raquo; &sect; &para;<br>
&dagger; &Dagger; &bull; &mdash;
| <pre><nowiki>
&amp;iquest; &amp;iexcl; &amp;laquo; &amp;raquo; &amp;sect; &amp;para;
&amp;dagger; &amp;Dagger; &amp;bull; &amp;mdash;</nowiki></pre>
|-
|
'''商业符号：'''<br>
&trade; &copy; &reg; &cent; &euro; &yen; <br>
&pound; &curren;
| <pre><nowiki>
&amp;trade; &amp;copy; &amp;reg; &amp;cent; &amp;euro; &amp;yen;
&amp;pound; &amp;curren;
</nowiki></pre>
|-
| '''希腊字母：''' <br>
&alpha; &beta; &gamma; &delta; &epsilon; &zeta; <br>
&eta; &theta; &iota; &kappa; &lambda; &mu; &nu; <br>
&xi; &omicron; &pi; &rho;  &sigma; &sigmaf; <br>
&tau; &upsilon; &phi; &chi; &psi; &omega;<br>
&Gamma; &Delta; &Theta; &Lambda; &Xi; &Pi; <br>
&Sigma; &Phi; &Psi; &Omega;
| <pre><nowiki>

&amp;alpha; &amp;beta; &amp;gamma; &amp;delta; &amp;epsilon; &amp;zeta;
&amp;eta; &amp;theta; &amp;iota; &amp;kappa; &amp;lambda; &amp;mu; &amp;nu;
&amp;xi; &amp;omicron; &amp;pi; &amp;rho;  &amp;sigma; &amp;sigmaf;
&amp;tau; &amp;upsilon; &amp;phi; &amp;chi; &amp;psi; &amp;omega;
&amp;Gamma; &amp;Delta; &amp;Theta; &amp;Lambda; &amp;Xi; &amp;Pi;
&amp;Sigma; &amp;Phi; &amp;Psi; &amp;Omega;
</nowiki></pre>
|-
|
'''数学符号：'''<br>
&int; &sum; &prod; &radic; &minus; &plusmn; &infin;<br>
&asymp; &prop; &equiv; &ne; &le; &ge; &rarr;<br>
&times; &middot; &divide; &part; &prime; &Prime;<br>
&nabla; &permil; &deg; &there4; &alefsym; &oslash;<br>
&isin; &notin; &cap; &cup; &sub; &sup; &sube; &supe;<br>
&not; &and; &or; &exist; &forall; &rArr; &hArr;
| valign="middle" | <pre><nowiki>

&amp;int; &amp;sum; &amp;prod; &amp;radic; &amp;minus; &amp;plusmn; &amp;infin;
&amp;asymp; &amp;prop; &amp;equiv; &amp;ne; &amp;le; &amp;ge; &amp;rarr;
&amp;times; &amp;middot; &amp;divide; &amp;part; &amp;prime; &amp;Prime;
&amp;nabla; &amp;permil; &amp;deg; &amp;there4; &amp;alefsym; &amp;oslash;
&amp;isin; &amp;notin; &amp;cap; &amp;cup; &amp;sub; &amp;sup; &amp;sube; &amp;supe;
&amp;not; &amp;and; &amp;or; &amp;exist; &amp;forall; &amp;rArr; &amp;hArr;
&amp;rarr; &amp;harr;</nowiki></pre>
|}

===模板===
{{main|Help:模板}}

'''[[Help:模板|模板]]'''是维基标记的重要部分，可以自动将一些内容添加到另一些页面上。模板以<nowiki>{{模板名}}</nowiki>的方式使用。

有些模板有“参数”，以“|”字符分隔。
{| class="prettytable" border="1" cellpadding="2" cellspacing="0"
|-
!您所看到的
!您所输入的
|-
|
{{demo}}
|<pre><nowiki>
{{demo}}
</nowiki></pre>
|-
|
此模板有两个参数，生成下划线文字，且鼠标停留其上时，出现的有特定内容的悬浮框。

{{H:title|老虎不吃人，因为没眼神。|一二三四五，上山打老虎。}}
|<pre><nowiki>
此模板有两个参数，生成下划线文字，且鼠标停留其上时，出现的有特定内容的悬浮框。

{{H:title|老虎不吃人，因为没眼神。|一二三四五，上山打老虎。}}
</nowiki></pre>
|}

== 提示与技巧 ==
===页面保护===
{{main|Wikipedia:頁面保護方針}}
在某些情况下，页面被保护后，“{{MediaWiki:Editthispage}}”链接被替换为“-{zh-hans:查看源代码;zh-hant:原始檔}-”。这样页面就不能被编辑。而对图像的保护则包括对图像及其描述页面的保护。

===编辑冲突===
{{main|Wikipedia:编辑冲突}}
如果某人与你同时编辑页面并保存时，就会出现编辑冲突。其中许多可被系统自动解决，但有且不能自动的就只能手动解决。你会看到两个文本框，上面是别人的下方是你的，只有上面文本框的内容才会被保存。

===回退===
{{main|Wikipedia:回退}}
你可以看到页面以前版本的源文件，这对回退来说很有用，即把页面恢复到早期版本。 

===错误信息===
如果你再保存时收到出错信息，你不能保证这是否是真有问题还是再试一遍就好了。你可以重试一遍，如果又出错，打开“我的贡献”页面察看编辑是否生效。

===用你最喜欢的编辑器===
你会发现用你喜欢的文本编辑器来书写会比在干巴巴的文本框里写字舒服得多。这同时也让你可以在编辑时离线。且Google工具栏提供了一个拼写检查工具。比如：

你这样编辑，最好打开编辑页面，复制下源文件在外部编辑器中编辑，完成后再提交。这通常能避免绝大多数编辑冲突。如果你很久以后在编写完成，注意检查期间有没有他人做了另外的修改。

===编辑页面的组成===
编辑页面有这些部分：
* 编辑工具栏
* 文本框
* 编辑摘要栏
* 保存、预览等等
* 用于該页面的模板列表
* 如果设置了的话，预览

===位置不相关代码===
这些对象的作用效果与位置无关：
*[[Help:跨语言链接|跨语言链接]]
*[[Help:分类|分类]]
*[[Help:魔术字|魔术字]]<nowiki>__NOTOC__和__FORCETOC__</nowiki>。参见：[[Help:章节]]。

===多种沙盒===
{{main|Wikipedia:子页面}}
自己的用户子页面也可以作为理所当然的沙盒，並不会出现在沙盒编辑冲突的情况。

== 定制消息 ==

[[Wikipedia:维基人|维基人]]也可以自定義一些頁面模板，一般儲存的是最常用的重複使用的文字，参見[[Wikipedia:頁面模板]]。