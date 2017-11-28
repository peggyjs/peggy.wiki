# Roadmap

## 0.11.0

**Goal:** Improve the documentation, modernize code & infrastructure.

  * [x] Modernize code

     * [x] Drop IE8 support and update code accordingly ([#441](https://github.com/pegjs/pegjs/issues/441))
     * [x] Drop Node.js 0.10.x & 0.12.x support and update code accordingly ([#442](https://github.com/pegjs/pegjs/issues/442))
     * [x] Update code style ([#443](https://github.com/pegjs/pegjs/issues/443))
     * [x] Use ESLint to enforce code style ([#407](https://github.com/pegjs/pegjs/issues/407))

  * [ ] Modernize infrastructure

     * [x] Switch form Make to Gulp ([#444](https://github.com/pegjs/pegjs/issues/444))
     * [x] Switch from Jasmine to Mocha/Chai ([#409](https://github.com/pegjs/pegjs/issues/409))
     * [ ] Replace or split the benchmarking framework ([#446](https://github.com/pegjs/pegjs/issues/446))
     * [x] Rewrite `bin/pegjs` ([#429](https://github.com/pegjs/pegjs/issues/429))

  * [ ] Cleanup

    * [ ] Improve tests ([#447](https://github.com/pegjs/pegjs/issues/447))
    * [ ] Use a better abstraction for code generation ([#448](https://github.com/pegjs/pegjs/issues/448))
    * [ ] Use a better abstraction for bytecode generation ([#449](https://github.com/pegjs/pegjs/issues/449))
    * [ ] Don’t generate code in bytecode generator ([#450](https://github.com/pegjs/pegjs/issues/450))
    * [ ] Improve AST visitor definitions ([#451](https://github.com/pegjs/pegjs/issues/451))

  * [ ] Enhancements

    * [ ] Optional Infinite Loop Detection ([#!topic/pegjs/2AwciOPgneA](https://groups.google.com/forum/#!topic/pegjs/2AwciOPgneA))
    * [ ] Multi grammar support + multiple parser generation (Stage 1 of [#523](https://github.com/pegjs/pegjs/issues/523))

  * [ ] Improve documentation

    * [ ] Enhance documentation ([#42](https://github.com/pegjs/pegjs/issues/42))
    * [x] Other minor improvements ([#438](https://github.com/pegjs/pegjs/issues/438), [#368](https://github.com/pegjs/pegjs/issues/368))

[List of all issues](https://github.com/pegjs/pegjs/issues?q=is%3Aopen+is%3Aissue+milestone%3A0.11.0)

## 1.0.0

**Goal:** Improve PEG.js parser performance significantly, create new website, release the first officially stable version of PEG.js.

   * [ ] Improve AST ([#374](https://github.com/pegjs/pegjs/issues/374))
   * [ ] Clean-up terminology ([#375](https://github.com/pegjs/pegjs/issues/375))
   * [ ] Rewrite `bin/pegjs` using a command-line option parsing library ([#429](https://github.com/pegjs/pegjs/issues/429))
   * [ ] Document best practices for writing PEG.js grammars [#248](https://github.com/pegjs/pegjs/issues/248)

[List of all issues](https://github.com/pegjs/pegjs/issues?q=is%3Aopen+is%3Aissue+milestone%3A1.0.0)

## Post-1.0.0

**Goal:** A rewrite of PEG.js, not only the library but also the development toolchain.

   * [ ] Change this repository project into a monorepo using Lerna

      * [ ] `@pegjs/util` common code shared across the PEG.js packages
      * [ ] `@pegjs/language` ast classes, opcodes, basic code writer and error classes
      * [ ] `@pegjs/parser`
      * [ ] `@pegjs/linter` basic linter based on ESLint and report passes
      * [ ] `@pegjs/javascript` a ES5/ES2015 code generator for the PEG.js compiler
      * [ ] `@pegjs/compiler` 
      * [ ] `@pegjs/core` the main api library
      * [ ] `@pegjs/cli` https://en.wikipedia.org/wiki/Command-line_interface
      * [ ] `@pegjs/repl` https://en.wikipedia.org/wiki/Read–eval–print_loop
      * [ ] `@pegjs/test-*` a set of packages to simplify testing PEG.js and similar tools

   * [ ] Rewrite the plugin system