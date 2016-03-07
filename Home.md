Welcome to the HelloBower wiki!

### Bower
A package manager for the web

Reference : http://bower.io/

##### Web sites are made of lots of things — frameworks, libraries, assets, and utilities. Bower manages all these things for you.

Keeping track of all these packages and making sure they are up to date (or set to the specific versions you need) is tricky. Bower to the rescue!

Bower can manage components that contain HTML, CSS, JavaScript, fonts or even image files. Bower doesn’t concatenate or minify code or do anything else - it just installs the right versions of the packages you need and their dependencies.

To get started, Bower works by fetching and installing packages from all over, taking care of hunting, finding, downloading, and saving the stuff you’re looking for. Bower keeps track of these packages in a manifest file, bower.json. How you use packages is up to you. Bower provides hooks to facilitate using packages in your tools and workflows.

Bower is optimized for the front-end. If multiple packages depend on a package - jQuery for example - Bower will download jQuery just once. This is known as a flat dependency graph and it helps reduce page load.

**Install Bower with npm into global so that bower can be used from anywhere**

`$ npm install -g bower`

Checking bower version

`bower --version`

Bower gives error if you are behind proxy 

```

C:\Nirmal\Trials\GitHubs\HelloBower>bower search angular
bower ENOTFOUND     Request to https://bower.herokuapp.com/packages/search/angul
ar failed: getaddrinfo ENOTFOUND bower.herokuapp.com bower.herokuapp.com:443
```
Bower gives error in behind proxy

`bower search jquery`

bower ENOTFOUND Request to https://bower.herokuapp.com/packages/search/jquery failed

**Setting proxy with bower**

Add a .bowerrc file

```
{
  "directory": "library",
  "registry": "http://bower.herokuapp.com",
  "proxy":"http://<USERNAME>:<PASSWORD>@<PROXY_IP>:<PROXY_PORT>/",
  "https-proxy":"http://<USERNAME>:<PASSWORD>@<PROXY_IP>:<PROXY_PORT>/"
}
```


Refer : http://stackoverflow.com/questions/21750804/bower-calls-blocked-by-corporate-proxy

Install packages with bower install. Bower installs packages to bower_components/.

`$ bower install <package>`


Bower gives error about git

```
C:\Nirmal\Trials\GitHubs\HelloBower>bower install angular
bower ENOGIT        git is not installed or not in the PATH
```

We may have to use bower from git bash.
Install Bower using Git Bash and run bower install jQuery from Git Bash.

Reference : http://stackoverflow.com/questions/20069297/bower-git-not-in-the-path-error


Bower help

`bower --help`

```

# installs the project dependencies listed in bower.json
$ bower install
# registered package
$ bower install jquery
# GitHub shorthand
$ bower install desandro/masonry
# Git endpoint
$ bower install git://github.com/user/package.git
# URL
$ bower install http://example.com/script.js
```


Reference : 
* bower.io
* http://bower.io/search/
* Introduction to Bower @ https://www.youtube.com/watch?v=HHNf512zM-M
* Work Smart with Bower @ https://www.youtube.com/watch?v=65Jpd_PQoq0
* Introduction to Grunt @ https://www.youtube.com/watch?v=lGMmkQEJZxU



