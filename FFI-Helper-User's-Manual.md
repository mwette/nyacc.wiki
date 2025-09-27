\<!DOCTYPE html\>
```{=html}
<html>
```
```{=html}
<!-- Created by GNU Texinfo 7.1.1, https://www.gnu.org/software/texinfo/ -->
```
```{=html}
<head>
```
```{=html}
<meta http-equiv="Content-Type" content="text/html; charset=utf-8">
```
```{=html}
<!-- Copyright (C) 2017-2025 - Matthew Wette.

Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3 or
any later version published by the Free Software Foundation; with no
Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts.  A
copy of the license is included with the distribution as COPYING.DOC. -->
```
```{=html}
<title>
```
FFI Helper's Guide
```{=html}
</title>
```
```{=html}
<meta name="description" content="FFI Helper&rsquo;s Guide">
```
```{=html}
<meta name="keywords" content="FFI Helper&rsquo;s Guide">
```
```{=html}
<meta name="resource-type" content="document">
```
```{=html}
<meta name="distribution" content="global">
```
```{=html}
<meta name="Generator" content="texi2any">
```
```{=html}
<meta name="viewport" content="width=device-width,initial-scale=1">
```
`<link href="#Top" rel="start" title="Top">`{=html}
`<link href="dir.html#Top" rel="up" title="(dir)">`{=html}
`<link href="#Introduction" rel="next" title="Introduction">`{=html}
`<link href="dir.html#Top" rel="prev" title="(dir)">`{=html}
```{=html}
<style type="text/css">
<!--
a.copiable-link {visibility: hidden; text-decoration: none; line-height: 0em}
div.example {margin-left: 3.2em}
pre.format-preformatted {font-family: inherit}
span:hover a.copiable-link {visibility: visible}
strong.def-name {font-family: monospace; font-weight: bold; font-size: larger}
ul.mark-bullet {list-style-type: disc}
-->
</style>
```
```{=html}
</head>
```
```{=html}
<body lang="en">
```
::: format
```{=html}
<pre class="format-preformatted">FFI Helper User Guide
Matt Wette
May 2024
With NYACC Version 3.00.0
</pre>
```
:::

```{=html}
<div class="top-level-extent" id="Top">
```
::: nav-panel
```{=html}
<p>
```
Next:
`<a href="#Introduction" accesskey="n" rel="next">`{=html}Introduction`</a>`{=html},
Previous:
`<a href="dir.html#Top" accesskey="p" rel="prev">`{=html}(dir)`</a>`{=html},
Up:
`<a href="dir.html#Top" accesskey="u" rel="up">`{=html}(dir)`</a>`{=html}
 
```{=html}
</p>
```
:::

```{=html}
<h1 class="top" id="NYACC-FFI-Helper-Guide">
```
NYACC FFI Helper
Guide`<a class="copiable-link" href="#NYACC-FFI-Helper-Guide">`{=html}
¶`</a>`{=html}
```{=html}
</h1>
```
```{=html}
<p>
```
This is a user guide for the NYACC FFI Helper.
```{=html}
</p>
```
```{=html}
<hr>
```
`<a class="node" id="Introduction">`{=html}`</a>`{=html}

::: nav-panel
:::

```{=html}
<h3 class="heading" id="Introduction-1">
```
Introduction`<a class="copiable-link" href="#Introduction-1">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
```{=html}
<p>
```
NOTE: Parts of this manual are obsololete: the update for version 2 is
not complete.
```{=html}
</p>
```
```{=html}
<p>
```
The acronym FFI stands for "Foreign Function Interface". It refers to
the Guile facility for binding functions and variables from C source
libraries into Guile programs. This distribution provides utilities for
generating a loadable Guile module from a set of C declarations and
associated libraries. The C declarations can, and conventionally do,
come from naming a set of C include files. The nominal method for use is
to write a `<em class="emph">`{=html}ffi-module`</em>`{=html}
specification in a file which includes a
`<code class="code">`{=html}define-ffi-module`</code>`{=html}
declaration, and then use the command `<code class="code">`{=html}guild
compile-ffi`</code>`{=html} to produce an associated file of Guile
Scheme code.
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">$ guild compile-ffi ffi/cairo.ffi
wrote `ffi/cairo.scm'
</pre>
```
:::

```{=html}
<p>
```
The FH does not generate C code. The hooks to access functions in the
Cairo library are provided in 100% Guile Scheme via
`<code class="code">`{=html}(system foreign)`</code>`{=html}.
```{=html}
</p>
```
```{=html}
<p>
```
Since version 2.00, the FFI Helper uses it's own backend for using
bytevectors to handle C data. In previous versions, the module
`<code class="code">`{=html}(bytestructures guile)`</code>`{=html} was
used. The bytestructures implementation is still available by passing
`<code class="code">`{=html}-b bytestructures`</code>`{=html} to
`<code class="code">`{=html}guild compile-ffi`</code>`{=html}, or by
setting the environment variable
`<code class="code">`{=html}FFI_HELP_BACKEND=bytestructures`</code>`{=html}.
The bytestructures backend uses the
`<em class="emph">`{=html}scheme-bytestructures`</em>`{=html} package,
available from
`<a class="uref" href="https://github.com/TaylanUB/scheme-bytestructures">`{=html}https://github.com/TaylanUB/scheme-bytestructures`</a>`{=html}.
Releases are available at
`<a class="uref" href="https://github.com/TaylanUB/scheme-bytestructures/releases">`{=html}https://github.com/TaylanUB/scheme-bytestructures/releases`</a>`{=html}.
In this manual we only discuss use of the default
`<em class="emph">`{=html}cdata`</em>`{=html} backend implementation.
```{=html}
</p>
```
```{=html}
<p>
```
To generate Guile Scheme for smaller C code units one can write a
ffi-module with the
`<code class="code">`{=html}#:api-code`</code>`{=html} or import the
`<code class="code">`{=html}ffi-help`</code>`{=html} module an use the
functions `<code class="code">`{=html}load-include-file`</code>`{=html},
`<code class="code">`{=html}ccode-\>sexp`</code>`{=html}. The latter
functions are not well tested, though.
```{=html}
</p>
```
```{=html}
<p>
```
The compiler for the FFI Helper (FH) is based on the C parser and
utilities which are included in the
`<a class="uref" href="https://www.nongnu.org/nyacc">`{=html}`<small class="sc">`{=html}NYACC`</small>`{=html}`</a>`{=html}
package. Within the `<small class="sc">`{=html}NYACC`</small>`{=html}
distribution, there are a number of example dot-ffi files in the
directory `<samp class="file">`{=html}examples/ffi`</samp>`{=html}.
```{=html}
</p>
```
```{=html}
<p>
```
At runtime, after the FFI Helper has been used to create Scheme code,
the modules `<code class="code">`{=html}(nyacc foreign
cdata)`</code>`{=html} and `<code class="code">`{=html}(nyacc foreign
arch-info)`</code>`{=html} are required. No other code from the
`<small class="sc">`{=html}NYACC`</small>`{=html} distribution is
needed. However, note that the process of creating the Scheme output
depends on reading system headers, so the generated code may well
contain operating system and machine dependencies. If you copy code to a
new machine, you should re-run `<code class="code">`{=html}guild
compile-ffi`</code>`{=html}.
```{=html}
</p>
```
```{=html}
<p>
```
You are probably hoping to see an example, so let's try one.
```{=html}
</p>
```
```{=html}
<p>
```
This is a small FH example to illustrate its use. We will start with the
`<a class="uref" href="cairographics.org">`{=html}Cairo`</a>`{=html}
package because that is the first one I started with in developing the
FFI Helper. Say you are an avid Guile user and want to be able to use
Cairo in Guile. On most systems Cairo comes with the associated
`<em class="emph">`{=html}pkg-config`</em>`{=html} support files; this
demo depends on that support.
```{=html}
</p>
```
```{=html}
<p>
```
Warning: The FFI Helper package is under active development and there is
some chance the following example will cease to work in the future.
```{=html}
</p>
```
```{=html}
<p>
```
If you want to follow along and are working in the distribution tree,
you should source the file
`<samp class="file">`{=html}env.sh`</samp>`{=html} in the
`<samp class="file">`{=html}examples`</samp>`{=html} directory.
```{=html}
</p>
```
```{=html}
<p>
```
By practice, I like to put all FH generated modules under a directory
called `<samp class="file">`{=html}ffi/`</samp>`{=html}, so we will do
that. We start by generating, in the
`<samp class="file">`{=html}ffi`</samp>`{=html} directory, a file named
`<samp class="file">`{=html}cairo.ffi`</samp>`{=html} with the following
contents:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(define-ffi-module (ffi cairo)
  #:pkg-config &quot;cairo&quot;
  #:include '(&quot;cairo.h&quot; &quot;cairo-pdf.h&quot; &quot;cairo-svg.h&quot;))
</pre>
```
:::

