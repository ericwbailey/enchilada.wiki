Information about the function of various project files on the [project's master branch](https://github.com/ericwbailey/enchilada).

## Project Root

Files contained in the [top-level directory](https://github.com/ericwbailey/enchilada) on the master branch:

### Files

#### Editing and Linting

##### [`.editorconfig`](https://github.com/ericwbailey/enchilada/blob/master/.editorconfig)
Helps to define a consistent coding style between different developers and code editors. [[More info](http://editorconfig.org/)]

##### [`.htmlhintrc`](https://github.com/ericwbailey/enchilada/blob/master/.htmlhintrc)
Provides warnings for common HTML errors. [[More info](http://htmlhint.com/)]

##### [`jsconfig.json`](https://github.com/ericwbailey/enchilada/blob/master/jsconfig.json)
Instructions for VS Code on how to treat project files and directories. [[More info](https://code.visualstudio.com/docs/languages/jsconfig)]

##### [`.jshintrc`](https://github.com/ericwbailey/enchilada/blob/master/.jshintrc)
Provides warnings for common JavaScript errors. [[More info](http://jshint.com/about/)]

##### [`.proselintrc`](https://github.com/ericwbailey/enchilada/blob/master/.proselintrc)
Provides warnings for common writing errors. [[More info](http://proselint.com/)]

##### [`.remarkrc`](https://github.com/ericwbailey/enchilada/blob/master/.remarkrc)
Provides warnings for common Markdown formatting errors. [[More info](http://remark.js.org/)]

##### [`.scss-lint.yml`](https://github.com/ericwbailey/enchilada/blob/master/.scss-lint.yml)
Provides warnings for common Sass errors. [[More info](https://github.com/brigade/scss-lint)]

##### [`.stylelintrc`](https://github.com/ericwbailey/enchilada/blob/master/.stylelintrc)
Provides warnings for common CSS and CSS-like stylesheets. [[More info](http://stylelint.io/)]

#### Git/GitHub/NPM

##### [`CHANGELOG.md`](https://github.com/ericwbailey/enchilada/blob/master/CHANGELOG.md)
A curated, chronologically ordered list of notable changes for each version of a project. [[More info](http://keepachangelog.com/)]

##### [`CODEOWNERS`](https://github.com/ericwbailey/enchilada/blob/master/CODEOWNERS)
Defines individuals or teams that are responsible for code repository. [[More info](https://help.github.com/articles/about-codeowners/)]

##### [`contributing.json`](https://github.com/ericwbailey/enchilada/blob/master/contributing.json)
Specifies the rules for Commit Messages, Pull Requests, and Issues. [[More info](https://gitmagic.io/rules/)]

##### [`CODE_OF_CONDUCT.md`](https://github.com/ericwbailey/enchilada/blob/master/CODE_OF_CONDUCT.md)
Provides guidelines for acceptable behavior. [[More info](http://contributor-covenant.org/)]

##### [`CONTRIBUTING.md`](https://github.com/ericwbailey/enchilada/blob/master/CONTRIBUTING.md)
Provides instructions on how to help out with the project. [[More info](https://github.com/blog/1184-contributing-guidelines)]

##### [`.gitattributes`](https://github.com/ericwbailey/enchilada/blob/master/.gitattributes)
Tells Git which files are binary and which are text/code. [[More info](https://github.com/alexkaratarakis/gitattributes)]

##### [`.git-enforcer.yml`](https://github.com/ericwbailey/enchilada/blob/master/git-enforcer.yml)
Configuration for a bot that helps validate Issues and Pull requests. [[More info](https://github.com/Schachte/Git-Enforcer)]

##### [`.gitignore`](https://github.com/ericwbailey/enchilada/blob/master/.gitignore)
Tells Git which files and directories to leave out of source control. [[More info](https://help.github.com/articles/ignoring-files/)]

##### [`.git-commit-template`](https://github.com/ericwbailey/enchilada/blob/master/.git-commit-template)
Specifies what the project is looking for in a git commit message. [[More info](http://codeinthehole.com/writing/a-useful-template-for-commit-messages/)]

##### `.gitkeep`
These files are used to ensure empty directories are included in version control. They may be deleted when you clone the project, but should not affect the project's normal operation. [[More info](http://stackoverflow.com/questions/7229885/what-are-the-differences-between-gitignore-and-gitkeep)]

##### [`.hound.yml`](https://github.com/ericwbailey/enchilada/blob/master/.hound.yml)
Specifies the rules for code style formatting for Pull Requests. [[More info](https://houndci.com/)]

##### [`ISSUE_TEMPLATE.md`](https://github.com/ericwbailey/enchilada/blob/master/ISSUE_TEMPLATE.md)
Provides a template with helpful prompts for submitting an issue. [[More info](https://help.github.com/articles/creating-an-issue-template-for-your-repository/)]

##### [`labels.json`](https://github.com/ericwbailey/enchilada/blob/master/labels.json)
Uses [git-labelmaker](https://github.com/himynameisdave/git-labelmaker) to create standardized Github labels for Issues and Pull Requests. [[More info](https://medium.com/@dave_lunny/sane-github-labels-c5d2e6004b63#.1apdqkxpc)]

##### [`LICENSE`](https://github.com/ericwbailey/enchilada/blob/master/LICENSE)
Provides full legal disclosure for the project. [[More info](http://choosealicense.com/)]

##### [`.npmignore`](https://github.com/ericwbailey/enchilada/blob/master/.npmignore)
Tells NPM which files and directories to leave out of source control. [[More info](https://docs.npmjs.com/misc/developers#keeping-files-out-of-your-package)]

##### [`package-lock.json`](https://github.com/ericwbailey/enchilada/blob/master/package-lock.json)
Helps other devs work with dependency versioning. [[More info](https://docs.npmjs.com/files/package-lock.json)]

##### [`PULL_REQUEST_TEMPLATE.md`](https://github.com/ericwbailey/enchilada/blob/master/PULL_REQUEST_TEMPLATE.md)
Provides a template with helpful prompts for submitting an issue. [[More info](https://help.github.com/articles/creating-a-pull-request-template-for-your-repository/)]

#### App/Website

##### [`.browserslistrc`](https://github.com/ericwbailey/enchilada/blob/master/.browserslistrc)
Used to set the minimum supported browsers for things such as Autoprefixer. [[More info](http://browserl.ist/)]

##### [`CNAME`](https://github.com/ericwbailey/enchilada/blob/master/source/CNAME)
Used to associate [Github Pages](https://pages.github.com/) with the domain you have registered. [[More info](https://help.github.com/articles/setting-up-your-pages-site-repository/)]

##### [`.nvmrc`](https://github.com/ericwbailey/enchilada/blob/master/.nvmrc)
Specifies which version of [Node](https://nodejs.org/en/) the project uses, for use with the Node version manager program nvm. [[More info](https://github.com/creationix/nvm)]

##### [`gulpfile.js`](https://github.com/ericwbailey/enchilada/blob/master/gulpfile.js)
Used to call the Gulp tasks stored in  `tasks/`. [[More info](http://gulpjs.com/)]

##### [`homepage.md`](https://github.com/ericwbailey/enchilada/blob/master/source/homepage.md)
Used to set the intro content for the KSS styleguide generator. [[More info](https://github.com/kss-node/kss-node)]

##### [`package.json`](https://github.com/ericwbailey/enchilada/blob/master/package.json)
Contains project metadata used to give information to [npm](https://www.npmjs.com/) that allows it to identify the project as well as handle the project's dependencies. [[More info](https://docs.npmjs.com/files/package.json)]

##### [`.ruby-version`](https://github.com/ericwbailey/enchilada/blob/master/.ruby-version)
Specifies which version of [Ruby](https://www.ruby-lang.org/en/) the project uses, for use with the Ruby version manager program rbenv. [[More info](https://github.com/rbenv/rbenv)]

### Directories

#### [`tasks/`](https://github.com/ericwbailey/enchilada/tree/master/tasks)

This directory is where the various command line tasks are stored. enchilada uses [Gulp](http://gulpjs.com/) to perform them. For a comprehensive list of these tasks and what they do, see [Command Line Tasks](https://github.com/ericwbailey/enchilada/wiki/Command-Line-Tasks).

#### [`source/`](https://github.com/ericwbailey/enchilada/tree/master/source)

This directory is where source files are placed and edited. Command line tasks will take these files and stitch the production site together.

##### [`browserconfig.xml`](https://github.com/ericwbailey/enchilada/blob/master/src/browserconfig.xml)
Used to control how the behavior and appearance of a pinned site on Windows. [[More info](https://msdn.microsoft.com/en-us/library/dn320426%28v=vs.85%29.aspx)]

##### [`humans.txt`](https://github.com/ericwbailey/enchilada/blob/master/src/humans.txt)
A colophon describing the team who helped make the project and what technologies they used. [[More info](http://humanstxt.org/)]

##### [`main.scss`](https://github.com/ericwbailey/enchilada/blob/master/src/main.scss)
Loads all styling partials for the project, which are then compiled into CSS via Sass. [[More info](http://sass-lang.com/guide#topic-4)]

[`_config.scss`](https://github.com/ericwbailey/enchilada/blob/master/src/_config.scss): Used to set global project variables, such as type size, line height, grid gutters, etc.

[`_toggles.scss`](https://github.com/ericwbailey/enchilada/blob/master/src/_toggles.scss): Used to set modes and toggles in the generated stylesheet. Modes are used to audit the page's styling, while toggles control the generation of functional CSS classes. enchilada primarily relies on Sass' `@mixin` functionality to generate efficient selectors, but invoking functional classes directly in the HTML may be desirable in certain situations. [[More info](https://marcelosomers.com/writing/rationalizing-functional-css/)]

[`_shame.scss`](https://github.com/ericwbailey/enchilada/blob/master/src/_shame.scss): Temporarily contains hacky, quick-fix Sass in a single location until it can be refactored at a later date. [[More info](http://csswizardry.com/2013/04/shame-css/)]

##### [`manifest.json`](https://github.com/ericwbailey/enchilada/blob/master/src/manifest.json)
A centralized location for web application metadata. Used by Android Chrome for titling and icons. [[More info](https://www.w3.org/2008/webapps/manifest/)]

##### [`robots.txt`](https://github.com/ericwbailey/enchilada/blob/master/src/robots.txt)
Instructions specifying behavior for automated scripts that that search the web. [[More info](http://www.robotstxt.org/)]

#### Subdirectories

##### [`/base/`](https://github.com/ericwbailey/enchilada/tree/master/src/base)

This subdirectory contains the most basic, immutable elements of the site. Examples include defaults and fallbacks for things like font size, background color, vertical rhythm, etc.

##### [`/elements/`](https://github.com/ericwbailey/enchilada/tree/master/src/elements)

Defines the look and behavior of basic HTML tags. Leverage these to create semantic, accessible [objects and components](https://github.com/ericwbailey/enchilada/wiki/References-and-Jargon#jargon). 

##### [`/components/`](https://github.com/ericwbailey/enchilada/tree/master/src/components)

Contains structure, styling, and logic for site components. Components are collections of elements used to perform a single action.

##### [`/layout/`](https://github.com/ericwbailey/enchilada/tree/master/src/components)

Contains structure, styling, and logic for site layout. Layout is anything used to position the larger areas of the site.

##### [`/objects/`](https://github.com/ericwbailey/enchilada/tree/master/src/components)

Contains structure, styling, and logic for site objects. Objects are collections of multiple Components used to perform a task.

##### [`/meta/`](https://github.com/ericwbailey/enchilada/tree/master/src/meta)

This subdirectory contains files that are used to help describe the site to external sources, and vice-versa. Most of this code is declared in the document header. Examples include Open Graph info, analytics, RSS, sitemaps, etc. 

##### [`/static/`](https://github.com/ericwbailey/enchilada/tree/master/src/static)

This subdirectory contains files that aren't part of the regular build system, but referenced by the compiled site. They are intended to not be regularly changed. Example uses are for locally-hosted multimedia, favicons, and fonts.

##### [`/utilities/`](https://github.com/ericwbailey/enchilada/tree/master/src/utilities)

Contains all the logic used to help construct parts of the site.

##### [`/vendor/`](https://github.com/ericwbailey/enchilada/tree/master/src/vendor)

This subdirectory contains files that are supplied via an external source that can't be loaded via NPM. For predicability's sake, strive to leave this code unaltered from it's original downloaded condition and make custom tweaks elsewhere.

## Generated

Files and folders created from different processes and scripts that aren't included in the initial repo.

### Files

#### `npm-debug.log`
A record of errors when trying to work with [NPM](https://www.npmjs.com/). Useful for [submitting bug reports](https://github.com/ericwbailey/enchilada/blob/master/CONTRIBUTING.md#submitting-issues).

#### `elements/icon-sprite.svg`
A [spritesheet of all SVG icons](https://css-tricks.com/svg-sprites-use-better-icon-fonts/). To include an icon in the spritesheet, prepend `icon-` onto the SVG's filename.

### Directories

#### `.build/`
This directory is where the stitched together files making up the site you are currently making edits to are generated. `.build/` is a hidden directory to reinforce that completed features should be generated in `docs/` and uploaded. **Do not** make modifications to this directory, as they will be overwritten

#### `.test/`
Like `.build/`, `.test/` is a hidden director and should not have modifications made to it. When you are happy with the state of build, generate the test site to audit it to see if everything works as a quality assurance step before deploying. The Gulp tasks will minifiy and optimize the test code.

#### `docs/`
This directory is where the stitched together files making up the production site are generated. **Do not** make modifications to this directory, as they will be overwritten

##### `documentation/`

This directory contains the output for the different self-documenting systems enchilada employs. Documentation is generated on deploy, or via a Gulp task.

##### `/styles/`

Documentation for the different pieces of Sass logic used to control the site's presentation generated via SassDoc [[More info](http://sassdoc.com/)]

#### `node_modules/`
Directory containing various dependencies used by Node/NPM for assorted tasks. [[More info](https://nodejs.org/docs/v0.4.1/api/modules.html#modules)]