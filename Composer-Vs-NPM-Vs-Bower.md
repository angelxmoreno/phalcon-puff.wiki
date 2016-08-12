# Composer Vs NPM Vs Bower
One thing I find funnier than arguments about which package manager is better is the look on developer's faces when I say "Why not just use both?". This demo app demonstrates how an application can leverage several package managers at the same time.

## Are you crazy? Why even do this?
I am a little but that is not the point. It is my strong opinion that various package managers come with their own distinct share of strengths and weaknesses. This demo app makes use of not one, not 2 but *Three* package managers. Each does something very well and that is why I choose these three:

1. Composer - https://getcomposer.org/
    * because this is a PHP app and not using composer could ( and should ) get you your PHP license revoked
    * because it gives me a free autoloader for my 3rd party PHP Classes
    * because it makes using namespaces fun and painless
2. NPM - https://www.npmjs.com/
    * because I can't get enough nodeJS
    * because I do not know of a stronger community of "build tools" developers
    * because gulp is becoming a standard for many apps, regardless of the langue the app runs on
3. BOWER - https://bower.io/
    * because I want to make NPM fan boys cry. Many claim bower is dead. It is not dead, though it might be dying)
    * because I like having my front-end vendors and my back-end vendors separated
    * because it provides better control of where to put stuff

## So how does it work?
1. Composer
    * This is the gatekeeper because this is a PHP app. It runs a post-install command to run `npm install`
2. NPM
    * Installs bower as a node module during installation
    * An NPM post-install script analyzes all the symlinks in the `node_module/.bin/` directory in order to replicate them in Composer's `bin/` directory.
    * The post-script then runs `bower install`
3. Bower
    * Bower keeps track of my front-end assets coming from 3rd parties

WIP - TBC