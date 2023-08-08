# GitHub Actions
As stated in the [README](https://github.com/HZ-HBO-ICT/it-conference#readme) file [GitHub Actions](https://github.com/HZ-HBO-ICT/it-conference/actions) will trigger a workflow when you push your code to the repository, which will run the tests automatically.

# Running tests in docker container
You ought to first test in your local environment, but you may stumble upon issues (e.g 'Cannot open bootstrap script'). That may be because you haven't configured your testing framework to work within a docker container. [This tutorial](https://amandoabreu.com/wrote/setting-up-phpstorm-to-run-phpunit-tests-inside-an-already-running-docker-container/) is a great starting point if you're lost on how to switch it.


