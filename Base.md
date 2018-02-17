# Toolbox()
Toolbox is a class. At the beginning, toolbox contains clone() method, which duplicate any element that passed as argument by the function copy.deepcopy(). Also a map() method is initially contained, which applies the function given as first argument to every items of the iterables given as next arguments.
More functions can be added by register() method.

`def func(a,b,c = 3):` c = 3 is default value and can be overwrite latter.

`print a,b,c`

`tools = Toolbox()` Create a Toolbox named tools.

`tools.register("myFunc",func,2,c = 4)` Add a function named myFunc, to the toolbox named tools, the manipulating function is determined by 'func' which is predefined. In `"myFunc",func,2,c = 4` ,the numbers after func is predefined numbers, if not specifically defined, it will be according to variables index. Here, a = 2, c = 4, b is undefined.

`tools.myFunc(3)` While if use a = 2 directly, a specific definition method should be used, namely index wise and name wise cannot be mixed. 
# Fitness([values])
a measure of quality of a solution. If values are provided as a tuple, the fitness is initalized using those values, otherwise it is empty (or invalid). Also several methods are included in the class.[fitness](http://deap.gel.ulaval.ca/doc/default/api/base.html#deap.base.Fitness)