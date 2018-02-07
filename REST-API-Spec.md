#### Table of Contents

General

* [Error Handling](#error-handling)
* [API Authentication](#api-authentication)

API Requests

* [Create crowdfunding](#create-crowdfunding)
* [Get crowdfunding balance](#get-crowdfunding-balance)

---

## Error Handling

When an error occurs, all API requests return a 4xx status code and the following error payload:

    {
      errorCode: int,       # error-code
      errorMessage: string  # description of the problem
    }



---

## API Authentication

All requests must send a valid **access token** in the HTTP header `Authorization` with this format: `Bearer {access-token}`. An example header would look like this:

    Authorization: Bearer 0271b072-80bc-4231-9a73-1f11472fa7fd
If the API request does not include a valid access token, the REST api returns `403 Forbidden`.

---

# API Calls

## Create crowdfunding

Create a new crowdfunding campaign. Returns the public address where participants can send NEO and GAS to, and a NEP-2 encrypted private key.

**Request**

    POST /crowdfunding/create
    {
      walletPassword: string
    }

**Response**

Success: `200 OK`

    {
      address: string
      nep2_key: string  # nep2 encrypted private key
    }

---

## Get crowdfunding balance

Get the current NEO and GAS balances of a crowdfunding address

**Request**

    GET /crowdfunding/{address}

**Response**

Success: `200 OK`

    {
      balanceNeo: string
      balanceGas: string
    }


