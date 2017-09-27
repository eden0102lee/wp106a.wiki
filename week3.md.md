* translate
> var e = english.value.split(/\s+/) 

* (/[0-9]+/) --> 123 99 36 56 

* (/[0-9]+[.][0-9]+) --> 3.14 0.87 0.556 

* (/[0-9]+[.]+[0-9]+) -->3..14 3.......14 

*ex1

>var httpregex = /http\/\/[a-zA-Z0-9./+]/ 

或是 var httpregex = /http\/\/[a-zA-Z0-9./*]/  

* \ 跳開字元 以免/ 跟程式的/ 衝突

* '+' -->1~99+至少要有1次 

* '*' -->0~99+

>httpregex.test('https://github.com/eden0102lee/wp106a/wiki/week3.md')

>true

*ex2

>var numRegex = /[0-9]+/g  

或是 var numRegex = /\d+/g

>'aaa012bbb345ccc678'.match(numRegex)

>(3)["012","345","678"]




