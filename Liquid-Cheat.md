## Hacking Liquid

          {% capture sidebar %}{% include "sidebar.md" %}{% endcapture %}
          {{ sidebar | markdownify }}

(Yes, really!)

 * https://github.com/Shopify/liquid/wiki/Liquid-for-Designers

## Number to String 

    {% capture year %}{{ item.year }}{% endcapture %}

## Detecting Type

Term      | size
----------|-------
""        | 0
"Foo"     | 3
[1,2,3]   | 3
Chair: X  | 1

