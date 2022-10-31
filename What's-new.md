## 0.8.0
***Breaking backwards compatibility to Python <3.10***
With conda finally moving to 3.10 as default, we can also get rid of an ugly construct and replace it with a beautiful *pattern matching* pattern.

Focusing on Python 3.11 now for various reasons. We can support 3.10, but don't expect help for anything lower (deprecated/broken APIs etc. make this a nasty affair).


## 0.7.4
*Sorry, there were issues with packaging/installation of the non-python files (templates for web messages) I didn't expect and I didn't think of making a pre-release. Just ignore these, nothing to see here.*

## 0.7.0 - ***!!! backwards incompatible !!!***
***We completely refactored and overhauled all of the code. Please `use.clean_slate()` if you're upgrading from a previous version.***
Mass tests indicate that 1148 out of 1321 packages from the conda distribution can now be directly auto_installed without issues.
We streamlined the whole workflow and added lots of functionality - Read below and check out our [Showcase](https://github.com/amogorkon/justuse/blob/unstable/docs/Showcase.ipynb) to learn more!

* `use(Path(...))` with a relative path now reliably uses the file of the calling function as reference (sounds simple but it's complicated as 💩).
* Trying to auto-install a package without version or hash will open a browser link to snyk.io to make sure you're not being typo-squatted and will print a line of code you can copy&paste for the next step.
* Trying to auto-install a package only specifying a version will now open a browser with a brython-powered html that allows you to select all the hashes for python-versions and platforms you want to support and generate a code snippet you can copy&paste into your code.
* Hashes work properly with hexdigests or JACK (encoding the hash using japanese, ascii, chinese and korean alphabets), whichever you prefer.
* You can now use our config (located in ~/.justuse-python/config.toml) to specify where packages should be downloaded, venvs installed and logs saved.
* Use()ing a package works in three modes: `use("foo/bar")`, `use(("foo", "bar"))` and `use(package_name="foo", module_name="bar")`, with all three being equivalent but with each having advantages and disadvantages for different scenarios. It is important to note that the package name (foo) is the one needed to install (`pip install foo`) the package and the module name is the one you would use to import (`import foo`).
* You can now apply decorators to everything callable in a module! You can do `use @ foo` or `foo @ use` to get a general overview - another html powered by brython inside your browser - of what's decoratable.  If you have a specific decorator in mind, you can do `foo @ decorator` (foo needs to be use()d for this). Then you copy&paste the snippet from the browser into your code which will look like `use.apply_aspect(foo, decorator)` to make the magic happen. We ship two decorators you might find useful (sorry for the pun!): `use.woody_logger` (which lets you track the call chain of a program by printing all calls, their parameters and how long each took) and `use.tinny_profiler` (which times all calls within a program and provides you with a statistic (again in a browser - we :heart: brython) when you do `use.show_profiling`.
* We don't install anything the user didn't specify via hashes. We do try to sort the hashes to get it right the first time, but we're not going to filter based on tags (everybody lies!) - this means we're going to try to install *all* specified distributions (aka hashes) of a package if it doesn't work at first.
* Added `use.clean_slate()` to reset everything (backup old db & make a new one, wipe packages and venvs, ...) to avoid conflicts.
* You can `use.install()` to turn `use` into a builtin for convenience.
* Added lots of tests and sanity checks - ❤️‍🔥 pydantic, hypothesis, pytest, beartype, icontract ❤️‍🔥 

## 0.5 & 0.6
*turmoil. chaos. haven't gotten to update the page, sorry.*

## 0.4.2
* boolean switches (auto_install etc) are no longer passed in as separate keyword args but as a single `modes=` keyword with use.auto_install etc. as boolean flags. 
* Now auto-install utilizes pip and venv internally, tricking them into believing they're in charge. This way, we now can install packages on all platforms with minimal overhead and were able remove our own hacks.
* adding new filtering for using __matmul__ which is used to decorate all the functions in a module/library, now you can filter what you want to decorate depending to name and path (works with multiple instances of use() with different versions), for more detail visit https://docs.google.com/document/d/1r3zXaLDKBLK0D9yiu-4Zfv7ye5KbBU1L3CEWbALbmGA/edit

## 0.4.1
* fixed the accidental breakage of use(str, version=..) and added tests to make sure it doesn't break again

# 0.4.0
* artifact matching should work now more reliably for all platforms
* auto-installation of binary packages with .so libs should now work (still need to work on those that compile on site like sqlalchemy)
* added lots of tests
* added pyup.io and snyk security checks to make sure we don't accidentally compromise our users
* added sourcery github bot to enforce code style in pull requests
* unit tests and TDD suit are properly set up now to ensure steady progress without breaking stuff