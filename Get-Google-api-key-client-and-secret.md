* To authenticate using google. Go to [Google-api-console](https://console.developers.google.com/apis?)
* Choose Credentials on the left menu.
* If you are there for the first time, you should see the Create a project button. Click it.
* Create the project (anyname works). 
* Create credentials for your OAuth client ID by clicking the appropriate button.
* Choose an application type - in our case it is a web application.
* Provide URLs to your application that are authorized to request signing in through Google Sign-In. If you want to test it locally, typing http://localhost:4441/login/google should work.
* In the Client ID section for the web application, you will find a ```Client ID``` and ```Client secret```. Copy them and save them in a secure place. You will need them later during the configuration of the web application.

