#### Table of Contents

General

* [Error Handling](#error-handling)
* [API Authentication](#api-authentication)

API Requests

* [Create wallet](#create-wallet)
* [Create crowdfunding](#create-crowdfunding)
* [Get IMU balance](#get-imu-balance)
* [Get total amount of contributions for a crowdfunding address](#get-total-contributions-for-a-crowdfunding-address)
* [Get total number of contributions for a crowdfunding address](#get-total-number-of-contributions-for-a-crowdfunding-address)
* [Reward {address} with $IMU](#reward-address-with-imu)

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


## Create wallet

Create a new wallet.

**Request**

    POST /wallets/create
    {
      password: string  # minimum 8 characters
    }

**Response**

Success: `200 OK`

    {
      address: string
      nep2_key: string  # nep2 encrypted private key
    }

---

## Create crowdfunding

Create a new crowdfunding campaign. Returns the public address where participants can send IMU tokens to.

**Request**

    POST /crowdfunding/create
    {
      memberAddresses: string[]
    }

**Response**

Success: `200 OK`

    {
      crowdfundingAddress: string
    }

---

## Get IMU balance

Get the current IMU balances of an address

**Request**

    GET /imuBalance/{address}

**Response**

Success: `200 OK`

    {
      balanceImu: int
    }

`balanceImu` is an integer which includes 8 decimals. For instance, if a user owns 10.5 IMU, `balanceImu` is `1050000000`.

---

## Get total contributions for a crowdfunding address

Get the total amount of IMU contributed to a crowdfunding address

**Request**

    GET /crowdfundingTotalContributions/{address}

**Response**

Success: `200 OK`

    {
      crowdfundingTotalImu: int
    }


`crowdfundingTotalImu` is an integer which includes 8 decimals. For instance, if the total contributions were 10.5 IMU, `crowdfundingTotalImu` would be `1050000000`.


---

## Get total number of contributions for a crowdfunding address

Get the total number of contributions (transfers) to this address.

**Request**

    GET /crowdfundingNumContributions/{address}

**Response**

Success: `200 OK`

    {
      crowdfundingNumContributions: int
    }




---


## Reward {address} with $IMU

Reward the specified address with $IMU

**Request**

    POST /imu/reward
    {
      address: string
    }
**Response**

Success: `200 OK`
