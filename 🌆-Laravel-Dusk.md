# Usage
A new .env has been added to the repository called `.env.local.dusk`. These variables will be used by Laravel Dusk/Selenium to run its tests. The default values will make testing work. Create the container by running `sail up -d` within your directory. The Selenium container exposes two ports: `4444` and `7900`. 

## Port 7900
When opening `localhost:7900` you will be greeted by a modal asking for a password. By default this is `secret`. After this you are now able to see the test being performed by Laravel Dusk. Especially useful when you want to know at what point it fails. 

## Writing tests
Just as with PHPUnit there are a lot of different functions and ways to test the pages. I would therefore highly suggest you read through the documentation for [Laravel Dusk](https://laravel.com/docs/11.x/dusk#main-content).
