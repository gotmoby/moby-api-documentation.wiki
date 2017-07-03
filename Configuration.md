
The api can be configured in many ways to meets your needs.

The configuration is set up to accept the configuration given by your user.
If the configuration value is not found in your user then it will look for the configuration value in your organization.

This is helpful if you want to test out a different configuration for just one user and not the whole organization.

### Postman Documentation

[Configure your user](https://documentation.gotmoby.com/#c054ee26-54eb-9023-4f07-8e4b7b214466)

[Configure your organization](https://documentation.gotmoby.com/#01bfb183-f44f-4bf5-5f9b-3de6971b7460)

The previous route location /userconfig is deprecated. You can still view the documentation for those routes 
[here](https://documentation.gotmoby.com/#38d7a58b-cc1e-6a1e-6123-1c6c547c9334)

### Get the configuration
[Get configuration for your organization](https://documentation.gotmoby.com/#3ddb245e-8f1b-ede3-a7d3-6e62b0acc2a8)

The response contains a json object with the keys 'nested' and 'flat'.
These are two different outputs of the same configuration. A nested approach is easier for a front end UI to render out the contents of the the configuration. The flat is best for api users.

The output will contain a description, human readable label, description, some possible values it can have, the type that it can be, the value, and it's default value.

### Updating a configuration value

All links to references will point to the organization configuration. If you want to apply it to the user then just swap out the /config/organization with /config/user.

[Save a configuration value](https://documentation.gotmoby.com/#6a692545-3fe7-c1ec-d829-b9cede8da8fa)

In order to save a configuration value you must specify the full name of the attribute. ex. validation.license.licenseAttributesToCheck not licenseAttributesToCheck.


### Attributes Overview

You will need to configure these configuration values to your needs:

* licenseAttributesToCheck
* licenseAttributesToStore

Although the value returned from either of the attributes are integers you can set the the values using identifiers. In a future release they will no longer give integers but identifiers instead.

[view the possible values](https://github.com/gotmoby/moby-api-documentation/wiki/Validation-Attributes)

If you want to be notified when a validation is reviewed with authentication then you will also need to configure

* eventBroadcastAuthentication
* eventBroadcastHmacPrivateKey
* eventBroadcastHmacPublicKey

You can make the api return a successful result on every validation which will allow the api to run the validation in the background. You can check the real result later using the [Get Validation route](https://documentation.gotmoby.com/#d38b9416-f58a-ef49-f994-668410752e64).

* forceSuccessForCustomerResult

