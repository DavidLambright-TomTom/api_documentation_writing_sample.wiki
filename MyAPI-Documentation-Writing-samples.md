This is the technical writing portfolio of David Lambright.

# Sample Stripe API Documentation
## Introduction
   -> What is Stripe; What's the API all about; Use this API for financial management of online stores.
## How to connect to the Stripe API
   -> To connect to the Stripe API, you need to use the base URL: https://api.stripe.com
   You also need to register for ran account on Stripe.com, to be able to gain full access.

## How to Authenticate the Stripe API 
   Obtain the API key.
   Stripe AIP supports the following types of authentication: 
   - The Stripe API uses [API keys](https://docs.stripe.com/keys) to authenticate requests. You can view and manage your API keys in [the Stripe Dashboard](https://dashboard.stripe.com/login?redirect=/apikeys).

Test mode secret keys have the prefix sk_test_ and live mode secret keys have the prefix sk_live_. Alternatively, you can use [restricted API keys](https://docs.stripe.com/keys#limit-access) for granular permissions.

Your API keys carry many privileges, so be sure to keep them secure! Do not share your secret API keys in publicly accessible areas such as GitHub, client-side code, and so forth.

All API requests must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.

## Requests and responses of the Stripe API
   What kinds of requests you can use....
   What can you expect as a response....

## Functionality
   What can you do with the Stripe API?

   As a developer using the Stripe API, you can:
   - Check balance on a credit card
   - Create events
   - Do refunds
   - Etc.

### Balance
    What can you do with the Stripe API?
    You can use the balance request to find out the available amount on your Stripe account.

    GET operation is possible only for this request! End point for this operation: 
    {{baseUrl}}/v1/balance

    
#### Responses

    Responses return standard codes.
     
    - Response code `200 OK`

`{`
    `"object": "balance",`
    `"available": [`
        `{`
            `"amount": 0,`
            `"currency": "eur",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `],`
    `"livemode": true,`
    `"pending": [`
        `{`
            `"amount": 0,`
            `"currency": "eur",`
            `"source_types": {`
                `"card": 0`
            `}`
        `}`
    `]`
`}`

    - 400 Bad request

#### Parameters
     Parameter1 - this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example; 


