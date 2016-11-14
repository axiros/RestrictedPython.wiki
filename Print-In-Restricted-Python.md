# Features

* If print has no target write into a magic buffer called `printed`
* `printed` is a string containing all the print statements inside a scope.
* Scopes can be nested. For example:
```python
def a():
    print 'b'
    assert printed == 'b'

def b():
    print 'a'
    assert printed == 'a'

print 'c'
a()
b()
assert printed == 'c'
```
  In this example there a three different `printed`, each in its own scope.

* If print collector is not used, protect access to write via `_getattr_`
  For example `print >> ob, ...` is allowed, but a run time check like this is
  injected. `print >> (_ob if _getattr_(ob, 'write') else None), ...`

* Warn if `print` with print collector is used but no `printed`.
* Warn if `printed` is used but no `print` with print collector.

## Print as statement.

* There is a `ast.visit_Print` method where all the features above are easy to implement.
* `ast.vist_Func` and `ast.visit_Module` check if `print` or `printed` is used to inject the print collector.

The nested example above is converted to:
```python
def a():
    _print = _print_collector()
    print >> _print, 'b'
    assert _print() == 'b'

def b():
    _print = _print_collector()
    print >> _print, 'b'
    assert _print() == 'a'

_print = _print_collector()
print >> _print, 'c'
a()
b()
assert _print() == 'c'
```


## Print as function.

### Problem 1
No dedicated `ast.visit_Print` method. Instead `ast.Call` is used for print.
Sometimes it is hard to detect a print on `ast.Call.func`, for example here `ast.Call.func`
is just the result of another callable.
```python
def hmm():
    return print
hmm()('a b c')
```

### Problem 2
Hard to check/protect arguments on an ast level.
For example `print(**kwargs)` makes it impossible on an ast level to check if
`file` is used (to inject the print collector) and to inject the `_getattr_` to
protect `file.write`

### Problem 3
Nested scopes and `printed`. Example:
```python
def a(func):
    func('a')
    # printed here ?

a(print)
# printed here ?
```

### Solution proposal - 1

Replace `print` in `ast.Name` with `_print.print`.
The nested example from above would look like:
```python
def a():
    _print = _print_collector()
    _print.print('b')
    assert _print() == 'b'

def b():
    _print.print('a')
    assert _print() == 'a'

_print = _print_collector()
_print.print('c')
a()
b()
assert _print() == 'c'
```

Consequences.
* Feature complete
* `ast.Name` needs to be changed => All access to `print` and `printed` is handled there.
* `visit_FuncDef` and `visit_ModuleDef` from print as statement can be reused.
* `_getattr_` check of `file` must happen inside the print collector.
  I could think of giving `_getattr_` as an argument to `_print_collector()`.
  For example AccessControl does not know at startup/import time which `_getattr_` to use.
* Current API of the existing print collector changes. It gets this new method called `print`.
* Remove `print` from the builtins => If something slipped through the ast
  transformation potential calls to `print` get a `NameError`.
  I could even inject a safe print function inside the builtins for this case. Its implementation could:
  * refuse calls to print without `file` target.
   => No support for print collector / `printed`. This comes only via the ast transformations.
 * Call to `_getattr_` of the `file` argument.

### Solution proposal - 2

I thought there is a second proposal, but its too complicated and has too many
drawbacks. The only advantage it, that the API of the existing print collector
does not change.

