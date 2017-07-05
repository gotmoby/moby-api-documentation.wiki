HMAC is used for stateless transactions with the API. Using HMAC you will not have to hit the login route.

If you do not have your API key and private key then contact moby for access.

Here is a list of required parameters that need to be included in an HMAC request

| Request Parameter Name | Location                    | Value              |
|------------------------|-----------------------------|--------------------|
| Authorization          | Header                      | {algorithm} {hash} |
| apiKey                 | Header                      | {apiKey}           |
| timeStamp              | Body for Post / Url for GET | {timeStamp}        |

Here is a list of place holder values that we use throughout this document


| Placeholder Name | Description                                                                                                            |
|------------------|------------------------------------------------------------------------------------------------------------------------|
| {algorithm}      | The hashing algorithm that you used to hash the contents of the request                                                |
| {hash}           | The hash that was created when the contents of the request were hashed                                                 |
| {apiKey}         | The public API key given to you by moby                                                                                |
| {privateKey}     | The private API key given to you by moby that is used for hashing the request                                          |
| {timeStamp}      | The time of the request in ISO 8601 format. **Please use GMT**. Schema: YYYY-MM-DDThh:mmTZD.  ex. 2016-11-23T16:48:35.627Z |


#### [View Supported Hashing Algorithms](https://github.com/gotmoby/moby-api-documentation/wiki/Supported-Algorithms)


### Hashing

There are two different ways to hash a request. 

**For GET:** You must hash the url _not including_ the baseurl. Example: staing.gotmoby.com/api would not be included.

**For POST:** You must hash the raw post body.

These are the steps that will be taken in PHP, In order to repeat the hashing process in a different language you must look up the HMAC hashing techniques in your language of choice.

1. Hash the contents using using HMAC with the algorithm you would like to use. Make sure that you get the binary output from the HMAC hash.
2. After you have the binary output base64 encode it and place it in the {hash} location in the Authorization header.
3. Use the private key to perform the hash.
4. Place the algorithm that you used in the {algorithm} location

```
 $hash = base64_encode( // we base64 encode the binary output from HMAC
   hash_hmac( 'sha1', // the algorithm used for the hashing
     '/drivers-licenses?perPage=30&timeStamp=2016-11-23T18:54:37.991Z', // for GET request we use the url without the baseUrl with the leading slash
     '9c7dbe349e13d25ff67f00ba9fc383d2', // the private key matching the account. The private key will never be sent accross the wire
     true // this argument set to true means that the HMAC will output binary
  ));
```



### Example GET Request using HMAC
```
 GET https://staging.gotmoby.com/api/drivers-licenses?perPage=30&timeStamp=2016-11-23T18:54:37.991Z HTTP/1.1
   Host: staging.gotmoby.com
   Authorization: sha1 OxtHeHzKEVsTrbzL0Lw00dj/5CQ=
   apiKey: a396982d5a4116abc3453564fe346ed9
```



### Example POST Request using HMAC
```
 POST https://staging.gotmoby.com/api/drivers-licenses HTTP/1.1
   Host: staging.gotmoby.com
   Authorization: sha1 NPjZr810EhD3gcn3k36H++4A82U=
   apiKey: a396982d5a4116abc3453564fe346ed9
   Content-Type: application/x-www-form-urlencoded

timeStamp=2016-11-23T19%3A26%3A18.407Z&name=Test+Person&postBackUrl=test&uniqueId=my_test_id
```
#### And the PHP code to generate that hash
```
$hash = base64_encode( // we base64 encode the binary output from HMAC
  hash_hmac( 'sha1', // the algorithm used for the hashing
  'timeStamp=2016-11-23T19%3A26%3A18.407Z&name=Test+Person&postBackUrl=test&uniqueId=my_test_id', // for a POST request we hash the raw body. be sure content type is set correctly or the server may hash it differently
  '9c7dbe349e13d25ff67f00ba9fc383d2', // the private key matching the account. The private key will never be sent across the wire
  true // this argument set to true means that the HMAC will output binary
));
```