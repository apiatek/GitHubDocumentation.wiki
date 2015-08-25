## Welcome to the GitHubDocumentation wiki!

[Links](#links)  
[HTML](#html)  
[Text_style](#text_style)  
[Table](#table)  
[Math](#math)  
[Code](#code)  
[List](#List)  

# Links

[GitHub](https://github.com/) | [page1](https://github.com/apiatek/GitHubDocumentation/wiki/Page1) | [tutorial](http://markdowntutorial.com/lesson/1/) | [inny tutorial][tut2] 

[tut2]: http://johnmacfarlane.net/babelmark2/faq.html

unusual: [this `is a link` with code](https://github.com/apiatek/GitHubDocumentation/wiki/Home) | [[http://g&ouml;&ouml;gle.com]] | [link [in link](www.wp.pl)] (www.onet.pl) 

![Alt Text][id]  
[id]: http://lorempixel.com/output/nature-q-c-100-100-8.jpg "Some Title"

# Html
<!-- these is comment TODO -->
<div> some text </div>
<span style="color:orange;">Word up</span> 

# Text_style 

Here's a footnote [^1]

[^1]: "Styles can be mixed"  

Толпой - a Russian word.  
**text**  
_text_ *text*  
~~text~~  
`text`  
it``s` text  
<ins>Inserted paragraph.</ins>  
> Text in block

- [x] This is a complete item
- [ ] This is an incomplete item

:sparkles: :camel: :boom: :+1: :-1: :shower: [all emo-icon](http://emoji.codes/)

&copy; 4 &lt; 5  

# Table
<!-- define align by ':' -->
First Header  | Second Header | 3-rd Header
:------------- | -------------: | :-------------:
Cell  | Cell  | Cell
Cell  | Cell  | Cell
Cell  | Cell  | Cell
Cell  | Cell  | Cell

# Math  
 
$\[P(E)~~=~~{n \choose k}~~p^k~~(1-p)^{n-k} \]$  
Work only with Ascii code: &#x2207;&sup2; = &phi;

# Code
```vb
  ' it is a code in vb
  public function foo() as boolean
    return true
  end function
```

~~~~{.c# #example-1}
  // it is a code in c#
  public bool foo()
  {
    return true;
  }
~~~~

    function fancyAlert(arg) {
      if(arg) {
        $.facebox({div:'#foo'})
      }
    }

# List
- list * - +
  - list
    - list
        - list

1. numeric list
  1. list
    1. list
      1. list

# Lines
****
---
=
-
text with line is bigger
========