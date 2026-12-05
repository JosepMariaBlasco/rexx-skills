---
name: oorexx-error-messages
description: >
  Use when changing ooRexx itself (main/trunk in SVN) so that it raises an
  error, or when code that lived outside ooRexx and raised its own .900
  user-defined errors (a package, an extension, a tool) becomes part of
  it: choosing or adding a message in rexxmsg.xml, regenerating the
  generated files, raising it from C++, the native API or Rexx, and
  updating the docs and the tests.
---

# Errors raised by ooRexx itself

This skill complements the committers' guide in RexxLA's maintenancedocs,
[`oorexx/Adding or changing an error message.md`](https://github.com/RexxLA/maintenancedocs/blob/main/oorexx/Adding%20or%20changing%20an%20error%20message.md).
Read that guide first: it has the procedure (edit `rexxmsg.xml`, regenerate
nine files with Xalan, commit them with the code, copy `errnums*.xml` to the
docs, update the tests). What follows is what the guide does not say: how to
choose a message, how to raise it, and what tends to go wrong.

## What this targets

ooRexx 5.3.0 in development, main/trunk in SVN (checked against r13815,
December 2026), and its test suite, test/trunk. The commands assume Linux
or macOS with Subversion, CMake and a C++ compiler, and Xalan-C
(`apt-get install xalan` on Debian and Ubuntu) to regenerate the message
files. Code that only builds on Windows needs a Windows build to check it.

## The rule

Everything that ships with ooRexx (the interpreter, the classes in
`rexx.img`, the extensions and packages installed with it) raises errors that
have a message of their own in `main/trunk/interpreter/messages/rexxmsg.xml`.
The `.900` subcodes (`Error_..._user_defined` in C++, `raise syntax nn.900`
in Rexx) are for users' programs only. Rick McGuire set this in
[bug #2203](https://sourceforge.net/p/oorexx/bugs/2203/), December 2026.

So when code that used to live outside ooRexx, and raised `.900` errors of
its own as any user program may, becomes part of it, each of those errors
gets a message: that is part of bringing it in.

## 1. Look for an existing message first

Messages should be as generic as possible, and many already are. Before you
add one, list the candidates under the code you would use, with their
substitutions shown as `&n`:

```python
import re
s = open('interpreter/messages/rexxmsg.xml').read()
for b in re.findall(r'<SubMessage>(.*?)</SubMessage>', s, re.S):
    c = re.search(r'<Code>(\d+)</Code>\s*<Subcode>(\d+)</Subcode>', b)
    n = re.search(r'<SymbolicName>(.*?)</SymbolicName>', b)
    t = re.search(r'<Text>(.*?)</Text>', b, re.S)
    if c and c.group(1) in ('40', '88', '93', '98'):     # the codes you consider
        text = re.sub(r'<Sub position="(\d)" name="\w+"/>', r'&\1', t.group(1))
        print(f"{c.group(1)}.{c.group(2)} {n.group(1)} | {' '.join(text.split())}")
```

Some that fit many situations: 88.908 (argument must not be a null string),
88.914 (must be an instance of a class), 88.916 (must be one of a list),
93.961 (must be a string or array object), 98.920 and 98.999 (unable to open
a file for writing or reading, with the result of `open`), 5.000 (system
resources exhausted; a code's base message, `Subcode` 000, which the script
above does not list). If the interpreter already raises an error for the same
situation elsewhere (for example 33.1 for NUMERIC FUZZ not below DIGITS), use
that one: the same mistake should give the same error everywhere.

When you add one, write it so that other places can use it too: put what
varies in substitutions (`Argument &1 must not contain &2; found &3.`), not
in the text.

## 2. Number it at the last moment

`Subcode` (per code) and `MessageNumber` (global) are taken from what is in
SVN. Other committers add messages too, so check again right before you
commit: if someone took your numbers, renumber, regenerate, and rebuild.
A message number only has to be unique; a subcode is part of what programs
see, so a clash there changes your code and your tests.

## 3. Raise it

- **Interpreter, C++:** `reportException(Error_Symbolic_name, a, b, c)`, up
  to four substitutions, each a `RexxObject *` (`new_string(...)`,
  `new_integer(...)`, an existing object; some overloads also take a
  `const char *` or a number), or an `ArrayClass *` with all of them.
- **Native API (extensions):** the names carry a `Rexx_` prefix.
  `context->ThrowException0(Rexx_Error_...)` for none,
  `ThrowException1`/`ThrowException2` for one or two,
  `context->ThrowException(Rexx_Error_..., context->ArrayOfThree(a, b, c))`
  for more; `RaiseException0/1/2` where the code uses those.
- **Rexx (packages, `.cls` files):** `raise syntax 88.941 array("JSON",
  description)`. The array is ADDITIONAL: item n fills `&n`. It can carry more
  items than the message uses; that is a way to give programs data (a line,
  a column) without putting it in the text.

## 4. It is a change of contract

Replacing a `.900` (or any code) changes what programs see: anyone who
catches the old code, compares `condition("O")~code`, or reads the old text
from `additional[1]` has to change. So:

- Find the users you can see: the test suite, other packages that catch the
  code (`catch syntax` with that number, `~code ==`), and the extension's own
  `CATCH`es.
- If the code belongs to someone else (a package with an author who is still
  around), ask before changing it, with the proposed texts.
- When the change is visible to users, add a line to `ReleaseNotes`.

## 5. Tests

- Grep `test/trunk` for the old code **and** for words of the old text:
  some tests check the message, not the code.
- `expectSyntax` compares the code as a string, as the condition gives it:
  write `33.1` and `48.3`, not `33.001` (that one fails as "raised
  unexpectedly").
- `expectSyntax((code, a, b, ...))` (an array) compares the substitutions,
  not the text. With a `.900` there was one substitution, the whole text;
  with the new message there are several.
- Add a test for each new message, checking its substitutions.

## 6. Practical traps

- **Regenerate before you change anything:** with `rexxmsg.xml` untouched,
  regeneration must leave `svn status` clean (the guide says why).
- **Windows-only code** (`SysDriveMap`, the Windows extensions) does not
  compile on Linux or macOS: build and test it on Windows before committing.
- **Line endings:** some files in SVN have CRLF and no `svn:eol-style`. A
  tool that rewrites line endings (Python's `open()` in text mode does)
  turns a three-line change into a whole-file diff. Before committing, count
  the changed lines per file (`svn diff`) and compare with what you meant to
  change.
- **Files prepared elsewhere:** if you apply files made on another machine,
  `svn up` first, then put them in place. The other way round, `svn up`
  tries to merge changes the files already have, and you get conflicts.
- **Build output:** with Xalan installed, the build writes the generated
  files into the source tree. If they show up as modified and you did not
  touch `rexxmsg.xml`, revert them and leave them out of your commit.

## In short

0. Never a `.900` from ooRexx's own code.
1. An existing message if one fits; a new, generic one if not.
2. Numbers from SVN, checked again just before the commit.
3. Regenerate, rebuild, and raise it the way the code around it does.
4. Treat it as a change of contract: find the users, ask the owner, add a
   release note when users see it.
5. Tests: the code as the condition gives it, the substitutions, a test for
   each new message.
6. Commit `main/trunk`, then the docs, then the tests, as the guide says.
