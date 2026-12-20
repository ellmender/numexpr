=========================
ellmender-numexpr 2.14.3
=========================

ellmender-numexpr 2.14.3 is an unofficial release of the NumExpr fork
maintained by the ellmender. It includes upstream hardening for expression
sanitization in ``evaluate()``. The Python import is still ``numexpr``.

Project documentation is available at:

https://numexpr.readthedocs.io/

Changes from 2.14.2 to 2.14.3
-----------------------------

* Validate sanitized expressions before evaluation in both cached and
  uncached modes. See ``RELEASE_NOTES.rst`` for changes to error reporting.

What's Numexpr?
---------------

Numexpr is a fast numerical expression evaluator for NumPy.  With it,
expressions that operate on arrays (like "3*a+4*b") are accelerated
and use less memory than doing the same calculation in Python.

It has multi-threaded capabilities, as well as support for Intel's
MKL (Math Kernel Library), which allows an extremely fast evaluation
of transcendental functions (sin, cos, tan, exp, log...) while
squeezing the last drop of performance out of your multi-core
processors.  Look here for a some benchmarks of numexpr using MKL:

https://github.com/pydata/numexpr/wiki/NumexprMKL

Its only dependency is NumPy (MKL is optional), so it works well as an
easy-to-deploy, easy-to-use, computational engine for projects that
don't want to adopt other solutions requiring more heavy dependencies.

Where I can find Numexpr?
-------------------------

The fork is hosted at https://github.com/ellmender/numexpr. The original
project is at https://github.com/pydata/numexpr. The fork distribution
is named ``ellmender-numexpr`` and this release is intended for TestPyPI.

Documentation is hosted at:

http://numexpr.readthedocs.io/en/latest/

Share your experience
---------------------

Let us know of any bugs, suggestions, gripes, kudos, etc. you may
have.

Enjoy data!
