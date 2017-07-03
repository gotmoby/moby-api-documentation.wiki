In order to validate a license or passport your account must be configured correctly. Please visit [configuration](https://github.com/gotmoby/moby-api-documentation/wiki/Configuration) if you have not configured the api to your needs.

[Postman Documentation](https://documentation.gotmoby.com/#b0313337-520c-34bd-095d-b399106cb1bf)

Before you validate a document you must [create a validation resource](https://documentation.gotmoby.com/#3c8b9c99-68c6-ae8a-3131-4a59e127c147).

From this point the validation will show in the admin dashboard for your company.

After creating a validation you have a few choices to make:

* [upload images separately](https://github.com/gotmoby/moby-api-documentation/wiki/Upload-Images-Separately)
* [upload images and submit the validation all at once](https://github.com/gotmoby/moby-api-documentation/wiki/Upload-Images-with-submission)
* [upload the images and submit the validation all at once with out any of the images getting stored.](https://github.com/gotmoby/moby-api-documentation/wiki/Perform-in-memory-validation)

The response from the submission will give you a status indicating the overall result of the document.

Now you can [review the validation](https://documentation.gotmoby.com/#aa5290ce-17f5-2aea-8513-2159c89ca87f).

The admin dashboard will call this route to verify that the validation has been confirmed by a human.

If you have a `postBackUrl` set when creating the validation then the api will make a post request to that url with the validation's information. You can configure how the api authenticates with your api using these configuration attributes

* eventBroadcastAuthentication
* eventBroadcastHmacPrivateKey
* eventBroadcastHmacPublicKey

Lastly, after you are satisfied with your results and want to remove the validation from the admin dashboard then you can [delete the validation](https://documentation.gotmoby.com/#de2f8989-b13e-6298-56e1-14ee418657ed)