```{=html}
<p>
```
To generate a Guile module you execute
`<code class="code">`{=html}guild`</code>`{=html} as follows:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">$ guild compile-ffi ffi/cairo.ffi
compiling `ffi/cairo.ffi' ...
... wrote `ffi/cairo.scm'
compiling `ffi/cairo.scm' ...
... wrote `cairo.scm.go'
</pre>
```
:::

```{=html}
<p>
```
Though the file
`<samp class="file">`{=html}cairo/cairo.ffi`</samp>`{=html} is only
three lines long, the file
`<samp class="file">`{=html}ffi/cairo.scm`</samp>`{=html} will be over
five thousand lines long. It looks something like the following:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(define-module (ffi cairo)
  #:use-module ((system foreign) #:prefix ffi:)
  #:use-module (system foreign-library)
  #:use-module (nyacc foreign cdata))

;; extern int cairo_version(void);
(define-public cairo_version
  (let ((~proc (delay (ffi:pointer-&gt;procedure
                        ffi:int
                        (foreign-pointer-search &quot;cairo_version&quot;)
                        (list)))))
    (lambda () (let () ((force ~proc))))))

...

(define-public cairo_matrix_t
  (name-ctype
    'cairo_matrix_t
    (cstruct
      (list `(xx ,(cbase 'double))
            `(yx ,(cbase 'double))
            `(xy ,(cbase 'double))
            `(yy ,(cbase 'double))
            `(x0 ,(cbase 'double))
            `(y0 ,(cbase 'double))))))
(define-public cairo_matrix_t*
  (name-ctype
    'cairo_matrix_t*
    (cpointer cairo_matrix_t)))

... <i class="i">many, many more declarations</i> ...

;; access to enum symbols and #define'd constants:
(define ffi-cairo-symbol-tab
  '((CAIRO_SVG_UNIT_PERCENT . 9)
    (CAIRO_SVG_UNIT_PC . 8)
    (CAIRO_SVG_UNIT_PT . 7)
    ... <i class="i">more constants</i> ...
    ))
(define ffi-cairo-symbol-val
  (lambda (k)
    (or (assq-ref ffi-cairo-symbol-tab k))))
(export ffi-cairo-symbol-val)

... <i class="i">more</i> ...

</pre>
```
:::

```{=html}
<p>
```
Note that from the `<em class="emph">`{=html}pkg-config`</em>`{=html}
spec the FH compiler picks up the required libraries to bind in. Also,
`<code class="code">`{=html}#define`</code>`{=html} based constants, as
well as those defined by enums, are provided in a lookup function
`<code class="code">`{=html}ffi-cairo-symbol-val`</code>`{=html}. So,
for example
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">guile&gt; (use-modules (ffi cairo))
;;; ffi/cairo.scm:6112:11: warning:
    possibly unbound variable `cairo_raster_source_acquire_func_t*'
;;; ffi/cairo.scm:6115:11: warning:
    possibly unbound variable `cairo_raster_source_release_func_t*'
guile&gt; (ffi-cairo-symbol-val 'CAIRO_FORMAT_ARGB32))
$1 = 0
</pre>
```
:::

```{=html}
<p>
```
We will discuss the warnings later. They are signals that extra code
needs to be added to the ffi module. But you see how the constants (but
not CPP function macros) can be accessed.
```{=html}
</p>
```
```{=html}
<p>
```
Let's try something more useful: a real program. Create the following
code in a file, say
`<code class="code">`{=html}cairo-demo.scm`</code>`{=html}, then fire up
a Guile session and `<code class="code">`{=html}load`</code>`{=html} the
file.
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(use-modules (ffi cairo))
(define srf (cairo_image_surface_create 'CAIRO_FORMAT_ARGB32 200 200))
(define cr (cairo_create srf))
(cairo_move_to cr 10.0 10.0)
(cairo_line_to cr 190.0 10.0)
(cairo_line_to cr 190.0 190.0)
(cairo_line_to cr 10.0 190.0)
(cairo_line_to cr 10.0 10.0)
(cairo_stroke cr)
(cairo_surface_write_to_png srf &quot;cairo-demo.png&quot;)
(cairo_destroy cr)
(cairo_surface_destroy srf)
</pre>
```
:::

::: example
```{=html}
<pre class="example-preformatted">guile&gt; (load &quot;cairo-demo.scm&quot;)
...
;;; compiled /.../cairo-demo.scm.go
guile&gt;
</pre>
```
:::

```{=html}
<p>
```
If we set up everything correctly we should have generared the target
file `<samp class="file">`{=html}cairo-demo.png`</samp>`{=html} which
contains the image of a square. A few items in the above code are
notable. First, the call to
`<code class="code">`{=html}cairo_image_surface_create`</code>`{=html}
accepted a symbolic form
`<code class="code">`{=html}'CAIRO_FORMAT_ARGB32`</code>`{=html} for the
format argument. It would have also accepted the associated constant
`<code class="code">`{=html}0`</code>`{=html}. In addition, procedures
declared in `<code class="code">`{=html}(ffi cairo)`</code>`{=html} will
accept Scheme strings where the C function wants "pointer to string."
```{=html}
</p>
```
```{=html}
<p>
```
Now try this in your Guile session:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">guile&gt; srf
$4 = #&lt;cdata cairo_surface_t* 0x7fda53e01880&gt;
guile&gt; cr
$5 = #&lt;cdata cairo_t* 0x7fda54828800&gt;
</pre>
```
:::

```{=html}
<p>
```
Note that the FH keeps track of the C types you use. This can be useful
for debugging (at a potential cost of bloating the namespace). The
constants you see are the pointer values. But it goes further. Let's
generate a matrix type:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">guile&gt; (use-modules (nyacc foreign cdata))
guile&gt; (define m (make-cdata cairo_matrix_t))
guile&gt; m
$6 = #&lt;cdata cairo_matrix_t 0x7056028777a0&gt;
guile&gt; (cdata&amp; m)
$7 = #&lt;cdata cairo_matrix_t* 0x7055f7da7b30&gt;
</pre>
```
:::

```{=html}
<p>
```
When it comes to C APIs that expect the user to allocate memory for a
structure and pass the pointer address to the C function, FH provides a
solution:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">guile&gt; (cairo_get_matrix cr (cdata&amp; m))
guile&gt; (cdata-ref m 'xx)
$8 = 1.0
</pre>
```
:::

```{=html}
<p>
```
But the FFI helper can also be used on a per declaration basis, but you
must first import the proper modules and libraries. This functionality
is still under development.
```{=html}
</p>
```
```{=html}
<p>
```
The following example shows how to convert to scheme code using the
procedure `<code class="code">`{=html}ccode-\>sexp`</code>`{=html}:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">guile&gt; (use-modules (nyacc lang c99 ffi-help))
guile&gt; (define sx (ccode-&gt;sexp &quot;struct foo { int x; };&quot;))
guile&gt; ,pp sx
$4 = (begin
  (define-public struct-foo
    (name-ctype
      'struct-foo
      (cstruct (list `(x ,(cbase 'int))))))
  (define-public struct-foo*
    (name-ctype 'struct-foo* (cpointer struct-foo))))
guile&gt; (eval sx (current-module))    
guile&gt; struct-foo
$5 = #&lt;ctype struct struct-foo 0x73af1fc95480&gt;
</pre>
```
:::

```{=html}
<h3 class="heading" id="Common-Errors">
```
Common Errors`<a class="copiable-link" href="#Common-Errors">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
::: example
```{=html}
<pre class="example-preformatted">Wrong type argument in position 1 (expecting PRIMITIVE_P):
  #&lt;procedure 7fed1234 (_ _ _ _)&gt;
</pre>
```
:::

```{=html}
<p>
```
This typically indicates that a lambda form passed to a ffi-data
procedure.
```{=html}
</p>
```
```{=html}
<h3 class="heading" id="The-Guile-Foreign-Function-Interface">
```
The Guile Foreign Function
Interface`<a class="copiable-link" href="#The-Guile-Foreign-Function-Interface">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
```{=html}
<p>
```
Guile has an API, called the Foreign Function Interface, which allows
one to avoid writing and compiling C wrapper code in order to access C
coded libraries. The API is based on
`<code class="code">`{=html}libffi`</code>`{=html} and is covered in the
Guile Reference Manual. We review some important bits here. For more
insight you should read the relevant sections in the Guile Reference
Manual. For more info on libffi internals visit
`<a class="uref" href="https://github.com/libffi/libffi">`{=html}libffi`</a>`{=html}.
```{=html}
</p>
```
```{=html}
<p>
```
The relevant procedures used by the FH are
```{=html}
</p>
```
```{=html}
<dl class="table">
```
```{=html}
<dt>
```
`<code class="code">`{=html}foreign-library-pointer`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
generates Scheme-level pointer to a C function or data
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}pointer-\>procedure`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
geneates a Scheme lambda given C function signature
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}dynamic-pointer`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
provides access to global C variables
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}string-\>pointer`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
converts a Scheme string to a Guile pointer
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}pointer-\>string`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
converts Guile pointer for C string to a Scheme string
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
</dl>
```
```{=html}
<p>
```
Several of the above require import one or both of the modules
`<code class="code">`{=html}(system foreign)`</code>`{=html} and
`<code class="code">`{=html}(system foreign-library`</code>`{=html}.
```{=html}
</p>
```
```{=html}
<p>
```
In order to generate a Guile procedure wrapper for a function, say
`<code class="code">`{=html}int foo(char \*str)`</code>`{=html}, in some
foreign library, say
`<samp class="file">`{=html}libbar.so`</samp>`{=html}, you can use
something like the following:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(use-modules (system foreign))
(define foo (pointer-&gt;procedure
             int
             (foreign-library-pointer &quot;foo&quot; &quot;libbar&quot;)
             (list '*)))
</pre>
```
:::

```{=html}
<p>
```
The argument `<code class="code">`{=html}int`</code>`{=html} is a
variable name for the return type, the next argument is an expression
for the function pointer and the third argument is an expression for the
function argument list. To execute the function, which expects a C
string, you use something like
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(define result-code (foo (string-&gt;pointer &quot;hello&quot;)))
</pre>
```
:::

```{=html}
<p>
```
If you want to try a real example, this should work:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">guile&gt; (use-modules (system foreign))
guile&gt; (define strlen
          (pointer-&gt;procedure
           int (dynamic-func &quot;strlen&quot; (dynamic-link)) (list '*)))
guile&gt; (strlen (string-&gt;pointer &quot;hello, world&quot;))
$1 = 12
</pre>
```
:::

```{=html}
<p>
```
It is important to realize that internally Guile takes care of
converting Scheme arguments to and from C types. Scheme does not have
the same type system as C and the Guile FFI is somewhat forgiving here.
When we declare a C function interface with, say, an uint32 argument
type, in Scheme you can pass an exact numeric integer. The FH attempts
to be even more forgiving, allowing one to pass symbols where C enums
(i.e., integers) are expected.
```{=html}
</p>
```
```{=html}
<p>
```
As mentioned, access to libraries not compiled into Guile is
accomplished via
`<code class="code">`{=html}foreign-library-pointer`</code>`{=html}.
`<br>`{=html}FIXME: update this. `<br>`{=html}To link the shared library
`<samp class="file">`{=html}libfoo.so`</samp>`{=html} into Guile one
would write something like the following:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(define foo-lib (dynamic-link &quot;libfoo&quot;))
</pre>
```
:::

```{=html}
<p>
```
Note that Guile takes care of dealing with the file extension (e.g.,
`<samp class="file">`{=html}.so`</samp>`{=html}). Where Guile looks for
libraries is system dependent, but usually it will find shared objects
in the following
```{=html}
</p>
```
```{=html}
<ul class="itemize mark-bullet">
```
```{=html}
<li>
```
`<code class="code">`{=html}(assq-ref %guile-build-info
'libdir)`</code>`{=html}
```{=html}
</li>
```
```{=html}
<li>
```
`<code class="code">`{=html}(assq-ref %guile-build-info
'extensiondir)`</code>`{=html}
```{=html}
</li>
```
```{=html}
<li>
```
`<samp class="file">`{=html}/usr/lib`</samp>`{=html} on GNU/Linux and
macOS
```{=html}
</li>
```
```{=html}
<li>
```
\$DYLD_LIBRARY_PATH on GNU/Linux and macOS
```{=html}
</li>
```
```{=html}
<li>
```
directories listed in /etc/ld.so.conf on GNU/Linux
```{=html}
</li>
```
```{=html}
</ul>
```
```{=html}
<p>
```
When used with no argument
`<code class="code">`{=html}dynamic-link`</code>`{=html} returns a
handle for objects already linked with Guile. The procedure
`<code class="code">`{=html}dynamic-link`</code>`{=html} returns a
library handle for acquiring function and variable handles, or pointers,
for objects (e.g., a pointer for a function) in the library.
Theoretically, once a library has been dynamically linked into Guile,
the expression
`<code class="code">`{=html}(dynamic-link)`</code>`{=html} (with no
argument) should suffice to provide a handle to acquire object handles,
but I have found this is not always the case. The FH will try all
library handles defined by a ffi module to acquire object pointers.
```{=html}
</p>
```
```{=html}
<h3 class="heading" id="The-C_002ddata-Module">
```
The C-data
Module`<a class="copiable-link" href="#The-C_002ddata-Module">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
```{=html}
<p>
```
Explanation of the C-data module is provided in a separate document.
```{=html}
</p>
```
```{=html}
<h3 class="heading" id="The-FFI-Helper-Design">
```
The FFI Helper
Design`<a class="copiable-link" href="#The-FFI-Helper-Design">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
```{=html}
<p>
```
In this section we hope to provide some insight into the FH works. The
FH specification, via the dot-ffi file, determines the set of
declarations which will be included in the target Guile module. If there
is no declartion filter, then all the declarations from the specified
set of include files are targeted. With the use of a declaration filter,
this set can be reduced. By declaration we mean typedefs, aggregate
definitions (i.e., structs and unions), function declarations, and
external variables.
```{=html}
</p>
```
```{=html}
<p>
```
In the C language typedefs define type aliases, so there is no harm in
expanding typedefs which appear outside the specification. For example,
say the file `<samp class="file">`{=html}foo.h`</samp>`{=html} includes
a declaration for the typedef
`<code class="code">`{=html}foo_t`</code>`{=html} and the file
`<samp class="file">`{=html}bar.h`</samp>`{=html} includes a declaration
for the typedef `<code class="code">`{=html}bar_t`</code>`{=html}.
Furthermore, suppose `<code class="code">`{=html}foo_t`</code>`{=html}
is a struct that references
`<code class="code">`{=html}bar_t`</code>`{=html}. Then the FH will
preserve the typedef `<code class="code">`{=html}foo_t`</code>`{=html}
but expand `<code class="code">`{=html}bar_t`</code>`{=html}. That is,
if the declarations are
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">typedef int bar_t;   /* from bar.h */
typedef struct { bar_t x; double y; } foo_t; /* from foo.h */
</pre>
```
:::

```{=html}
<p>
```
then the FH will treat `<code class="code">`{=html}foo_t`</code>`{=html}
as if it had been declared as
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">typedef struct { int x; double y; } foo_t; /* from foo.h */
</pre>
```
:::

```{=html}
<p>
```
When it comes to handling C types in Scheme the FH tries to leave base
types (i.e., numeric types) alone and uses its own type system, based on
Guiles `<em class="emph">`{=html}structs`</em>`{=html} and associated
`<em class="emph">`{=html}vtables`</em>`{=html}, for structs, unions,
function types and pointer types. Enum types are handled specially as
described below. The FH type system associates with each type a number
of procedures. One of these is the printer procedure which provided the
association of type with output seen in the demo above.
```{=html}
</p>
```
```{=html}
<p>
```
One of the challenges in automating C-Scheme type conversion is that C
code uses a lot of pointers. So as the FH generates types for
aggregates, it will automatically generate types for associated
pointers. For example, in the case above with
`<code class="code">`{=html}foo_t`</code>`{=html} the FH will generate
an aggregate type named
`<code class="code">`{=html}foo_t`</code>`{=html} and a pointer type
named `<code class="code">`{=html}foo_t*`</code>`{=html}. In addition
the FH generates code to link these two together so that, given an
object `<code class="code">`{=html}f1`</code>`{=html} of type
`<code class="code">`{=html}foo_t`</code>`{=html}, the expression
`<code class="code">`{=html}(cdata& f1)`</code>`{=html} will generate an
object of type `<code class="code">`{=html}foo_t*`</code>`{=html}. This
makes the task of generating an object value in Scheme, and then passing
the pointer to that value as an argument to a FFI-generated procedure,
easy. The inverse operation `<code class="code">`{=html}(cdata\*
f1\*`</code>`{=html} is also provided. Note that sometimes the C code
needs to work with pointer pointer types. The FH does not produce
double-pointers and in that case, the user must add code to the FH
module defintion to support the required additional type (e.g.,
`<code class="code">`{=html}foo_t\*\*`</code>`{=html}).
```{=html}
</p>
```
`<br>`{=html}
```{=html}
<p>
```
FIXME: Need to re-write this.
```{=html}
</p>
```
```{=html}
<p>
```
In addition, the FH type system provides unwrap and wrap procedures used
internal to ffi-generated modules for function calls. These convert FH
types to and from objects of type expected by Guile's FFI interface. For
example, the unwrap procedure associated with the FH pointer type
`<code class="code">`{=html}foo_t*`</code>`{=html} will convert an
`<code class="code">`{=html}foo_t*`</code>`{=html} object to a Guile
`<code class="code">`{=html}pointer`</code>`{=html}. Similarly, on
return the wrap procedure are applied to convert to FH types. When the
FH generates a type, for example
`<code class="code">`{=html}foo_t`</code>`{=html} it also generates an
exported procedure
`<code class="code">`{=html}make-foo_t`</code>`{=html} that users can
use to build an object of that type. The FH also generates a predicate
`<code class="code">`{=html}foo_t?`</code>`{=html} to determine if an
object is of that type. The `<code class="code">`{=html}(system
ffi-help-rt)`</code>`{=html} module provides a procedure
`<code class="code">`{=html}fh-object-ref`</code>`{=html} to convert an
object of type `<code class="code">`{=html}foo_t`</code>`{=html} to the
underlying bytevector representation. For numeric and pointer types,
this will generate a number and for aggregate types, a bytestructure.
Additional arguments to
`<code class="code">`{=html}fh-object-ref`</code>`{=html} for aggregates
work as with the bytestructures package and enable selection of
components of the aggregate. Note that the underlying type for a
bytestructure pointer is an integer.
```{=html}
</p>
```
```{=html}
<p>
```
Enums are handled specially. In C, enums are represented by integers.
The FH does not generate types for C enums or C enum typedefs. Instead,
the FH defines unwrap and wrap procedures to convert Scheme values to
and from integers, where the Scheme values can be integers or symbols.
For example, if, in C, the enum typedef
`<code class="code">`{=html}baz_t`</code>`{=html} has element
`<code class="code">`{=html}OPTION_A`</code>`{=html} with value 1, a
procedure expecting an argument of type
`<code class="code">`{=html}baz_t`</code>`{=html} will accept the symbol
`<code class="code">`{=html}'OPTION_A`</code>`{=html} or the integer
`<code class="code">`{=html}1`</code>`{=html}.
```{=html}
</p>
```
```{=html}
<p>
```
Where the FH generates types, the underlying representation is a
`<em class="emph">`{=html}bytestructure descriptor`</em>`{=html}. That
is, the FH types are essentially a layer on top of a bytestructure. The
layer provides identification seen at the Guile REPL, unwrap and wrap
procedures which are used in function handling (not normally visible to
the user) and procedures to convert types to and from pointier-types.
```{=html}
</p>
```
```{=html}
<p>
```
For base types (e.g., `<code class="code">`{=html}int`</code>`{=html},
`<code class="code">`{=html}double`</code>`{=html}) the FH uses the
associated Scheme values or the associated bytestructures values. (I
think this is all bytestructure values now.)
```{=html}
</p>
```
```{=html}
<p>
```
The underlying representation of bytestructure values is
`<em class="emph">`{=html}bytevectors`</em>`{=html}. See the Guile
Reference Manual for more information on this datatype.
```{=html}
</p>
```
```{=html}
<p>
```
The following routines are user-level procedures provided by the
```{=html}
</p>
```
```{=html}
<p>
```
You can pass a bytestructure struct value:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">guile&gt; (make-ENTRY `((key 0) (data 0)))
#&lt;ENTRY 0x18a10b0&gt;
</pre>
```
:::

```{=html}
<p>
```
TODO: should we support `<code class="code">`{=html}(make-ENTRY 0
0)`</code>`{=html} ?
```{=html}
</p>
```
```{=html}
<h3 class="heading" id="Creating-FFI-Modules-with-_0028nyacc-lang-c99-ffi_002dhelp_0029">
```
Creating FFI Modules with `<code class="code">`{=html}(nyacc lang c99
ffi-help)`</code>`{=html}`<a class="copiable-link" href="#Creating-FFI-Modules-with-_0028nyacc-lang-c99-ffi_002dhelp_0029">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
::: example
```{=html}
<pre class="example-preformatted">(define ffi-module <var class="var">module-name</var> ...)
</pre>
```
:::

```{=html}
<dl class="table">
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:pkg-config`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This option take a single string argument which provides the name used
for the `<em class="emph">`{=html}pkg-config`</em>`{=html} program. Try
`<code class="code">`{=html}man pkg-config`</code>`{=html}.
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:include`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This form, with expression argument, indicates the list of include files
to be processed at the top level. Without use of the
`<code class="code">`{=html}#:inc-filter`</code>`{=html} form, only
declarations in these files will be output. To constrain the set of
declarations output use the
`<code class="code">`{=html}#:decl-filter`</code>`{=html} form.
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:inc-filter`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This form, with predicate procedure argument taking the form
`<code class="code">`{=html}(proc file-spec path-spec)`</code>`{=html},
is used to indicate which includes beyond the top-level should have
processed declarations emitted in the output. The
`<code class="code">`{=html}file-spec`</code>`{=html} argument is a
string as parsed from
`<code class="code">`{=html}#include`</code>`{=html} statements in the C
code, including brackets or double quotes (e.g.,
`<code class="code">`{=html}\"\<stdio.h\>\"`</code>`{=html},
`<code class="code">`{=html}\"&quot;foo.h&quot;\"`</code>`{=html}). The
`<code class="code">`{=html}path-spec`</code>`{=html} is the full path
to the file.
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:use-ffi-module`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This form, with literal module-type argument (e.g.,
`<code class="code">`{=html}(ffi glib)`</code>`{=html}), indicates
dependency on declarations from another processed ffi module. For
example, the ffi-module for `<code class="code">`{=html}(ffi
gobject)`</code>`{=html} includes the form
`<code class="code">`{=html}#:use-ffi-module (ffi glib)`</code>`{=html}.
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:decl-filter`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This form, with a predicate procedure argument, is used to restrict
which declarations should be processed for output. The single argument
is either a string or a pair. The string form is used for simple
identifiers and the pair is used for struct, union and enum forms from
the C code (e.g., `<code class="code">`{=html}(struct .
\"foo\")`</code>`{=html}).
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:library`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This form, with a list of strings, indicates which (shared object)
libraries need to be loaded. The formmat of each string in the list
should be as provided to the
`<code class="code">`{=html}dynamic-link`</code>`{=html} form in Guile.
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:renamer`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
The argument is a procedure of the form `<code class="code">`{=html}proc
name ctxt)`</code>`{=html} where
`<var class="var">`{=html}name`</var>`{=html} is a string for the name
being translated and `<var class="var">`{=html}ctxt`</var>`{=html} is
the context. The context can be
```{=html}
</p>
```
```{=html}
<dl class="table">
```
```{=html}
<dt>
```
`<code class="code">`{=html}field`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
field in a struct or union
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}enum`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
name of an enum
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}type`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
name of a typedef, struct, union or enum definition
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}function`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
name of a function
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}variable`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
name of an extern variable
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
</dl>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:cpp-defs`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This form, with a list of strings, provides extra C preprodessor
definitions to be used in processing the header files. The defines take
the form
`<code class="code">`{=html}\"SYM=`</code>`{=html}`<var class="var">`{=html}val`</var>`{=html}`<code class="code">`{=html}\"`</code>`{=html}.
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:inc-dirs`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This form, with a list of strings, provides extra directories in which
to search for include files.
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:inc-help`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
todo
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:api-code`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
todo
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:def-keepers`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This form, with a list of strings, provides extra (non-function) C
preprocessor macro definitions that should be included in the output.
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
</dl>
```
::: example
```{=html}
<pre class="example-preformatted">  #:library '(&quot;libcairo&quot; &quot;libmisc&quot;)
  #:inc-dirs '(&quot;/opt/local/include/cairo&quot; &quot;/opt/local/include&quot;)
  #:renamer (string-renamer
         (lambda (n)
           (if (string=? &quot;cairo&quot; (substring n 0 5)) n
           (string-append &quot;cairo-&quot; n))))
  #:pkg-config &quot;cairo&quot;
  #:include '(&quot;cairo.h&quot; &quot;cairo-svg.h&quot;)
  #:inc-help (cond
              ((string-contains %host-type &quot;darwin&quot;)
               '((&quot;__builtin&quot; &quot;__builtin_va_list=void*&quot;)
                 (&quot;sys/cdefs.h&quot; &quot;__DARWIN_ALIAS(X)=&quot;)))
              (else '()))
  #:decl-filter (string-member-proc
         &quot;cairo_t&quot; &quot;cairo_status_t&quot; &quot;cairo_surface_t&quot;
                 &quot;cairo_create&quot; &quot;cairo_svg_surface_create&quot;
                 &quot;cairo_destroy&quot; &quot;cairo_surface_destroy&quot;)
  #:export (make-cairo-unit-matrix)
</pre>
```
:::

```{=html}
<p>
```
Another decl-filter, useful for debugging.
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">  #:decl-filter (lambda (k)
                  (cond
                   ((member k '(
                                &quot;cairo_t&quot; &quot;cairo_status_t&quot;
                                &quot;cairo_glyph_t&quot; &quot;cairo_path_data_t&quot;
                )) #t)
                   ((equal? k '(union . &quot;union-_cairo_glyph_t&quot;)) #t)
                   (else #f)))
</pre>
```
:::

```{=html}
<h3 class="heading" id="Direct-Usage">
```
Direct Usage`<a class="copiable-link" href="#Direct-Usage">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
```{=html}
<p>
```
Work to go here:
```{=html}
</p>
```
```{=html}
<dl class="first-deffn">
```
```{=html}
<dt class="deffn" id="index-load_002dinclude_002dfile">
```
[Procedure:
]{.category-def}`<strong class="def-name">`{=html}load-include-file`</strong>`{=html}
`<var class="def-var-arguments">`{=html}filename \[#pkg-config
pkg\]`</var>`{=html}`<a class="copiable-link" href="#index-load_002dinclude_002dfile">`{=html}
¶`</a>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This is the functionality that Ludo was asking for: to be at guile
prompt and be able to issue
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(use-modules (nyacc lang c99 ffi-help))
(load-include-file &quot;cairo.h&quot; #:pkg-config &quot;cairo&quot;)
</pre>
```
:::

```{=html}
</dd>
```
```{=html}
</dl>
```
::: example
```{=html}
<pre class="example-preformatted">guile&gt; ,use (nyacc lang c99 ffi-help)
guile&gt; (load-include-file &quot;cairo.h&quot; #:pkg-config &quot;cairo&quot;)
;; wait a while
guile&gt; ...
</pre>
```
:::

```{=html}
<h3 class="heading" id="Tuning-and-Debugging">
```
Tuning and
Debugging`<a class="copiable-link" href="#Tuning-and-Debugging">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
```{=html}
<p>
```
Since this is not all straightforward you will get errors.
```{=html}
</p>
```
```{=html}
<p>
```
Method
```{=html}
</p>
```
```{=html}
<ol class="enumerate">
```
```{=html}
<li>
```
compile-ffi with flag to echo declarations
```{=html}
</li>
```
```{=html}
<li>
```
compile -O0 the resulting scm file
```{=html}
</li>
```
```{=html}
<li>
```
guile -c '(use-modules (ffi mymod))'
```{=html}
</li>
```
```{=html}
</ol>
```
```{=html}
<h4 class="subheading" id="MAX_005fHEAP_005fSECTS">
```
`<code class="code">`{=html}MAX_HEAP_SECTS`</code>`{=html}`<a class="copiable-link" href="#MAX_005fHEAP_005fSECTS">`{=html}
¶`</a>`{=html}
```{=html}
</h4>
```
```{=html}
<p>
```
The message is
```{=html}
</p>
```
```{=html}
<blockquote class="quotation">
```
```{=html}
<p>
```
Too many heap sections: Increase MAXHINCR or MAX_HEAP_SECTS
```{=html}
</p>
```
```{=html}
</blockquote>
```
```{=html}
<p>
```
The message comes from the garbage collector. It means you've run out of
memory. I found that this actually came from a bug in the ff-compiler
which generated this code:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">  (bs:struct
    (list ...
          `(compose_buffer ,(bs:vector #f unsigned-int))
</pre>
```
:::

```{=html}
<p>
```
The original C declaration was
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">struct _GtkIMContextSimple {
  ...
  guint compose_buffer[7 + 1];
  ...
};
</pre>
```
:::

```{=html}
<p>
```
This bug, failure to evaluate
`<code class="code">`{=html}7+1`</code>`{=html} to an integer, was
fixed.
```{=html}
</p>
```
```{=html}
<h4 class="subheading" id="Trimming-Things-Down">
```
Trimming Things
Down`<a class="copiable-link" href="#Trimming-Things-Down">`{=html}
¶`</a>`{=html}
```{=html}
</h4>
```
```{=html}
<p>
```
After using the FFI Helper to provide code for some packages you may
notice that the quantity of code produced is large. For example, to
generate a guile interface for gtk2+, along with glib, gobject, pango
and gdk you will end up with over 100k lines of scm code. This may seem
bulky. Instead it may be preferable to generate a small number of calls
for gtk and work from there. In order to achieve this you could use the
`<code class="code">`{=html}#:api-code`</code>`{=html} or
`<code class="code">`{=html}#:decl-filter`</code>`{=html} options.
```{=html}
</p>
```
```{=html}
<p>
```
For example, in the expansion of the GLU/GL FFI module, called
`<samp class="file">`{=html}glugl.ffi`</samp>`{=html}, I found that a
very large number of declarations starting with
`<code class="code">`{=html}PF`</code>`{=html} were being generated. I
removed these using the
`<code class="code">`{=html}#:decl-filter`</code>`{=html} option:
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(define-ffi-module (ffi glugl)
  #:include '(&quot;GL/gl.h&quot; &quot;GL/glu.h&quot;)
  #:library '(&quot;libGLU&quot; &quot;libGL&quot;)
  #:inc-filter (lambda (spec path) (string-contains path &quot;GL/&quot; 0))
  #:decl-filter (lambda (n) (not (and (string? n) (string-prefix? &quot;PF&quot; n)))))
</pre>
```
:::

```{=html}
<p>
```
Using the option reduced
`<samp class="file">`{=html}glugl.scm`</samp>`{=html} from 59,274 lines
down to 15,354 lines.
```{=html}
</p>
```
```{=html}
<p>
```
As another example, if we wanted to just generate code for the gtk hello
world demo we could write
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(define-ffi-module (hack1)
  #:pkg-config &quot;gtk+-2.0&quot;
  #:api-code &quot;
  #include &lt;gtk2.h&gt;
  void gtk_init(int *argc, char ***argv);
  void gtk_container_set_border_width(GtkContainer *container,
       guint border_width);
  void gtk_container_add(GtkContainer *container, GtkWidget *widget);
  void gtk_widget_show(GtkWidget *widget);
  void gtk_main(void);
  &quot;)
</pre>
```
:::

```{=html}
<p>
```
Since the above example does not ask the FH to pull in typedef's then
the pointer types will be expanded to native. You could invent your own
types or echo the typedefs from the package headers
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">

</pre>
```
:::

```{=html}
<h4 class="subheading" id="Warning_003a-Possibly-Unbound-Variable">
```
Warning: Possibly Unbound
Variable`<a class="copiable-link" href="#Warning_003a-Possibly-Unbound-Variable">`{=html}
¶`</a>`{=html}
```{=html}
</h4>
```
::: {.example .smallexample}
```{=html}
<pre class="example-preformatted">;;; ffi/gtk2+.scm:3564:5: warning:
    possibly unbound variable `GtkEnumValue*'
;;; ffi/gtk2+.scm:3581:5: warning:
    possibly unbound variable `GtkFlagValue*'
;;; ffi/gtk2+.scm:10717:11: warning:
    possibly unbound variable `GtkAllocation*'
;;; ffi/gtk2+.scm:15107:15: warning:
    possibly unbound variable `GdkNativeWindow'
;;; ffi/gtk2+.scm:15122:15: warning:
    possibly unbound variable `GdkNativeWindow'
;;; ffi/gtk2+.scm:26522:11: warning:
    possibly unbound variable `GSignalCMarshaller'
;;; ffi/gtk2+.scm:62440:11: warning:
    possibly unbound variable `GdkNativeWindow'
;;; ffi/gtk2+.scm:62453:5: warning:
    possibly unbound variable `GdkNativeWindow'
</pre>
```
:::

```{=html}
<p>
```
When I see this I check the scm file and see one of many things
```{=html}
</p>
```
```{=html}
<dl class="table">
```
```{=html}
<dt>
```
`<code class="code">`{=html}(fht-unwrap GtkAllocation\*)`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
This usually means that
`<code class="code">`{=html}GtkAllocation`</code>`{=html} was somehow
defined but not the pointer type.
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
</dl>
```
```{=html}
<h4 class="subheading" id="Other">
```
Other`<a class="copiable-link" href="#Other">`{=html} ¶`</a>`{=html}
```{=html}
</h4>
```
```{=html}
<p>
```
User is responsible for calling string-\>pointer and pointer-\>string.
```{=html}
</p>
```
```{=html}
<p>
```
By definition: wrap is c-\>scm; unwrap is scm-\>c.
```{=html}
</p>
```
```{=html}
<p>
```
`<code class="code">`{=html}define-ffi-module`</code>`{=html} options:
```{=html}
</p>
```
```{=html}
<dl class="table">
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:decl-filter proc`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
proc is a prodicate taking a key of the form
`<code class="code">`{=html}\"name\"`</code>`{=html},
`<code class="code">`{=html}(struct . \"name\")`</code>`{=html},
`<code class="code">`{=html}(union . \"name\")`</code>`{=html} or
`<code class="code">`{=html}(enum . \"name\")`</code>`{=html}.
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:inc-filter proc`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:include expr`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
expr is string or list or procecure that evaluates to string or list
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:library expr`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
expr is string or list or procecure that evaluates to string or list
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:pkg-config string`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dt>
```
`<code class="code">`{=html}#:renamer proc`</code>`{=html}
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
procdure
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
</dl>
```
```{=html}
<p>
```
Here are the type of hacks I need to parse inside
`<samp class="file">`{=html}/usr/include`</samp>`{=html} with NYACC's
C99 parser. There is no such thing as a working C standard.
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(define cpp-defs
  (cond
   ((string-contains %host-type &quot;darwin&quot;)
    '(&quot;__GNUC__=6&quot;)
    (remove (lambda (s)
          (string-contains s &quot;_ENVIRONMENT_MAC_OS_X_VERSION&quot;))
        (get-gcc-cpp-defs)))
   (else '())))
(define fh-inc-dirs
  (append
   `(,(assq-ref %guile-build-info 'includedir) &quot;/usr/include&quot;)
   (get-gcc-inc-dirs)))
(define fh-inc-help
  (cond
   ((string-contains %host-type &quot;darwin&quot;)
    '((&quot;__builtin&quot;
       &quot;__builtin_va_list=void*&quot;
       &quot;__attribute__(X)=&quot;
       &quot;__inline=&quot; &quot;__inline__=&quot;
       &quot;__asm(X)=&quot; &quot;__asm__(X)=&quot;
       &quot;__has_include(X)=__has_include__(X)&quot;
       &quot;__extension__=&quot;
       &quot;__signed=signed&quot;
       )))
   (else
    '((&quot;__builtin&quot;
       &quot;__builtin_va_list=void*&quot; &quot;__attribute__(X)=&quot;
       &quot;__inline=&quot; &quot;__inline__=&quot;
       &quot;__asm(X)=&quot; &quot;__asm__(X)=&quot;
       &quot;__has_include(X)=__has_include__(X)&quot;
       &quot;__extension__=&quot;
       )))))
</pre>
```
:::

```{=html}
<h3 class="heading" id="The-Run_002dtime-Module-_0028system-ffi_002dhelp_002drt_0029">
```
The Run-time Module `<code class="code">`{=html}(system
ffi-help-rt)`</code>`{=html}`<a class="copiable-link" href="#The-Run_002dtime-Module-_0028system-ffi_002dhelp_002drt_0029">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
```{=html}
<p>
```
Here we provide details of the run-time support module.
```{=html}
</p>
```
```{=html}
<h3 class="heading" id="Work-to-Go">
```
Work to Go`<a class="copiable-link" href="#Work-to-Go">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
```{=html}
<dl class="table">
```
```{=html}
<dt>
```
02
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
if need foo_t pointer then I gen wrapper for foo_t\* but add foo_t to
*wrappers* so if I later run into need for foo_t may be prob
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
03
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
allow user to specify #:renamer (lambda (n) \"make_goo\" =\>
\"make-goo\")
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
04
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
Now the hard part if we want to reference other ffi-modules for types or
other c-routines. Say ffi-module foo defines foo_t now in ffi-module bar
we want to reference, but redefine, foo_t
```{=html}
</p>
```
::: example
```{=html}
<pre class="example-preformatted">(define-ffi-module (cairo cairo) ...)
(define-ffi-module (cairo cairo-svg) #:use-ffi-module (cairo cairo)
</pre>
```
:::

```{=html}
</dd>
```
```{=html}
<dt>
```
05
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
Should setters for `<code class="code">`{=html}bs:struct`</code>`{=html}
enum fields check for symbolic arg?
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
06
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
Use guardians for
`<code class="code">`{=html}cairo_destroy`</code>`{=html} and
`<code class="code">`{=html}cairo_surface_destroy`</code>`{=html}?
```{=html}
</p>
```
```{=html}
</dd>
```
```{=html}
<dt>
```
07
```{=html}
</dt>
```
```{=html}
<dd>
```
```{=html}
<p>
```
What about vectors? If `<code class="code">`{=html}foo(foo_t
x\[\]`</code>`{=html},
```{=html}
</p>
```
```{=html}
<ol class="enumerate">
```
```{=html}
<li>
```
user must make vector of foo_t
```{=html}
</li>
```
```{=html}
<li>
```
ffi-module author should generate a make-foo_t-vector procedure
```{=html}
</li>
```
```{=html}
</ol>
```
```{=html}
</dd>
```
```{=html}
</dl>
```
```{=html}
<h4 class="subheading" id="Completed">
```
Completed`<a class="copiable-link" href="#Completed">`{=html}
¶`</a>`{=html}
```{=html}
</h4>
```
```{=html}
<dl class="table">
```
```{=html}
<dt>
```
01
```{=html}
</dt>
```
```{=html}
<dd>
```
::: example
```{=html}
<pre class="example-preformatted">enum-wrap 0 =&gt; 'CAIRO_STATUS_SUCCESS
enum-unwrap 'CAIRO_STATUS_SUCCESS =&gt; 0
</pre>
```
:::

```{=html}
</dd>
```
```{=html}
</dl>
```
```{=html}
<h3 class="heading" id="Administrative-Items">
```
Administrative
Items`<a class="copiable-link" href="#Administrative-Items">`{=html}
¶`</a>`{=html}
```{=html}
</h3>
```
```{=html}
<h4 class="subheading" id="Installation">
```
Installation`<a class="copiable-link" href="#Installation">`{=html}
¶`</a>`{=html}
```{=html}
</h4>
```
::: example
```{=html}
<pre class="example-preformatted">./configure --prefix=xxx
make install
</pre>
```
:::

```{=html}
<h4 class="subheading" id="Reporting-Bugs">
```
Reporting Bugs`<a class="copiable-link" href="#Reporting-Bugs">`{=html}
¶`</a>`{=html}
```{=html}
</h4>
```
```{=html}
<p>
```
Please report bugs by navigating with your browser to
'`<code class="indicateurl">`{=html}https://savannah.nongnu.org/projects/nyacc`</code>`{=html}'
and select the "Submit New" item under the "Bugs" menu. Alternatively,
ask on the Guile user's mailing list
`<a class="email" href="mailto:guile-user@gnu.org">`{=html}guile-user@gnu.org`</a>`{=html}.
```{=html}
</p>
```
```{=html}
<h4 class="subheading" id="Notes">
```
Notes`<a class="copiable-link" href="#Notes">`{=html} ¶`</a>`{=html}
```{=html}
</h4>
```
```{=html}
<ol class="enumerate">
```
```{=html}
<li>
```
The following situation is a bit tricky for me.

::: example
```{=html}
<pre class="example-preformatted">typedef struct foo foo_t;
typedef foo_t bar_t;
struct foo { int a; };
int baz(foo_t *x);
</pre>
```
:::

```{=html}
<p>
```
Right now, on the first declaration I assign
`<code class="code">`{=html}foo_t`</code>`{=html} the type
`<code class="code">`{=html}fh-void`</code>`{=html}. The second
declaration is handled as a type-alias. When I get to the third
declaration I define the `<code class="code">`{=html}struct
foo`</code>`{=html} compound type, then re-define the
`<code class="code">`{=html}foo_t`</code>`{=html} as a compound type,
and it's pointer type (missed this first time).
```{=html}
</p>
```
```{=html}
</li>
```
```{=html}
</ol>
```
```{=html}
<h4 class="subheading" id="Copyright">
```
Copyright`<a class="copiable-link" href="#Copyright">`{=html}
¶`</a>`{=html}
```{=html}
</h4>
```
```{=html}
<p>
```
Copyright (C) 2017-2024 -- Matthew Wette.
```{=html}
</p>
```
```{=html}
<p>
```
Permission is granted to copy, distribute and/or modify this document
under the terms of the GNU Free Documentation License, Version 1.3 or
any later version published by the Free Software Foundation; with no
Invariant Sections, no Front-Cover Texts, and no Back-Cover Texts. A
copy of the license is included with the distribution as COPYING.DOC.
```{=html}
</p>
```
```{=html}
</div>
```
```{=html}
</body>
```
```{=html}
</html>
```
