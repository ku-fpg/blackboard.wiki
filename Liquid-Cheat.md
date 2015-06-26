## Hacking Liquid

          {% capture sidebar %}{% include "sidebar.md" %}{% endcapture %}
          {{ sidebar | markdownify }}

(Yes, really!)

## Number to String 

    {% capture year %}{{ item.year }}{% endcapture %}

## Detecting Type

Term      | size  | append
----------|-------| -----
""        | 0     | TRUE
"Foo"     | 3     | TRUE
[1,2,3]   | 3     | FALSE
Chair: X  | 1     | FALSE
123       | 8     | FALSE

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

