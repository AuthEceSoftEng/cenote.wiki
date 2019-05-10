# User Manual

This manual will drive you through getting started with Cenote. A running version of Cenote supported by AuthEceSoftEng is running in [https://cenote.sidero.services/](https://cenote.sidero.services/).

## Accounts

The first thing to do in order to use Cenote is to create an account.

![](https://github.com/AuthEceSoftEng/cenote/blob/master/cenote-signup.png)

## Projects

Every account has projects. Go ahead and create one.

![](https://github.com/AuthEceSoftEng/cenote/blob/master/cenote-project.png)

Now you are ready to send events to Cenote and ask analytics queries. To do that you need two things:

 1. The API documentation found [here](https://cenote.sidero.services/docs/) which you can access with any HTTP client
 2. The read and write keys. The read key for analytics queries and the write key for sending event. You can access the keys through the Project Information tab (see below). Don't try the keys from the image, I've regenerated them :).

![](https://github.com/AuthEceSoftEng/cenote/blob/master/cenote-keys.png)

Examples of requests can be found in the [e2e test folder](https://github.com/AuthEceSoftEng/cenote/tree/master/__test__).

