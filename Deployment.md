# Deployment

This contains instructions for deploying a new version of the site to production.

## Requirements
This project requires Node 10. We recommend you install node using [`nvm`](https://github.com/nvm-sh/nvm).

## Building the Theme
1. Navigate into the root of the repository.
2. Use nvm to switch to node v10.
3. Run `npm i` in the root of the directory to ensure all dependencies are used.
4. Run `gulp zip`. Depending on how NVM is set up on your system, `gulp` may not be automatically made accessible in your `$PATH`. In this case you may need to give a relative path to the `gulp` binary inside of `node_modules`: for example, `./node_modules/.bin/gulp zip`.
5. The theme should be packaged into the file `dist/theme.zip`. Upload this to Wordpress and activate it.


## Uploading the Theme

To upload a theme, go to the "Appearance" tab on the left (looks like a paintbrush) and click on "Themes" in the submenu that pops up.

At the top of the Themes page there is an "Add New" button. Once you click this, you're brought to "Add Themes". On this page, click "Upload Theme" and then "Choose File". Pick the theme zip file you want to upload in the file picker, and then click "Install Now".

If the theme installation was successful, Wordpress should give you the option to preview the theme or immediately activate it. You should preview the theme before activating it to ensure that nothing is broken.
