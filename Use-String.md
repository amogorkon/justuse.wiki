Welcome to the most complex part of the whole thing.
Any time you do `use("some_str")`, internally `use._use_str` is called, which closely related to classical imports and pip, which we call "public dependencies" or "classical installs". If you call use_str just with a single str, it's basically equivalent to a classical import. Now, additionally to the mandatory name, there are 4 different switches and any combination thereof that determine the behaviour of the code - a total of 16 different cases!
The 4 switches are 
1) whether or not the user supplied a version (str) as parameter
2) whether or not the user supplied a hashes (str | iterable of str) as parameter
3) whether or not the user set a use.auto_install flag in the modes
4) whether or not the package was already installed in some way (builtin, pip, conda etc)

