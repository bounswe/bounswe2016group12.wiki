## Repository Usage Manual

From now on we must apply some rules on source control to keep things tidied up.

We have 4 main topics: Backend, Mobile, Web , Wiki

* All commit messages must have a prefix with the topics listed above. Available prefixes are;
For example: Backend - Database updated with new field 'Responses'
             Wiki - Mobile profile mockup added.
             Web - Profile page created and basic functionality implemented.

* There will be 4 folders with the topics above and a 352 folder for old things.

* Each folder has its own project and related files inside it.

* We will use Android Studio for Mobile, PyCharm for Backend and PhpStorm for Web Page. ( I will create the initial projects after Meeting #11, then we start to rock :)

* Each issue must have a branch with its code. Branch names are like: I-45, I-57, I-101 (I for Issue)

* If an issue is finished (even if it is very tiny ), don't directly merge it, send a pull request into dev and describe shortly what you have done. Some other person will merge it after checking.

* We will have a "dev" branch. Firstly we will collect new features (solved issues) into dev, then we will weekly update master from dev after testing dev for new features. This way master stays always stable.

* Everyone is free to use their own source control software or package.
