Welcome to the plerpingsystem wiki!

# Apps at an Exhibition #
### [a plerp.org production] ###

## Stack ##

- python 2.7
- django 1.9
- postgresql 9.2
- heroku
- sympy
- underscore.js
- backbone.js
- paper.js
- numeric.js

--------------------

Newest feature, symbolic_math module added -- hook to sympy backend.
Automatic parsing and translation from loose input syntax (Wolfram-alpha style) to latex and javascript code!

**(plsys)ninopq@zippleshnip:~/plsys/src/symbolic_math$** python tests.py "(3xy cos 2x)/(3 sin(7y))"


> {"latex": "\\frac{3 x y \\cos{\\left (2 x \\right )}}{3 \\sin{\\left (7 y \\right )}}", "javascript": "3*x*y*Math.cos(2*x)/(3*Math.sin(7*y))", "string": "(3xy cos 2x)/(3 sin(7y))"}