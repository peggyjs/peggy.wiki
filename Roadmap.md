Roadmap
=======

The current goal is to get to 1.0.0 as fast as possible. This mostly means polishing, cleaning up the code, rewriting the documentation, and improving performance. The matter is complicated by the fact that the JavaScript ecosystem is moving fast, resulting in a need to modernize PEG.js code and infrastructure in few areas (e.g. ES6, linting, build system, tests).

0.10.0 (“Polish”)
-----------------

**Goal:** Polish things to the 1.0.0 level (modulo performance and documentation).

  * [x] AMD support ([#362](https://github.com/pegjs/pegjs/issues/362))
  * [ ] Error reporting improvements
    * [x] Report duplicate rules as errors ([#318](https://github.com/pegjs/pegjs/issues/318))
    * [x] Report duplicate labels as errors ([#270](https://github.com/pegjs/pegjs/issues/270))
    * [x] Improve error messages ([#371](https://github.com/pegjs/pegjs/issues/371))
    * [ ] Fix nonsensical syntactic predicate messages ([#194](https://github.com/pegjs/pegjs/issues/194))
    * [x] Rethink quoting in user-facing messages ([#127](https://github.com/pegjs/pegjs/issues/127))
  * [ ] Make `&...` and `!...` not return any value ([#66](https://github.com/pegjs/pegjs/issues/66))
  * [x] Small CLI improvements ([#370](https://github.com/pegjs/pegjs/issues/370))

[List of all issues](https://github.com/pegjs/pegjs/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.10.0)

0.11.0 (“Document & Modernize”)
-------------------------------

**Goal:** Improve the documentation, modernize code & infrastructure. No new features.

  * [ ] Improve documentation ([#42](https://github.com/pegjs/pegjs/issues/42), [#248](https://github.com/pegjs/pegjs/issues/248), [#368](https://github.com/pegjs/pegjs/issues/368))
  * [ ] Modernize project infrastructure
     * [ ] Use ESLint to enforce coding conventions ([#407](https://github.com/pegjs/pegjs/issues/407))
     * [ ] Rewrite `bin/pegjs` using a command-line option parsing library ([#429](https://github.com/pegjs/pegjs/issues/429))
     * [ ] Switch from Jasmine to Mocha/Chai ([#409](https://github.com/pegjs/pegjs/issues/409))
     * [ ] Switch from make to Gulp (maybe?)

[List of all issues](https://github.com/pegjs/pegjs/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.11.0)

1.0.0 (“Gold”)
--------------

**Goal:** Improve PEG.js parser performance significantly, create new website, release the first officially stable version of PEG.js. No new features.

[List of all issues](https://github.com/pegjs/pegjs/issues?q=is%3Aopen+is%3Aissue+milestone%3A1.0.0)

1.1.0 (“Syntax Sugar”)
----------------------

**Goal:** Add small features and grammar syntax that don’t break compatibility with 1.0.0.