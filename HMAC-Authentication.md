HMAC is used for stateless transactions with the api. Using HMAC you will not have to hit the login route.

If you do not have your api key and private key then contact moby for access.

Here is a list of required parameters that need to be included in a HMAC request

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
| {apiKey}         | The public api key given to you by moby                                                                                |
| {privateKey}     | The private api key given to you by moby that is used for hashing the request                                          |
| {timeStamp}      | The time of the request in ISO 8601 format. Please use GMT. Schema: YYYY-MM-DDThh:mmTZD.  ex. 2016-11-23T16:48:35.627Z |


### Supported Hashing Algorithms

```
  "md2", "md4", "md5", "sha1", "sha224", "sha256", "sha384", "sha512", "ripemd128", "ripemd160",
  "ripemd256", "ripemd320", "whirlpool", "tiger128,3", "tiger160,3", "tiger192,3", "tiger128,4",
  "tiger160,4", "tiger192,4", "snefru", "snefru256", "gost", "gost-crypto", "adler32", "crc32",
  "crc32b", "fnv132", "fnv1a32", "fnv164", "fnv1a64", "joaat", "haval128,3", "haval160,3", "haval192,3",
  "haval224,3", "haval256,3", "haval128,4", "haval160,4", "haval192,4", "haval224,4", "haval256,4",
  "haval128,5", "haval160,5", "haval192,5", "haval224,5", "haval256,5"
```


### Hashing

There are two different ways to hash a request. 

For GET:

You must hash the url not including the baseurl. ex. staing.gotmoby.com/api would not be included

For POST:

You must hash the raw post body.

These are the steps that will be taken in PHP, In order to repeat the hashing process in a different language you must look up the HMAC hashing techniques in your language of choice.

Hash the contents using using HMAC with the algorithm you would like to use. Make sure that you get the binary output from the HMAC hash.
After you have the binary output base64 encode it and place it in the {hash} location in the Authorization header.
Use the private key to perform the hash.
place the algorithm that you used in the {algorithm} location

```
 $hash = base64_encode( // we base64 encode the binary output from HMAC
  hash_hmac( 'sha1', // the algorithm used for the hashing
  '/drivers-licenses?perPage=30&timeStamp=2016-11-23T18:54:37.991Z', // for GET request we use the url without the baseUrl with the leading slash
  '9c7dbe349e13d25ff67f00ba9fc383d2', // the private key matching the account. The private key will never be sent accross the wire
  true // this argument set to true means that the HMAC will output binary
  ));
```



Example GET Request using HMAC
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
#### And the php code to generate that hash
```
$hash = base64_encode( // we base64 encode the binary output from HMAC
hash_hmac( 'sha1', // the algorithm used for the hashing
'timeStamp=2016-11-23T19%3A26%3A18.407Z&name=Test+Person&postBackUrl=test&uniqueId=my_test_id', // for a POST request we hash the raw body. be sure content type is set correctly or the server may hash it differently
'9c7dbe349e13d25ff67f00ba9fc383d2', // the private key matching the account. The private key will never be sent accross the wire
true // this argument set to true means that the HMAC will output binary
));
```