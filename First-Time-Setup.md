## Assumptions

This repo assumes you have access and at least some working knowledge of the following technologies:

- A Unix-based operating system such as Mac OS or Linux with administrator privileges
- Access to the [command line](https://en.wikipedia.org/wiki/Command-line_interface)
- Git/GitHub for version control, using [feature branches](https://www.atlassian.com/git/tutorials/comparing-workflows/)
- A code editor such as [Atom](https://atom.io/) or [Sublime Text](http://www.sublimetext.com/) that can work with [code linters](https://en.wikipedia.org/wiki/Lint_%28software%29)
- Raster and vector image editors, such as [Photoshop](http://www.photoshop.com/) and [Sketch](http://www.sketchapp.com/) (or their [browser-based](https://pixlr.com/editor/) [alternatives](https://www.gravit.io/))

Additionally, familiarity with the following techniques will be helpful:

- A [mobile-first](http://zurb.com/word/mobile-first) workflow with a mind to performance and accessibility
- Device agnostic, resolution independent components that use [relative sizing units](https://www.lullabot.com/articles/scaling-css-components-with-bem-rems-ems)
- [Modular scale](http://alistapart.com/article/more-meaningful-typography) typography

## Scaffolding

Follow these steps to prepare you project:

1. Clone the project to your desired local location: `git clone git@github.com:ericwbailey/enchilada.git`
- Pick a [suitable license](http://choosealicense.com/) and update it in [`LICENSE`](https://github.com/ericwbailey/enchilada/blob/master/LICENSE)
- Find/replace all applicable [Global Project Variables](https://github.com/ericwbailey/enchilada/wiki/Global-Project-Variables)
- Tweak [linters](https://github.com/ericwbailey/enchilada/wiki/Explanation-of-Files#editing-and-linting) as desired
- Review and update [`CHANGELOG.md`](https://github.com/ericwbailey/enchilada/blob/master/CHANGELOG.md)
- Review and update [`README.md`](https://github.com/ericwbailey/enchilada/blob/master/README.md)
- Review and update [`package.json`](https://github.com/ericwbailey/enchilada/blob/master/package.json)
- Run `npm install` from the command line. This will download all the required dependencies needed to run the site from [NPM](http://npmjs.com/)
- Run [`git-labelmaker`](https://github.com/himynameisdave/git-labelmaker), and remember to delete the default GitHub labels
- [Search the code](https://atom.io/packages/todo-show) for `REVIEW:` to check for things you might want to tweak
- Enable [publishing from GitHub Pages](https://help.github.com/articles/configuring-a-publishing-source-for-github-pages/#publishing-your-github-pages-site-from-a-docs-folder-on-your-master-branch) if you want to host on GitHub
- Push the code back up to your new GitHub project repo
- Integrate [additional vendor libraries and services](https://github.com/ericwbailey/enchilada/wiki/Vendor-Libraries-and-Services#optional-extensions), if desired
- Run `gulp` from the command line. This will build the project and open it in your default browser

## Flow

This is the overall approach for how to publish your work. See [Command Line Tasks](https://github.com/ericwbailey/enchilada/wiki/Command-Line-Tasks) and [Explanation of Branches](https://github.com/ericwbailey/enchilada/wiki/Explanation-of-Branches) for more detail.

[[process-flow.png]]