When we have a C++ expression like this:

`double x = 10.0;`

`double y = x * 2;`

That just assigns the value 20.0 to y. Even if the value of x changes later, y is just double of x at that time and will never be affected by x. That also applies to the physical quantities. If you have these statements:

`auto x = 10.0_m;`

`auto y = x * 2;`

Then y will just be 20 meters. Because that statement just assigns this one value at that time and that's it. It's not a declaration that it's always double that value of x. So it'll never be affected by x if it changes.

However, if we want `y = x * 2` to be a declaration that it's bound to x and it's always going to be double its value whenever it changes, all you need to do is to declare x as a Var.

`auto x = Var{10.0_m};`

And that changes everything. Now it's not just a simple variable with a value. It's a tracked variable that affects any expression it's used in whenever it changes. So if we add the next statement:

`auto y = x * 2;`

Then y now is an _Active Expression_. All it knows is that it's double the value of x. If x changes, it'll reflect on the value of y. Of course it doesn't happen immediately. It only happens when you evaluate it.

To print that expression, you can just use the normal cout print or use the toString method:

`cout << y << endl;`

But that'll just print the expression itself. Not the current value. So this will result in: `(var1 * 2)`

Of course it assigned a name automatically to the variable x. You can assign a custom name in the constructor like this:

`auto x = Var{10_m, "x"};`

And that's the name that'll be used when it's converted to a string.

So that's for printing the expression. If you want to evaluate its current value, use the dollar sign:

`cout << $(y) << endl;`

And that dollar sign will just return a value with the result type. It could be a real number, a distance, an angle, ... etc. Whatever the expression was supposed to return, it'll be the type of that value you get from the $() getter.

If you want to declare a pointer or a reference to an Active Expression, you can simply use the type `Expr`:

`Expr* ptr = &y;`

`Expr& ref = y;`

That way you could give its reference to something else. The original type would be a too long complicated template that's unique to each expression. So better just use auto and let the compiler do it for you. The only problem with using that generic pointer/reference is that you'll need to cast to the result type by yourself:

`cout << ptr->val<Distance>() << endl;`

`cout << ref.val<Distance>() << endl;`
