One of the best ways to ensure that your code matches the defined standards is by using linters.

A linter is a program that runs in the background and flags lines of code that either will not work or that conflicts with convention/best practices.

Sublime text 3 has an excellent plugin called sublime linter that acts as a bridge between linting software and your text editor.

This document will walk you through how to set up sublime linter for both sass and javascript.

## Setting up Sublime Linter with SASS/SCSS

### Installing the required software/plugins

1. Open up your command prompt (terminal/cmder) and type in the following: `gem install scss_lint`.
    - This installs the software that will actually be checking your scss files for errors
2. Open Sublime Text 3 and press `cmd + shift + p` to bring up the command palette
    - `ctrl + shift + p for windows users`
3. Start typing `install` into the prompt and select `Package Control: Install Package`
4. Search for `SublimeLinter` and select it from the menu to install
    - This plugin allows linters we install to hook into Sublime Text
5. Restart Sublime Text
6. Repeat steps 2-3 and this time search for `linter scss` in the package menu, select the package named `SublimeLinter-contrib-scss-lint` to install it
    - This plugin specifically interfaces the scss_lint gem with sublime linter
7. Restart sublime text

### Configuration

Now that we have out files linting, we need to configure the plugins so only what we care about is being flagged as an error. To do this, we will need to find out where gems are installed in your system and modify a configuration file.

1. Open up your command prompt (terminal/cmder) and type in the following: `gem env`.
2. Copy the first path you see under `GEM PATHS` and cd to that directory
    - example: `cd /Users/andrew/.rvm/gems/ruby-1.9.3-p551`
3. Enter `open .` into the terminal to open that folder in finder/explorer
4. Go into the gems folder and find the folder named after your scss_lint version
    - example: `scss_lint-0.38.0`
5. Open up `config/default.yml`
6. Copy/paste the following into that file: [x](https://gist.githubusercontent.com/atanderson/bae225c6b9373ad02272/raw/bcdff8d44e20f3fa606f541ca295ad6823f96506/gistfile1.txt)
