# Authentication Module (`auth.go`)

## Overview
The `auth.go` module provides authentication utilities for interacting with the IBM MaaS360 API. It supports both username/password and refresh token authentication, manages service URLs based on billing ID, and handles token retrieval and printing. This module is essential for obtaining and refreshing authentication tokens required for all MaaS360 API requests.

## Key Features

- **Authenticate with Username/Password**  
  Obtain an auth token using user credentials.

- **Refresh Token Authentication**  
  Refresh an existing auth token using a valid refresh token.

- **Service URL Resolution**  
  Automatically selects the correct MaaS360 service endpoint based on the billing ID.

- **Token Management**  
  Retrieve, print, and manage auth and refresh tokens.

- **Basic Auth Utility**  
  Generate HTTP Basic Auth headers for legacy endpoints.

## Main Functions

### `GetServiceURL(billingID string) (string, error)`
- Returns the correct MaaS360 service URL for a given billing ID.
- Billing IDs starting with 1, 2, 3, 4, or 6 are mapped to their respective service endpoints.
- Returns an error for invalid or empty billing IDs.

### `GetToken(billingID, appID, accessKey, username, password, refresh string) (string, string, error)`
- Retrieves an authentication token and refresh token.
- Uses username/password if provided; otherwise, uses the refresh token.
- Returns both tokens and any error encountered.

### `authentication(billingID, appID, accessKey, username, password string) (*AuthResponse, error)`
- Performs authentication using username and password.

### `refreshToken(billingID, appID, accessKey, username, refreshToken string) (*AuthResponse, error)`
- Performs authentication using a refresh token.

### `doAuthRequest(...)`
- Internal helper to construct and send authentication requests.

### `GetBasicAuth(username, password string) string`
- Returns a Basic Auth header value for the given username and password.

### `printTokens(resp AuthResponse)`
- Prints the authentication and refresh tokens to the console.

## Data Structures

- **`maaS360AdminAuth`**: Represents the authentication payload.
- **`authRequest` / `authParams`**: Wraps the authentication payload for API requests.
- **`AuthResponseBody` / `AuthResponse`**: Represents the structure of the authentication response.

## Usage Example

```go
token, refresh, err := auth_api.GetToken(
    billingID,
    appID,
    accessKey,
    username,
    password,
    refreshToken,
)
if err != nil {
    log.Fatalf("Error authenticating: %v", err)
}
fmt.Println("Auth Token:", token)
fmt.Println("Refresh Token:", refresh)
