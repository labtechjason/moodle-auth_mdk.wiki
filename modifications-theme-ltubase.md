# Theme: LabTech University Base
Nobody puts baby in the corners.



## General Information

## Grunt

                      =========================================

                      ##   LTU - Moodle Theme Grunt Build   ##

                      =========================================


          This Theme uses a Grunt Build process to automatically combine sass files,
          handle images, and concatinate multiple javascript files somewhat intelligently.


          #IMPORTANT
          It is recommend you NEVER alter anything in the following directorys:
              {themedir}/style
              {themedir}/javascript
              {themedir}/pix

          Any changes made could potentially be overwritten by the build script.


          # MODIFICATIONS
          The exception to the above rule are
              {themedir}/style/build-mod.css
              {themedir}/javascript/build-mod.js

          These files should generally be safe to modify. This allows for quick changes
          that should be merged into the core assets before executing any build commands.


### Required Downloads

The Instructions below are for Windows Development.
On a Mac/Nix environment please follow individual system instructions for installing.

NodeJS :    http://nodejs.org/

Ruby:       http://rubyinstaller.org/ (windows)

### Installation Instructions
1.) Download and Install NodeJS
1a.)  Run the following from command shell as Administrator:
      npm install -g grunt-cli

2.) Download and Install Ruby
    -- check: Add Ruby executables to your PATH
2a.)  Run the following from the Ruby shell:
      gem install sass

### NODE JS Package Initiation
This will download the dependencies for the grunt build script. When you are finished with development, it is HIGHTLY recommended to exclude the node_modules AND .sass-cache folder before deploying.

1. ``cd {themedir}/build/``
1. ``npm install``

        ****  YOU DO NOT NEED TO RUN THIS EVERY TIME.
        ****  ONLY TO INITIALIZE IF YOU HAVENT YET
        ****  PULLED DOWN THE DEPENDENCIES


1.  If NodeJS is setup properly, you should see package install information floating past your screen. When the command prompt returns _(assuming nothing went wrong)_,  your dependencies have been downloaded into the build project.


### Grunt Build Commands

1. In Command Prompt navigate to your build directory {themedir}/build.

Command: grunt watch
Action:  watches scss directory for changes, automatically rebuilds css
       files, non minimized for development.


Command: grunt development
Action: process sass files (no compress), uglify JS, copy images, copy misc files.


Command: grunt compressimg
Action: optimizes theme images for web and copy to {themedir}/pix/


__WARNING:  This should not be used for moodle.  Moodle has its own compression that does not play well with preminified files.__

Command: grunt production
Action: process sass files (compress), uglify JS, imagemin, copy images, copy misc files.
