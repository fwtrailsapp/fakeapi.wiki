# REST API Schema

## Table of contents

1. Overview
2. 

## Overview

### POST Requests

For POST, all params are sent as a JSON object in the body of the request. These headers should contain Content-Type: application/json.

### Auth Token

After POST /login, the server will send back an auth token. Clients should send this token when making ANY future requests so the server knows with which user it’s dealing. The headers for all other requests should contain it like ‘Trails-Api-Key: ab83920bdc826bdaf’

### HTTP Status Codes

