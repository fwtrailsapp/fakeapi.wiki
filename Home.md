# REST API Schema

## Table of contents

1. Overview
2. 

## Overview

### POST Requests

For POST, all params are sent as a JSON object in the body of the request. These headers should contain Content-Type: application/json.

### Auth Token

After POST /login, the server will send back an auth token. Clients should send this token when making ANY future requests so the server knows with which user it’s dealing. The headers for all other requests should contain it like ‘Trails-Api-Key: ab83920bdc826bdaf’

### Auth Considerations

The authorization tokens will most likely (depending on our implementation) come with some sort of expiration time. Once the tokens are expired, new tokens will need to be requested by the application. The solution to this problem is to save the email/password combination that the user logged in with initially on the device, and simply - in the background - use those credentials to re-request new auth tokens by sending new login POST requests. 

Users will have an email/password auto-fill option for the login screen (e.g. a ‘Remember Me’ checkbox). If this option is selected, the email/password combination will be permanently stored on the device such that the email and password fields will be filled automatically when the screen is displayed. If the box is unchecked, the email/password combination will be deleted from the device once the application is closed.

### HTTP Status Codes

* HTTP 200: The request has completed successfully.
* HTTP 400: The request is invalid. The format of the sent data is invalid or doesn’t include all required fields.
* HTTP 401: The auth token was not included in the request headers. For POST login, The username and password are incorrect.
* HTTP 419: The auth token is no longer (or never was) valid and should be re-obtained before making any more requests.

### Date Format

All absolute dates are sent in ISO 8601 format. This is a standard which has support from all of our platforms.

## API Endpoints

### POST /trails/api/1/login

Attempts login by authenticating username and password. For valid username/password combinations, the server returns an authorization token that is necessary for all subsequent API calls. The authorization token will be used both for authorization and for identification. See the overview section for how to embed it.

#### Params

* email
* password

#### HTTP 200 Response

* authtoken - a long hexadecimal string to identify this user’s requests

#### Other HTTP Responses

* HTTP 401 - Incorrect email/password

### POST /trails/api/1/account/create

This request creates a new account; it does not require an authtoken. You will likely want to immediately POST login after this request to receive an authtoken.

#### Params

* email
* password
* optionals: all remaining account fields are optional (TODO: which?)

#### Other HTTP Responses

* HTTP 200 - Account created successfully
* HTTP 400 - Bad request. Returned if optional contains a key not known (TODO: which are known?)
* HTTP 401 - email or password was rejected or already in use