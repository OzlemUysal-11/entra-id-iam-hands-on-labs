# Lab 01 – SAML 2.0 and Single Sign-On (SSO)

## 1. Objective

Configure and validate SAML-based Single Sign-On using Microsoft Entra ID as an Identity Provider (IdP).

## 2. Lab Environment

- Identity Provider (IdP): Microsoft Entra ID
- Service Provider (SP): IAM Showcase SAML Test Application
- Authentication Protocol: SAML 2.0
- Environment: Dedicated IAM test environment

## 3. Configuration and Implementation

### Step 01 – Enterprise Application Creation

![Enterprise Application Creation](./01-enterprise-application-created.png.png)

Created an enterprise application in Microsoft Entra ID to establish the foundation for SAML-based Single Sign-On.

### Step 02 – Basic SAML Configuration

![Basic SAML Configuration](./02-basic-saml-configuration.png.png)

Configured the SAML Identifier (Entity ID) and Reply URL (Assertion Consumer Service endpoint) to establish communication between Microsoft Entra ID and the Service Provider.

### Step 03 – Attributes and Claims

![Attributes and Claims](./03-attributes-and-claims.png.png)

Configured user attribute mappings to define the identity information transmitted to the Service Provider through SAML assertions.

### Step 04 – SAML Signing Certificate

![SAML Signing Certificate](./04-saml-certificate.png.png)

Reviewed the SAML signing certificate and federation metadata required to establish trust and validate the authenticity and integrity of signed SAML messages.

### Step 05 – User Assignment

![User Assignment](./05-user-assignment.png.png)

Assigned a test user to the enterprise application to configure application access.

### Step 06 – My Apps User Access

![My Apps User Access](./06-myapps-user-access.png.png)

Accessed the Microsoft My Apps portal using the assigned test user account to initiate Single Sign-On.

### Step 07 – SAML SSO Validation

![SAML SSO Validation](./07-saml-demo.png.png)

Successfully tested SAML-based authentication using the IAM Showcase SAML Test Application, validating the Single Sign-On configuration.

## 4. Testing Results

- Enterprise application created.
- SAML configuration implemented.
- User attributes and claims configured.
- Test user assigned to the application.
- Application accessed through Microsoft My Apps.
- SAML SSO authentication successfully tested.

## 5. Security Best Practices

- Use a dedicated test environment.
- Apply the principle of least privilege.
- Review SAML signing certificate validity.
- Protect credentials, tokens, and sensitive identity information.
- Redact environment-specific identifiers before publishing documentation.

## 6. Lessons Learned

This lab provided practical experience with:

- Identity Provider and Service Provider relationships.
- SAML 2.0 authentication and identity federation.
- User attribute and claim mapping.
- Certificate-based trust.
- Application access management.
- End-to-end Single Sign-On testing.

## 7. Lab Status

**Completed – SAML SSO successfully configured and tested.**
