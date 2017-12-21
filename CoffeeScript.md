# The basic
> This will include some basic commands and tricks for coffeescript
## The terminal
To test if coffeescript is on your machine type `coffee -h` if you see some options your fine. Else try run `sudo npm install -g coffee-script`
* `coffee -c filename.coffee` this will create a .js file once
* `coffee -cs filename.coffee` every time your file is updated it re-compiles
* `coffee -c src -o js` will compile all the coffee files in the src to js files
* `coffee -wc src -o js` this will watch the src en re-compile if there is an update
