Roadmap
=======

The current goal is to get to 1.0.0 as fast as possible. This mostly means polishing, cleaning up the code, rewriting the documentation, and improving performance. The matter is complicated by the fact that the JavaScript ecosystem is moving fast, resulting in a need to modernize PEG.js code and infrastructure in few areas (e.g. ES6, linting, build system, tests).

0.11.0 (“Document & Modernize”)
-------------------------------

**Goal:** Improve the documentation, modernize code & infrastructure. No new features.

  * [ ] Modernize code
     * [ ] Drop IE8 support and update code accordingly ([#441](https://github.com/pegjs/pegjs/issues/441))
     * [ ] Drop Node.js 0.10.x & 0.12.x support and update code accordingly ([#442](https://github.com/pegjs/pegjs/issues/442))
     * [ ] Update code style ([#443](https://github.com/pegjs/pegjs/issues/443))
     * [ ] Use ESLint to enforce code style ([#407](https://github.com/pegjs/pegjs/issues/407))
  * [ ] Modernize infrastructure
     * [ ] Switch form Make to Gulp ([#444](https://github.com/pegjs/pegjs/issues/444))
     * [ ] Switch from Jasmine to Mocha/Chai ([#409](https://github.com/pegjs/pegjs/issues/409))
     * [ ] Add browser-based CI ([#445](https://github.com/pegjs/pegjs/issues/445))
     * [ ] Replace or split the benchmarking framework ([#446](https://github.com/pegjs/pegjs/issues/446))
     * [ ] Rewrite `bin/pegjs` using a command-line option parsing library ([#429](https://github.com/pegjs/pegjs/issues/429))
  * [ ] Cleanups
    * [ ] Improve tests ([#447](https://github.com/pegjs/pegjs/issues/447))
    * [ ] Use a better abstraction for code generation ([#448](https://github.com/pegjs/pegjs/issues/448))
    * [ ] Use a better abstraction for bytecode generation ([#449](https://github.com/pegjs/pegjs/issues/449))
    * [ ] Don’t generate code in bytecode generator ([#450](https://github.com/pegjs/pegjs/issues/450))
    * [ ] Improve AST visitor definitions ([#451](https://github.com/pegjs/pegjs/issues/451))
    * [ ] Clean-up terminology ([#375](https://github.com/pegjs/pegjs/issues/375))
    * [ ] Improve AST ([#374](https://github.com/pegjs/pegjs/issues/374))
  * [ ] Improve documentation
    * [ ] Enhance documentation ([#42](https://github.com/pegjs/pegjs/issues/42))
    * [ ] Other minor improvements ([#438](https://github.com/pegjs/pegjs/issues/438), [#248](https://github.com/pegjs/pegjs/issues/248), [#368](https://github.com/pegjs/pegjs/issues/368))

[List of all issues](https://github.com/pegjs/pegjs/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.11.0)

1.0.0 (“Gold”)
--------------

**Goal:** Improve PEG.js parser performance significantly, create new website, release the first officially stable version of PEG.js. No new features.

[List of all issues](https://github.com/pegjs/pegjs/issues?q=is%3Aopen+is%3Aissue+milestone%3A1.0.0)

1.1.0 (“Syntax Sugar”)
----------------------

**Goal:** Add small features and grammar syntax that don’t break compatibility with 1.0.0.