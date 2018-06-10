## Assumptions

This repo assumes you have access and at least some working knowledge of the following technologies:

- A Unix-based operating system such as Mac OS or Linux with administrator privileges
- Access to the [command line](https://en.wikipedia.org/wiki/Command-line_interface)
- Git/GitHub for version control, using [feature branches](https://www.atlassian.com/git/tutorials/comparing-workflows/)
- A code editor such as [Code](https://code.visualstudio.com/), [Atom](https://atom.io/) or [Sublime Text](http://www.sublimetext.com/) that can work with [code linters](https://en.wikipedia.org/wiki/Lint_%28software%29)
- Raster and vector image editors, such as [Photoshop](http://www.photoshop.com/) and [Sketch](http://www.sketchapp.com/) (or their [browser-based](https://pixlr.com/editor/) [alternatives](https://www.gravit.io/))

Additionally, familiarity with the following techniques will be helpful:

- A [mobile-first](http://zurb.com/word/mobile-first) workflow with a mind to performance and accessibility
- Device agnostic, resolution independent components that use [relative sizing units](https://www.lullabot.com/articles/scaling-css-components-with-bem-rems-ems)
- [Modular scale](http://alistapart.com/article/more-meaningful-typography) typography

## Scaffolding

Follow these steps to prepare, configure, and deploy you project:

### Preparation

1. Clone the project to your desired local location, naming the folder after something that relates to your project: `git clone git@github.com:ericwbailey/enchilada.git` 
1. Run [`git-labelmaker`](https://github.com/himynameisdave/git-labelmaker) and delete the default GitHub Issue labels
1. Pick a [suitable license](http://choosealicense.com/) and update it in [`LICENSE`](https://github.com/ericwbailey/enchilada/blob/master/LICENSE)
1. Tweak [linters](https://github.com/ericwbailey/enchilada/wiki/Explanation-of-Files#editing-and-linting) as desired
1. Change each instance of `*` for each line featuring a [Global Project Variable](https://github.com/ericwbailey/enchilada/wiki/Global-Project-Variables) in the [Makefile](https://github.com/ericwbailey/enchilada/blob/master/Makefile) for the `replace` task
1. Run `make`. This will change node to use version 7 via [nvm](https://github.com/creationix/nvm), update project variables in the code, install project dependencies, and build and run the project 

### Configuration

1. Review [`CHANGELOG.md`](https://github.com/ericwbailey/enchilada/blob/master/CHANGELOG.md) and update as needed
1. Review [`README.md`](https://github.com/ericwbailey/enchilada/blob/master/README.md) and update as needed
1. Review [`package.json`](https://github.com/ericwbailey/enchilada/blob/master/package.json) and update as needed
1. [Search the code](https://atom.io/packages/todo-show) for `REVIEW:` to check for things you might want to tweak
1. Integrate [additional vendor libraries and services](https://github.com/ericwbailey/enchilada/wiki/Vendor-Libraries-and-Services#optional-extensions), if desired

### Deploy

1. Enable [publishing from GitHub Pages](https://help.github.com/articles/configuring-a-publishing-source-for-github-pages/#publishing-your-github-pages-site-from-a-docs-folder-on-your-master-branch) if you want to host on GitHub
1. Push code back up to your new GitHub project repo
1. For other sessions, run `gulp` from the command line to rebuild the project and open it in your default browser

## Flow

This is the overall approach for how to publish your work. See [Command Line Tasks](https://github.com/ericwbailey/enchilada/wiki/Command-Line-Tasks) and [Explanation of Branches](https://github.com/ericwbailey/enchilada/wiki/Explanation-of-Branches) for more detail.

[[process-flow.png]]