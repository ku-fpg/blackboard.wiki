## Hacking Liquid

          {% capture sidebar %}{% include "sidebar.md" %}{% endcapture %}
          {{ sidebar | markdownify }}

(Yes, really!)

## Number to String 

    {% capture year %}{{ item.year }}{% endcapture %}

## Detecting Type

Term      | size  | append
----------|-------| -----
""        | 0     | 
"Foo"     | 3
[1,2,3]   | 3
Chair: X  | 1

````
    size {{ m1.size | jsonify }}<BR>

    {% assign t = m1 | append: '' %}
    append{% if m1 ==	t %}TRUE{% else %}FALSE{% endif %}<BR>
````

## Links

 * https://github.com/Shopify/liquid/wiki/Liquid-for-Designers
 * http://liquidmarkup.org/
 * http://jekyllrb.com/
 * https://docs.shopify.com/themes/liquid-documentation/basics

