## Hacking Liquid

          {% capture sidebar %}{% include "sidebar.md" %}{% endcapture %}
          {{ sidebar | markdownify }}

(Yes, really!)

## Number to String 

    {% capture year %}{{ item.year }}{% endcapture %}

## Detecting Type

Term      | size  | append | plus    |
----------|-------| -------|---------|
""        | 0     | TRUE   | FALSE  
"Foo"     | 3     | TRUE   | FALSE  
[]        | 0     | FALSE  | FALSE
[1,2,3]   | 3     | FALSE  | FALSE  
0         | 8     | FALSE  | TRUE   
123       | 8     | FALSE  | TRUE   
{}        | 0     | FALSE  | FALSE  
Chair: X  | 1     | FALSE  | FALSE  

````
    {{ m1 | jsonify }}                            |

    {{ m1.size | jsonify }}                        |

    {% assign t = m1 | append: '' %}
    {% if m1 == t %}TRUE{% else %}FALSE{% endif %} |

````

## Links

 * https://github.com/Shopify/liquid/wiki/Liquid-for-Designers
 * http://liquidmarkup.org/
 * http://jekyllrb.com/
 * https://docs.shopify.com/themes/liquid-documentation/basics

