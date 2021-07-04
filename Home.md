## Minimal example _math_func.py_

```
import pytest

def inc(x):
    return x + 1

def test_answer():
    assert inc(3) == 4
```

Run example:
`(env) PS C:\Users\cweic\code\playground4> pytest .\math_func.py`

Output:
```
============================================================ 1 passed in 0.04s ============================================================= 
(env) PS C:\Users\cweic\code\playground4> pytest .\math_func.py
=========================================================== test session starts ============================================================
platform win32 -- Python 3.9.5, pytest-6.2.4, py-1.10.0, pluggy-0.13.1
rootdir: C:\Users\cweic\code\playground4
collected 1 item                                                                                                                             

math_func.py .  
============================================================ 1 passed in 0.03s ============================================================= 
(env) PS C:\Users\cweic\code\playground4> 

```