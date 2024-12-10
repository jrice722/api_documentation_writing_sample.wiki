This is the technical writing portfolio of Jamil Rice

#Sample Stripe API Documentation
##Introduction
 ->what is Stripe; What's this API all about; Use this API for...finance management of online stores...
##How to Connect to the Stripe API
...To connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on tripe.com, to be able to get full access...

##How to Authenticate to the Stripe API
go there... do that... obtain the API key.
Stripe API supports the following types of authentication:
- bearer token...
give an example of what it may look like: 
"Authorization: Bearer sk_test_51MD5fJIKqGepvEqghszNVi0n1TbFWKSASBDe2suzfWNzD7cfJCX2pcbR8fyXLGLcKIxBL1JJAA22WbLdTcP5Im4B00nCRyL1RX"

##Requests and Responses of the Stripe API
what are the requests you can use...
what can you expect as a response...


##Functionality
What can you do using the Stripe API?

As a developer using the Stripe API, you can:
- Check the balance on a credit card
-...

### Balance
you can use the balance request to find the amount available on a credit card...

`GET` operation is only possible for this request!
Endpoint for this operation:

`{{baseUrl}}/v1/balance`

Responses will return standard code

Response code '200: OK
`{`
    `"error": {`
        `"message": "Invalid API Key provided: <BearerT*ken>",`
        `"type": "invalid_request_error"`
    `}`
`}`


####Parameters:

`Parameter1`- this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example...