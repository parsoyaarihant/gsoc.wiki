# GSoC 2017 Rule Based Integration Report

## About Me
My name is Arihant Parsoya. I am a junior undergraduate student at Indian Institute of Technology Bombay. My GSoC project was to implement rule based integration module in SymPy. 

## Community Bonding Period
My original plan was to implement [pattern matching module](https://github.com/parsoyaarihant/gsoc/wiki/GSoC-2017-Application-Arihant-Parsoya:-Rubi-Integrator#match-object) in SymPy which would be optimised for our project and then create a decision tree by parsing Mathematica rules. 

After my selection for GSoC, we came across [MatchPy](https://github.com/HPAC/matchpy)(which has good matching capabilities) and decided to use it for implementation of our module. However, MatchPy is only implemented in Python3.6 because of which we could not use MatchPy for Python<3.6 versions of SymPy. I tried to use [3to2](https://pypi.python.org/pypi/3to2) to make MatchPy code compatible with Python<3.6 but it turns out that MatchPy also has few external dependencies and they also had to be added into SymPy. 

## Coding Period
We decided to implement the module only for Python3.6 using MatchPy hoping that we could do code-generation of rules once we added all the rules to MatchPy's `ManyToOneReplacer`. Manuel Kebber helped us a lot in adding support for optional arguments and code-generation in MatchPy. Unfortunately, the code generation still had the dependency on MatchPy.

### Implementations / work done
* Utility functions
* Python parser for rules written in Mathematica. 
* Added rules in MatchPy's `ManyToOneReplacer`.
The work done could not be merged since it has dependency on MatchPy and is not fully tested.

### Future Work
The module so far is not really usable due to its high loading time and dependency on MatchPy. In my opinion, to add Rubi to SymPy, we need to implement MatchPy capabilities into SymPy(along with code generation) so SymPy doesn't have dependency on MatchPy. There is some work left in the current module which could not be completed since they require longer time than available: 

* Testing all the rules. There are thousands of tests in Rubi test suit. All the tests should be tested properly. I have done majority of tests in `linear_products`. Testing takes lot of time since Rubi takes time to load. Every failure needs to be investigated individually. For debugging purposes, Francesco helped us create `get_matching_rule_definition` function which helps us identify the rule which is getting matched. 
* Code generation of rules. In my opinion, it is important to complete the test suit of Rubi. Code generation can be done after that.
* Adding support for `Piecewise` functions.

## Post GSoC
I plan to continue working with SymPy to help it grow by adding more functionalities. I may even apply again in a future year to implement some other thing in SymPy, or maybe apply as a mentor for SymPy to help someone else improve it.

## References
* Link to pull request: [https://github.com/sympy/sympy/pull/12978](https://github.com/sympy/sympy/pull/12978)
* Weekly blog link: [https://parsoyaarihant.github.io/blog/](https://parsoyaarihant.github.io/blog/)
