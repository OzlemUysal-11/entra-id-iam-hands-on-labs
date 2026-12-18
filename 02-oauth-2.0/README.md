# OAuth 2.0 Lab
# OAuth 2.0 Lab – Microsoft Entra ID & Microsoft Graph API

## Overview

This hands-on lab demonstrates the configuration and testing of OAuth 2.0 authentication and delegated API authorization using Microsoft Entra ID, Postman, and Microsoft Graph API.

The lab covers application registration, redirect URI configuration, API permissions, client secret creation, OAuth 2.0 testing, user consent, and security cleanup.

## Objectives

- Understand OAuth 2.0 authentication and authorization concepts.
- Register an application in Microsoft Entra ID.
- Configure a redirect URI.
- Assign delegated Microsoft Graph API permissions.
- Create and manage a client secret.
- Test OAuth 2.0 authorization using Postman.
- Validate an authenticated Microsoft Graph API request.
- Review user consent and credential security.

## Tools and Technologies

- Microsoft Entra ID (Azure Active Directory)
- Microsoft Azure Portal
- OAuth 2.0
- Postman
- Microsoft Graph API
- Microsoft Graph `User.Read` delegated permission

## Lab Implementation

### Step 1 – Application Registration

An application registration was created in Microsoft Entra ID to establish an identity for the OAuth 2.0 client application.

![App Registration Created](01-app-registration-created.png)

### Step 2 – Redirect URI Configuration

A redirect URI was configured for the application to support the OAuth 2.0 authorization process.

![Redirect URI Configuration](02-redirect-uri-configuration.png)

### Step 3 – Microsoft Graph API Permissions

The delegated `User.Read` permission was configured to allow the application to request access to the signed-in user's basic profile information through Microsoft Graph API.

![API Permissions User Read](03-api-permissions-user-read.png)

### Step 4 – Client Secret Creation

A client secret was created for the registered application to support confidential client authentication.

Client secrets are sensitive credentials and must not be exposed in public repositories, screenshots, or documentation.

![Client Secret Created](04-client-secret-created.png)

### Step 5 – OAuth 2.0 Testing with Postman

Postman was used to test OAuth 2.0 authorization and make an authenticated request to Microsoft Graph API.

The captured test result shows an HTTP `200 OK` response, indicating that the API request completed successfully.

![OAuth2 Postman Graph API 200 OK](05-OAuth2_Postman_Graph_API_200_OK.png)

### Step 6 – Client Secret Deletion

The client secret was deleted as part of the laboratory security cleanup process.

Removing credentials that are no longer required reduces the risk of unauthorized use.

![Client Secret Deleted](06-Client-Secret-Deleted.png)

### Step 7 – User Consent

The user consent configuration was reviewed to understand how delegated permissions are presented and authorized within the Microsoft identity platform.

![User Consent](07-User-Consent.png)

## Results

The laboratory documented the key stages of OAuth 2.0 application configuration and Microsoft Graph API integration.

Key outcomes included:

- Microsoft Entra ID application registration.
- Redirect URI configuration.
- Delegated Microsoft Graph API permission configuration.
- Client secret lifecycle management.
- A successful Microsoft Graph API request returning HTTP `200 OK`.
- User consent review.
- Client secret deletion as a security cleanup measure.

## Security Considerations

OAuth 2.0 implementations should follow security best practices:

- Apply the principle of least privilege.
- Protect client secrets and access tokens.
- Avoid committing sensitive credentials to GitHub.
- Use secure redirect URIs.
- Prefer Authorization Code Flow with PKCE for supported interactive clients.
- Remove unused credentials and permissions.
- Review user consent and application access regularly.

## Conclusion

This lab provided practical experience with OAuth 2.0 authorization, Microsoft Entra ID application configuration, and Microsoft Graph API testing.

It also reinforced the importance of delegated permissions, secure credential management, and user consent in modern identity and access management environments.
