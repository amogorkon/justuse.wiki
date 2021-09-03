## 0.4.2 (coming up next)
* boolean switches (auto_install etc) are no longer passed in as separate keyword args but as a single `modes=` keyword with use.auto_install etc. as boolean flags. 
* Now auto-install utilizes pip and venv internally, tricking them into believing they're in charge. This way, we now can install packages on all platforms with minimal overhead and were able remove our own hacks.

## 0.4.1
* fixed the accidental breakage of use(str, version=..) and added tests to make sure it doesn't break again

# 0.4.0
* artifact matching should work now more reliably for all platforms
* auto-installation of binary packages with .so libs should now work (still need to work on those that compile on site like sqlalchemy)
* added lots of tests
* added pyup.io and snyk security checks to make sure we don't accidentally compromise our users
* added sourcery github bot to enforce code style in pull requests
* unit tests and TDD suit are properly set up now to ensure steady progress without breaking stuff