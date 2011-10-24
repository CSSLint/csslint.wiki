IDs shouldn't be used in selectors because these rules are too tightly coupled with the HTML and have no possibility of reuse. It's much preferred to use classes in selectors and then apply a class to an element in the page. Additionally, IDs impact your specificity and can lead to specificity wars. 

Rule ID: `ids`

## Additional Reading

* [Don’t use IDs in CSS selectors?](http://oli.jp/2011/ids/)