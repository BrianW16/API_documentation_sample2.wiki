This is a technical writing course portfolio sample made during a course. Do not take seriously.

# Sample Stripe API doc
## Introduction
 -> What is Stripe; What's this API all about; Use this API for...
## How to connect to the Stripe API
... To connect to the Stripe API, use the https://api.stripe.com base URL.
You also must register for an account on Stripe.com to get full access.
## How to authenticate to the Stripe API
go there... do that... obtain the API key.
Types of supported authentication:
- bearer token
It may look like:
"Authorization: Bearer sk_test_51NTA0iChgxwFYIGsNVb9Wxcd4TTrGcDVTgonb2X7CfuoOdY5Zn7LES6XDWrJzkRaVV5X5pTD3YNMXjToqdzR5MIX00LlUepMwu" 

##  Requests and Responses
Requests you can use...
What you can expect as a response...
  200: OK
  400: Bad Request

## Function
What you can do using the Stripe API?

As a developer using the Stripe API, you can:
- Check balance on a credit card
- Issue refunds
- Etc.
- ...
## Balance
You can use the balance request to find out the amount available on a credit card.

`GET `operation is used for this request.
Endpoint for this operation: 
`**{{baseUrl}}/v1/balance**`

### Responses
Will return standard codes.

Response Code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}`

### Parameters:

`param1` - when to use; type; optional/mandatory; prefixed values; example...