---
title: "WebAuthn Challenge for the OAuth Authorization Challenge Endpoint"
abbrev: "ACE WebAuthn Challenge"
category: std

docname: draft-cappalli-oauth-ace-webauthn-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Web Authorization Protocol"
keyword:
 - oauth
 - webauthn
 - passkeys
 - native apps
 - first-party
venue:
  group: "Web Authorization Protocol"
  type: "Working Group"
  mail: "oauth@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/oauth/"
  github: "timcappalli/draft-cappalli-oauth-ace-webauthn"
  latest: "https://timcappalli.github.io/draft-cappalli-oauth-ace-webauthn/draft-cappalli-oauth-ace-webauthn.html"
author:
 -
    fullname: Tim Cappalli
    organization: Okta
    email: timcappalli@cloudauth.dev

normative:
  RFC6749:
  RFC8259:
  RFC8414:
  IANA.oauth-parameters:
  AUTHZ-CHALLENGE:
    title: "OAuth Authorization Challenge Endpoint"
    target: https://datatracker.ietf.org/doc/draft-ietf-oauth-first-party-apps/
    author:
      - ins: A. Parecki
        name: Aaron Parecki
      - ins: G. Fletcher
        name: George Fletcher
      - ins: P. Kasselman
        name: Pieter Kasselman
    seriesinfo:
      Internet-Draft: draft-ietf-oauth-first-party-apps
  WEBAUTHN:
    title: "Web Authentication: An API for accessing Public Key Credentials Level 3"
    target: https://www.w3.org/TR/webauthn-3/
    author:
      - org: World Wide Web Consortium (W3C)

informative:
  RFC8176:
  RFC8792:
  RFC9449:
  RFC9470:
  ANDROID-CREDMAN:
    title: "Credential Manager"
    target: https://developer.android.com/identity/sign-in/credential-manager
    author:
      - org: Google
  ANDROID-DAL:
    title: "Digital Asset Links"
    target: https://developers.google.com/digital-asset-links
    author:
      - org: Google
  APPLE-PASSKEYS:
    title: "Public-Private Key Authentication"
    target: https://developer.apple.com/documentation/authenticationservices/public-private-key-authentication
    author:
      - org: Apple
  APPLE-ASSOC-DOMAINS:
    title: "Supporting associated domains"
    target: https://developer.apple.com/documentation/xcode/supporting-associated-domains
    author:
      - org: Apple
  OPENID4VCI:
    title: "OpenID for Verifiable Credential Issuance 1.1"
    target: https://openid.github.io/OpenID4VCI/openid-4-verifiable-credential-issuance-1_1-wg-draft.html
    author:
      - org: OpenID Foundation

--- abstract

This document defines an extension to the OAuth Authorization Challenge Endpoint that allows an authorization server to request authentication of a user using a WebAuthn credential, such as a passkey, and also to request the creation of one for a new or existing user.
It defines how the authorization server conveys WebAuthn ceremony options to the client, how the client returns the resulting WebAuthn response, and the associated error codes and metadata.

--- middle

# Introduction

The OAuth Authorization Challenge Endpoint {{AUTHZ-CHALLENGE}} allows a client to drive the user authentication experience natively, by exchanging a series of requests and responses with the authorization server until an authorization code is issued.
The base specification intentionally leaves the specific authentication challenges, and the request and response parameters used to carry them, to profiles and extensions.

Web Authentication {{WEBAUTHN}} is the W3C API through which applications use public key credentials, including passkeys, to authenticate users in a phishing-resistant manner.
Native application platforms expose equivalent APIs (for example, {{ANDROID-CREDMAN}} and {{APPLE-PASSKEYS}}) that accept and produce data structures that are compatible with, or equivalent to, those defined by {{WEBAUTHN}}.

This document defines a WebAuthn challenge for the Authorization Challenge Endpoint.
Using this extension:

- the authorization server acts as the WebAuthn Relying Party;
- the authorization server conveys WebAuthn ceremony options to the client within the Authorization Challenge Endpoint's existing error-response model, either on its own initiative or at the client's request;
- the client invokes the platform's WebAuthn API, and returns the resulting credential to the Authorization Challenge Endpoint; and
- the authorization server verifies the response and continues the authorization flow, ultimately issuing an authorization code.

Both the authentication ceremony (asserting an existing credential) and the registration ceremony (creating a new credential) are supported.

This extension can be used by both first-party and third-party clients.
Because a WebAuthn credential is scoped to the Relying Party, and the platform decides which applications can use it, the two cases have different security and privacy properties.
{{client-types}} defines the requirements for each, and {{security}} and {{privacy}} discuss the differences.

## Relationship to the Authorization Challenge Endpoint

This document extends {{AUTHZ-CHALLENGE}} and does not change its processing model.
In particular:

- The Authorization Challenge Endpoint continues to respond with either an authorization code or an error response.
  WebAuthn ceremony options are conveyed as additional members of an `insufficient_authorization` error response ({{options-response}}).
- WebAuthn ceremony state is bound to the `auth_session` defined by {{AUTHZ-CHALLENGE}}.
- All requirements of {{AUTHZ-CHALLENGE}}, including those that apply to first-party and third-party clients, continue to apply.

Editor's Note: {{AUTHZ-CHALLENGE}} is being renamed from "OAuth 2.0 for First-Party Applications" (draft-ietf-oauth-first-party-apps) to "OAuth Authorization Challenge Endpoint".
It is also expected to be generalized from first-party clients to both first-party and third-party clients, similar to Interactive Authorization in {{OPENID4VCI}}.
This document anticipates that change.
Its references and terminology will be updated once the revised draft is published.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

## Terminology

This specification uses the terms "Access Token", "Authorization Code", "Authorization Server", "Client", and "Token Endpoint" defined by {{RFC6749}}, and the terms "Authorization Challenge Endpoint", "Authorization Challenge Request", and "auth session" defined by {{AUTHZ-CHALLENGE}}.

This specification uses the terms "Relying Party", "Relying Party Identifier" (RP ID), "Public Key Credential", "Discoverable Credential", "Authentication Ceremony", "Registration Ceremony", "User Verification", "Client Data", "Authenticator Data", and "User Handle" defined by {{WEBAUTHN}}.

First-Party Client:
: A client controlled by the same entity as the authorization server, which users understand as belonging to that entity.

Third-Party Client:
: Any client that is not a first-party client.

Platform Association:
: A mechanism through which a Relying Party declares which native applications the platform allows to request WebAuthn ceremonies for its RP ID.
  Examples include {{ANDROID-DAL}} and {{APPLE-ASSOC-DOMAINS}}.

Privileged Caller:
: An application or platform component that the platform allows to request WebAuthn ceremonies for any RP ID, and to supply the origin or client data itself.
  Examples include web browsers, credential managers, and platform components that act on behalf of other applications.

Platform Client:
: A client that is part of the platform itself, such as an operating system service, and that performs an authorization flow on behalf of the user or of another application in a context the platform trusts.
  A platform client is typically a privileged caller.

Passkey:
: A discoverable WebAuthn credential.
  This extension is not limited to passkeys; non-discoverable WebAuthn credentials can also be used.

Platform WebAuthn API:
: The API through which the client requests a WebAuthn ceremony.
  For a client running in a web browser this is the API defined by {{WEBAUTHN}}.
  For a native client this is the operating system's equivalent API.

JSON-serialized types:
: This document refers to the following JSON-compatible dictionaries defined by {{WEBAUTHN}}: `PublicKeyCredentialRequestOptionsJSON`, `PublicKeyCredentialCreationOptionsJSON`, `AuthenticationResponseJSON`, and `RegistrationResponseJSON`.
  In these dictionaries, binary values are represented as base64url-encoded strings without padding.

# Protocol Overview

~~~ ascii-art
+----------+        +----------+        +-----------------------+
| Platform |        |          |        | Authorization Server  |
| WebAuthn |        |  Client  |        |  (WebAuthn Relying    |
|   API    |        |          |        |   Party)              |
+----------+        +----------+        +-----------------------+
     |                    |                        |
     |                    |-(A) Authz Challenge    |
     |                    |    Request ----------->|
     |                    |                        |
     |                    |<-(B) 403 insufficient_ |
     |                    |    authorization, with |
     |                    |    auth_session and    |
     |                    |    WebAuthn options ---|
     |                    |                        |
     |<-(C) get() or      |                        |
     |    create() -------|                        |
     |                    |                        |
     | (user verification)|                        |
     |                    |                        |
     |-(D) WebAuthn ----->|                        |
     |    response        |                        |
     |                    |-(E) Authz Challenge    |
     |                    |    Request with        |
     |                    |    auth_session and    |
     |                    |    webauthn_response ->|
     |                    |                        |
     |                    |<-(F) authorization_    |
     |                    |    code, or a further  |
     |                    |    challenge ----------|
     |                    |                        |
~~~
{: #fig-flow title="WebAuthn Challenge Flow"}

(A)
: The client sends an Authorization Challenge Request as defined in {{AUTHZ-CHALLENGE}}.
  The client MAY include the `webauthn_options_request` parameter ({{options-request}}) to ask for WebAuthn options, for example to start a passkey autofill experience before the user has entered an identifier.

(B)
: The authorization server determines that a WebAuthn ceremony is required or acceptable.
  It generates a challenge, associates it with an `auth_session`, and returns an `insufficient_authorization` error response containing the WebAuthn options ({{options-response}}).

(C)
: The client passes the options to the platform WebAuthn API ({{client-ceremony}}).

(D)
: The platform, together with an authenticator, performs the ceremony, including any user verification, and returns a public key credential to the client.

(E)
: The client serializes the credential and sends it to the Authorization Challenge Endpoint in the `webauthn_response` parameter, along with the `auth_session` ({{webauthn-response}}).

(F)
: The authorization server verifies the response ({{as-processing}}).
  It then either issues an authorization code, or responds with a further challenge, as defined by {{AUTHZ-CHALLENGE}}.
  The client exchanges the authorization code at the token endpoint as defined in {{AUTHZ-CHALLENGE}}.

# Requesting WebAuthn Options {#options-request}

An authorization server can return WebAuthn options whenever its policy determines that a WebAuthn ceremony is appropriate ({{options-response}}).
A client can also explicitly request WebAuthn options by including the following parameter in an Authorization Challenge Request:

"webauthn_options_request":
: OPTIONAL.
  The WebAuthn ceremony for which the client requests options.
  The value MUST be one of:

  - `get`: request options for an authentication ceremony.
  - `create`: request options for a registration ceremony.

The `webauthn_options_request` parameter is a request, not a directive.
The authorization server decides, according to its own policy, whether to return WebAuthn options, return options for a different ceremony, require a different challenge, or respond with any other response defined by {{AUTHZ-CHALLENGE}}, such as `redirect_to_web`.

A client MUST NOT include both `webauthn_options_request` and `webauthn_response` ({{webauthn-response}}) in the same request.

## Requesting Authentication Options

A client typically requests authentication options:

- at the start of a sign-in experience, to offer passkey autofill (WebAuthn conditional mediation) or a "sign in with a passkey" option before the user has provided an identifier; or
- after providing a user identifier (for example, using the `login_hint` parameter), to request options for that user's credentials.

When the request does not identify a user, the authorization server SHOULD return options suitable for discoverable credentials, that is, with an empty or absent `allowCredentials` member.

## Requesting Registration Options

A client typically requests registration options to offer the user the ability to create a passkey, for example after the user has signed in with another method, or during account sign-up.

The authorization server MUST NOT return registration options unless the request includes an `auth_session` that is associated with a user account and that satisfies the authorization server's policy for adding a credential to that account (for example, the user has recently authenticated, or the account is being created in the current session).
If this condition is not met, the authorization server MUST NOT return registration options, and SHOULD instead respond as it would to a request without `webauthn_options_request`.

# WebAuthn Options Response {#options-response}

To request that the client perform a WebAuthn ceremony, the authorization server responds with an error response as defined in {{AUTHZ-CHALLENGE}}, using the `insufficient_authorization` error code and HTTP 403 (Forbidden) status code, and including exactly one of the following members:

"webauthn_get_options":
: A JSON object containing the options for an authentication ceremony.
  The object MUST conform to `PublicKeyCredentialRequestOptionsJSON` as defined in {{WEBAUTHN}}, with the additional requirements in {{get-options}}.

"webauthn_create_options":
: A JSON object containing the options for a registration ceremony.
  The object MUST conform to `PublicKeyCredentialCreationOptionsJSON` as defined in {{WEBAUTHN}}, with the additional requirements in {{create-options}}.

The response MUST also include an `auth_session`.
The authorization server MUST associate the challenge contained in the options with that `auth_session` (see {{challenge-binding}}).

The response MAY include other members defined by the authorization server or by other extensions, for example to offer the user a choice between a WebAuthn ceremony and another authentication method.
A client that does not support, or chooses not to perform, the WebAuthn ceremony MAY proceed with any other challenge the response offers.

The authorization server SHOULD only return WebAuthn options to clients that it knows support this extension.
How the authorization server determines this (for example, through client registration, or because the client previously sent a parameter defined by this extension) is out of scope for this specification.

An example response containing authentication options:

~~~ http-message
HTTP/1.1 403 Forbidden
Content-Type: application/json
Cache-Control: no-store

{
  "error": "insufficient_authorization",
  "auth_session": "ce6772f5e07bc8361572f",
  "webauthn_get_options": {
    "challenge": "oSq6Y4KSsD75ZcNS1J3m-22idop9K2xQTSiPhoF_XFQ",
    "timeout": 300000,
    "rpId": "login.example.com",
    "allowCredentials": [],
    "userVerification": "required"
  }
}
~~~

## Authentication Options {#get-options}

In addition to the requirements of {{WEBAUTHN}} for `PublicKeyCredentialRequestOptionsJSON`:

- The `challenge` member MUST be generated by the authorization server as described in {{challenge-binding}}.
- The `rpId` member MUST be present.
  A web browser can derive a default RP ID from the calling origin, but native platform WebAuthn APIs require the RP ID to be supplied explicitly.
- The `userVerification` member SHOULD be present.
  If the authorization server requires user verification (for example, to satisfy requested `acr_values` as described in {{RFC9470}}), it MUST be set to `required`.

## Registration Options {#create-options}

In addition to the requirements of {{WEBAUTHN}} for `PublicKeyCredentialCreationOptionsJSON`:

- The `challenge` member MUST be generated by the authorization server as described in {{challenge-binding}}.
- The `id` member of the `rp` object MUST be present, for the same reason as `rpId` in {{get-options}}.
- The `user` object MUST describe the user account associated with the `auth_session`.
  The `id` member of the `user` object MUST be the authorization server's user handle for that account, and MUST NOT contain personally identifying information, as required by {{WEBAUTHN}}.
- The `excludeCredentials` member SHOULD list the credentials already registered for the account with the same RP ID, to prevent the user from registering duplicate credentials on the same authenticator.

## Options in Token Endpoint Responses

{{AUTHZ-CHALLENGE}} allows the token endpoint to respond to a token request, such as a refresh token request, with an `insufficient_authorization` error and an `auth_session`.
The authorization server MAY include `webauthn_get_options` in such a response, under the same requirements as in {{options-response}}.
The client then continues at the Authorization Challenge Endpoint as described in {{webauthn-response}}.

# Performing the WebAuthn Ceremony {#client-ceremony}

On receiving WebAuthn options, the client invokes the platform WebAuthn API, using `webauthn_get_options` for an authentication ceremony or `webauthn_create_options` for a registration ceremony.

The client MUST NOT modify the `challenge`, `rpId`, `rp`, `user`, `allowCredentials`, or `excludeCredentials` members.
The client MAY omit members, such as `hints` or `extensions`, that the platform WebAuthn API does not support.

The client MAY perform an authentication ceremony using conditional mediation (passkey autofill), if the platform supports it.
In that case, if the user instead proceeds with another sign-in method, the client SHOULD abort the pending WebAuthn request and continue with the same `auth_session`.

If the ceremony fails or the user cancels it, the client MAY continue the flow with another challenge offered by the authorization server, or MAY send a new Authorization Challenge Request.
This specification does not define a way to report WebAuthn client errors to the authorization server.

{{platform-mapping}} gives non-normative guidance on mapping the options and responses to common platform WebAuthn APIs.

# Submitting the WebAuthn Response {#webauthn-response}

After a successful ceremony, the client sends an Authorization Challenge Request to the Authorization Challenge Endpoint including the following parameters:

"auth_session":
: REQUIRED.
  The `auth_session` value received with the WebAuthn options, or any later `auth_session` value the client has received for the same flow, as described in {{AUTHZ-CHALLENGE}}.

"webauthn_response":
: REQUIRED.
  The public key credential returned by the platform WebAuthn API, serialized as a JSON {{RFC8259}} text.
  For an authentication ceremony the value MUST be an `AuthenticationResponseJSON` object, and for a registration ceremony a `RegistrationResponseJSON` object, as defined in {{WEBAUTHN}}.

The `webauthn_response` value is a JSON text carried directly as the value of a form parameter, using the `application/x-www-form-urlencoded` encoding required by {{AUTHZ-CHALLENGE}}.
It is not otherwise encoded.
A client running in a web browser can obtain this value by calling `JSON.stringify()` on the `PublicKeyCredential` object, which invokes its `toJSON()` method.

The client MUST NOT include `webauthn_options_request` in the same request.

For example (with line breaks for display purposes only):

~~~ http-message
POST /authorize-challenge HTTP/1.1
Host: server.example.com
Content-Type: application/x-www-form-urlencoded

auth_session=ce6772f5e07bc8361572f
&webauthn_response=%7B%22id%22%3A%229UDr4rkPvXprc7IJzhsZYw3LrvnF9
jPGaFVhrB2FrrU%22%2C%22rawId%22%3A%229UDr4rkPvXprc7IJzhsZYw3Lrvn
F9jPGaFVhrB2FrrU%22%2C%22type%22%3A%22public-key%22%2C%22respons
e%22%3A%7B%22clientDataJSON%22%3A%22eyJ0eXBlIjoid2ViYXV0aG4uZ2V0
IiwiY2hhbGxlbmdlIjoib1NxNlk0S1NzRDc1WmNOUzFKM20tMjJpZG9wOUsyeFFU
U2lQaG9GX1hGUSIsIm9yaWdpbiI6Imh0dHBzOi8vbG9naW4uZXhhbXBsZS5jb20i
fQ%22%2C%22authenticatorData%22%3A%22DGygg5w6VoNVeDP2GKJVZmXfKgi
JZHh9U4ULStTTvtwdAAAAAA%22%2C%22signature%22%3A%22MEUCIQD8mtBeXo
A-W1POuEZT_UWnpXerZz-JuzCTx3VAlo-tDAIgeid-0pDErnlqMvUUPw5boWpJ2z
iET8Y9NH8MzLGTt8k%22%2C%22userHandle%22%3A%228nbqw0ttHkw07bukxPB
gza7kZy-D1si11SCIWl38VMY%22%7D%2C%22authenticatorAttachment%22%3
A%22platform%22%2C%22clientExtensionResults%22%3A%7B%7D%7D
~~~

The value of the `webauthn_response` parameter, decoded, is shown below (with long lines folded per {{RFC8792}}):

~~~
{
  "id": "9UDr4rkPvXprc7IJzhsZYw3LrvnF9jPGaFVhrB2FrrU",
  "rawId": "9UDr4rkPvXprc7IJzhsZYw3LrvnF9jPGaFVhrB2FrrU",
  "type": "public-key",
  "response": {
    "clientDataJSON": "eyJ0eXBlIjoid2ViYXV0aG4uZ2V0IiwiY2hhbGxlbmdlI\
      joib1NxNlk0S1NzRDc1WmNOUzFKM20tMjJpZG9wOUsyeFFUU2lQaG9GX1hGUSI\
      sIm9yaWdpbiI6Imh0dHBzOi8vbG9naW4uZXhhbXBsZS5jb20ifQ",
    "authenticatorData": "DGygg5w6VoNVeDP2GKJVZmXfKgiJZHh9U4ULStTTvt\
      wdAAAAAA",
    "signature": "MEUCIQD8mtBeXoA-W1POuEZT_UWnpXerZz-JuzCTx3VAlo-tDA\
      Igeid-0pDErnlqMvUUPw5boWpJ2ziET8Y9NH8MzLGTt8k",
    "userHandle": "8nbqw0ttHkw07bukxPBgza7kZy-D1si11SCIWl38VMY"
  },
  "authenticatorAttachment": "platform",
  "clientExtensionResults": {}
}
~~~

# Authorization Server Processing {#as-processing}

On receiving an Authorization Challenge Request containing `webauthn_response`, the authorization server MUST:

1. Validate the `auth_session` as described in {{AUTHZ-CHALLENGE}}, and reject the request if the `auth_session` has no outstanding WebAuthn challenge.
2. Parse the `webauthn_response` value as a JSON object.
   If it cannot be parsed, or does not conform to the JSON-serialized type for the outstanding ceremony, reject the request with the `invalid_webauthn_response` error code ({{error-codes}}).
3. Verify the response as described in {{as-authn}} or {{as-registration}}, using the challenge associated with the `auth_session` as the expected challenge.
4. Invalidate the challenge, whether or not verification succeeded (see {{challenge-binding}}).

If verification succeeds, the authorization server continues the flow as defined in {{AUTHZ-CHALLENGE}}: it either issues an authorization code, or responds with a further challenge, which can include new WebAuthn options.

## Verifying an Authentication Response {#as-authn}

The authorization server MUST verify an authentication response by following the "Verifying an Authentication Assertion" procedure of {{WEBAUTHN}}, using the expected origins determined as described in {{origin-validation}}.

If the `auth_session` is already associated with a user (for example, because the client previously sent a `login_hint`), the authorization server MUST verify that the credential is registered to that user.
Otherwise, the authorization server identifies the user from the credential and its user handle, as described in {{WEBAUTHN}}, and associates the `auth_session` with that user.

If the credential identified by the response is not registered with the authorization server, the authorization server SHOULD respond with the `webauthn_credential_unknown` error code ({{error-codes}}).

The authorization server SHOULD record the authentication method in a manner that allows it to evaluate later authorization policy, such as `acr_values`.
For example, it could record the `amr` values {{RFC8176}} "hwk" or "swk", and "user" if user verification was performed.

## Verifying a Registration Response {#as-registration}

The authorization server MUST verify a registration response by following the "Registering a New Credential" procedure of {{WEBAUTHN}}, using the expected origins determined as described in {{origin-validation}}.

The authorization server MUST obtain the credential public key, the authenticator data, and the attestation statement from the `attestationObject` member.
The members `publicKey`, `publicKeyAlgorithm`, and `authenticatorData` of `RegistrationResponseJSON` duplicate information in the `attestationObject`.
Some platform WebAuthn APIs do not return these values directly, so the authorization server SHOULD accept a response in which they are absent, and MUST NOT rely on them unless it has verified that they match the `attestationObject`.

On success, the authorization server associates the new credential with the user account associated with the `auth_session`.

Successful registration demonstrates control of the new credential.
It does not by itself authenticate the user to a higher level of assurance than the authentication already associated with the `auth_session`.
The authorization server can request an authentication ceremony with the new credential before it issues an authorization code, if its policy requires it.

## Challenge Generation and Binding {#challenge-binding}

The authorization server MUST generate each WebAuthn challenge using a cryptographically secure random number generator, with at least 16 bytes of entropy as required by {{WEBAUTHN}}.

The authorization server MUST bind each challenge to the `auth_session` with which it was returned, and MUST reject a `webauthn_response` containing a challenge that was not issued to that `auth_session`.

Each `auth_session` has at most one outstanding WebAuthn challenge.
Issuing new WebAuthn options for an `auth_session` replaces any outstanding challenge.

A challenge MUST be accepted at most once.
The authorization server MUST reject a challenge that has expired.
The challenge lifetime SHOULD be close to the `timeout` value in the options.

## Origin Validation {#origin-validation}

The client data includes the origin of the caller of the platform WebAuthn API.
For a native client, its form depends on the platform.
For example, it can be an `https` origin for an application that the platform has associated with the RP ID, or a platform-specific value such as one identifying the application's signing key.

The authorization server MUST maintain, for each client that uses this extension, the set of origins that are acceptable for that client.
It MUST reject a response whose origin is not in the set for the client associated with the `auth_session`.
How this set is established is out of scope for this specification.

The authorization server MUST NOT accept an origin solely because the RP ID hash in the authenticator data matches its RP ID.

The origin does not always identify the client.
On some platforms, every application associated with an RP ID reports the same `https` origin, which can also be the origin of the authorization server's own website.
A privileged caller can report any origin.
Where the origin does not uniquely identify the client, origin validation cannot tell associated clients apart.
The authorization server MUST then rely on other means, such as client authentication, client attestation, and binding the `auth_session` to the client, to establish which client is using the `auth_session` (see {{sec-client-binding}}).

# First-Party and Third-Party Clients {#client-types}

This extension can be used by first-party clients, third-party clients, and platform clients.

Whether a caller can request a WebAuthn ceremony for a given RP ID is determined and enforced by the platform.
Neither this specification nor the authorization server can grant or override that decision.
The authorization server influences it only indirectly, through the platform association it publishes.
Platforms currently allow a native caller to request a ceremony for an RP ID if the caller is associated with the RP ID through platform association, or if the caller is a privileged caller.
Other mechanisms might be defined in the future.
A third-party client that the authorization server has not associated with its RP ID, and that is not a privileged caller, typically cannot perform the ceremony natively.

What the authorization server does control is whether it returns WebAuthn options to a client, and whether it accepts the resulting response.
The requirements in this section apply to those decisions.

## Requirements for All Clients

The authorization server MUST determine whether the client is a first-party client, a third-party client, or a platform client, as described in {{AUTHZ-CHALLENGE}}, and MUST apply its policy for that type of client when deciding whether to return WebAuthn options.

The authorization server SHOULD NOT return WebAuthn options to a client that it does not expect to be able to complete the ceremony for the RP ID.
In that case, the authorization server can use the `redirect_to_web` error defined in {{AUTHZ-CHALLENGE}}, so that the WebAuthn ceremony is performed in a web browser, on the authorization server's own origin.

The authorization server MAY limit which ceremonies (`get`, `create`, or both) it offers to a particular client, or to clients of a particular type.

## Additional Requirements for Third-Party Clients {#third-party-reqs}

When the client is a third-party client, the authorization server:

- MUST bind the `auth_session` to the client, for example using client authentication, client attestation, or DPoP {{RFC9449}} as described in {{AUTHZ-CHALLENGE}}, and MUST reject a `webauthn_response` presented by a different client;
- MUST NOT treat a successful WebAuthn ceremony as the user's consent to the client's authorization request.
  Authentication and consent are distinct, and the authorization server MUST obtain consent as required by {{AUTHZ-CHALLENGE}} and its own policy, for example by using `redirect_to_web`;
- SHOULD return authentication options without `allowCredentials`, so that the client does not learn the identifiers of the user's credentials (see {{privacy-third-party}});
- SHOULD include in the `user` object of registration options only values that the client already knows or is authorized to receive, such as the identifier the user entered in the client;
- SHOULD set `attestation` to `none`; and
- MUST NOT request WebAuthn extensions whose client outputs disclose secrets or user data to the client, such as `prf` or `largeBlob`, unless the client is authorized to receive that data.

A third-party client MUST NOT use any credential identifier, user handle, or other value obtained from a WebAuthn ceremony for any purpose other than completing the authorization flow.

## Additional Requirements for Platform Clients {#platform-client-reqs}

A platform client performs the authorization flow, including the WebAuthn ceremony, in a context the platform trusts.
It can do this for its own purposes, or on behalf of another application, which this document calls the requesting application.
This is similar to the way a trusted web browser performs WebAuthn ceremonies for the websites it displays.

A platform client is the OAuth client in the flow.
Whether it is a first-party or third-party client depends on the entity that operates it, relative to the authorization server.
A platform client that is not operated by the same entity as the authorization server is subject to the requirements for third-party clients in {{third-party-reqs}}.

In addition, when the client is a platform client:

- The authorization server SHOULD authenticate the platform client, for example using client attestation provided by the platform.
- The authorization server MUST validate the origin in the client data against the origins it accepts for the platform client ({{origin-validation}}).
  Because the platform client is a privileged caller, the origin is supplied by the platform, and the authorization server MUST NOT infer the identity of a requesting application from it.
- When the platform client acts on behalf of a requesting application, the authorization server issues the authorization code, and the resulting tokens, to the platform client.
  This specification does not define how a platform client identifies the requesting application to the authorization server.
- The platform client SHOULD show the user the RP ID, and the requesting application on whose behalf the ceremony is performed.

# Error Responses {#errors}

## Error Codes {#error-codes}

This specification defines the following error codes for use in error responses from the Authorization Challenge Endpoint, as described in {{AUTHZ-CHALLENGE}}.
Unless stated otherwise, the HTTP status code is 400 (Bad Request).

`invalid_webauthn_response`:
: The `webauthn_response` is malformed, does not correspond to the outstanding ceremony, or failed verification.
  Verification can fail for reasons such as a challenge mismatch, an unacceptable origin, an invalid signature, or user verification not performed when it was required.

`webauthn_credential_unknown`:
: The credential used in an authentication ceremony is not registered with the authorization server, for example because the user has deleted it from their account.

When responding with either error code, the authorization server MAY instead return new WebAuthn options so that the client can retry.
To do so, it uses an HTTP 403 (Forbidden) status code and includes a new `auth_session` (or the existing one) and a new `webauthn_get_options` or `webauthn_create_options` member, as described in {{options-response}}.

# Authorization Server Metadata {#as-metadata}

This specification defines the following authorization server metadata parameter {{RFC8414}}:

"authorization_challenge_webauthn_supported":
: OPTIONAL.
  A JSON array containing the WebAuthn ceremonies that the authorization server supports at its Authorization Challenge Endpoint.
  The array can contain the values `get` and `create`.
  If this parameter is omitted, the client cannot assume that the authorization server supports this extension.

# Security Considerations {#security}

The security considerations of {{AUTHZ-CHALLENGE}} and {{WEBAUTHN}} apply to this specification.

## Phishing Resistance

{{AUTHZ-CHALLENGE}} notes that collecting credentials in a client increases phishing risk, because the user cannot rely on the authorization server's domain to recognize a legitimate sign-in prompt.
WebAuthn mitigates this risk for this authentication method.
The credential is cryptographically scoped to the RP ID, and the client data identifies the calling origin.
The client never handles a reusable secret: each assertion is bound to a single challenge, which is bound to a single `auth_session`.
On most platforms, the WebAuthn user interface is rendered by the platform rather than the client, and shows the RP ID, which gives the user an indication of the account being used that the client does not control.

These properties make WebAuthn better suited than shared-secret methods, such as passwords and one-time codes, for use with third-party clients.
They do not remove the risks described in the rest of this section.

## Platform Association {#sec-platform-association}

Major native platforms only allow an application to request WebAuthn ceremonies for an RP ID if the Relying Party has associated that application with its domain through platform association.
Platform association is therefore the main control over which clients can use this extension natively.

Platform association is not scoped to this extension, to a client identifier, or to particular scopes.
An associated application can request assertions for the RP ID at any time, for any purpose, including flows that do not involve the authorization server.
It can also prompt the user with a WebAuthn ceremony that the user does not expect.
Removing an association can take effect only after platform caches are refreshed.

An authorization server SHOULD associate an application with its RP ID only if it trusts that application with the user's credentials to the same degree as its own first-party clients, whether the application is first-party or third-party.
An authorization server that wants to offer WebAuthn to a third-party client without this level of trust SHOULD use `redirect_to_web` instead, so that the ceremony takes place on its own origin.

Not every environment enforces platform association.
For example, a desktop application that communicates directly with a roaming authenticator can assert any RP ID and report any origin.
Privileged callers can also request ceremonies for any RP ID and report any origin.
Origin validation ({{origin-validation}}), and the client authentication and attestation measures in {{AUTHZ-CHALLENGE}}, remain necessary.

## Third-Party Clients {#sec-third-party}

### Client Impersonation and Session Binding {#sec-client-binding}

An associated client, or a privileged caller, can obtain an assertion and submit it in an `auth_session` that it started under another client's identifier.
For example, it might use the identifier of a first-party client with broader privileges.
Where the origin identifies the calling application, origin validation ({{origin-validation}}) detects this.
Where it does not, for example because all associated applications report the same `https` origin, the authorization server can only detect it by authenticating the client and binding the `auth_session` to it, as required by {{third-party-reqs}}.
Public clients without client attestation offer no such assurance.
Authorization servers SHOULD NOT return WebAuthn options to third-party public clients that they cannot authenticate or attest.

### Consent

With a third-party client, the user authenticates to the authorization server in a user interface controlled by the third party.
A successful ceremony shows that the user controls the credential.
It does not show that the user understands which client is requesting access, or what access is requested.
For this reason, {{third-party-reqs}} prohibits treating the ceremony as consent.

### Forwarding and Relay

An attacker might try to obtain WebAuthn options from the authorization server and forward them to a victim, so that the victim's assertion completes the attacker's `auth_session`.
WebAuthn resists this attack.
The assertion is scoped to the RP ID, and the client data includes the origin of the application that requested it.
An application that is neither associated nor privileged cannot request an assertion for the RP ID.
Cross-device ceremonies, such as hybrid transport, require physical proximity between the devices.
This is the WebAuthn equivalent of the origin and audience binding used to prevent forwarding in {{OPENID4VCI}}.

The protection depends on the platform enforcing platform association.
An associated or privileged application controlled by an attacker can relay options to a user of that application, so the considerations in {{sec-platform-association}} apply.

### Platform Clients {#sec-platform-clients}

A platform client is trusted by the platform, but not necessarily by the authorization server.
The authorization server relies on the platform to enforce platform association for other applications, and to report the origin faithfully.
Whether it also trusts a particular platform client is a matter of authorization server policy, informed by client authentication and attestation.

A user who approves a WebAuthn prompt raised by a platform client on behalf of a requesting application might not understand which application will receive the resulting authorization.
The consent requirements in {{third-party-reqs}} apply to platform clients that are not first-party clients, and the platform client SHOULD identify the requesting application to the user, as described in {{platform-client-reqs}}.

A platform client that acts on behalf of requesting applications can be a confused deputy.
A malicious requesting application could induce it to complete a flow, and then obtain the resulting authorization.
The authorization server cannot observe the relationship between the platform client and the requesting application, so the platform client is responsible for authenticating requesting applications and deciding which flows it performs for them.

### Extensions

Some WebAuthn extensions return data to the client, such as secrets derived by the authenticator (`prf`) or data stored with the credential (`largeBlob`).
With a third-party client, that data would be disclosed to the third party.
{{third-party-reqs}} restricts the use of such extensions.

## Challenge Replay and Session Binding

Binding the challenge to the `auth_session`, accepting it at most once, and enforcing its lifetime ({{challenge-binding}}) prevents a WebAuthn response from being replayed or used to complete a different authorization flow.

A WebAuthn assertion is not bound to the client's DPoP key {{RFC9449}}.
However, when the `auth_session` is bound to a DPoP key as described in {{AUTHZ-CHALLENGE}}, the challenge is bound to that key through the `auth_session`.
Authorization servers SHOULD bind the `auth_session` to the client in this way.

## Registration and Account Takeover

An attacker who gains access to an `auth_session` by compromising a weaker authentication method could register their own credential to keep access to the account.
Authorization servers SHOULD require recent authentication at an appropriate assurance level before returning registration options for an existing account, and SHOULD notify the user through an independent channel when a credential is added.

When a third-party client performs a registration ceremony, the resulting credential grants access to the user's account at the authorization server, not only to that client.
Authorization servers SHOULD record which client registered each credential, and SHOULD let the user review and remove credentials independently of any client.

## Downgrade

The `webauthn_options_request` parameter expresses the client's preference.
The authorization server, not the client, determines which authentication methods satisfy its policy.
A client cannot cause the authorization server to accept a weaker method by omitting this parameter, or by declining a WebAuthn ceremony.

# Privacy Considerations {#privacy}

## User and Credential Enumeration

When the authorization server returns `allowCredentials` in response to a request that identifies a user, the response can reveal whether an account exists and how many credentials are registered to it.
Authorization servers SHOULD prefer discoverable credential flows, which do not require `allowCredentials`.
When they do return options in response to an identifier, they SHOULD follow the username enumeration guidance in {{WEBAUTHN}}, for example by returning plausible options for identifiers that do not exist.

## Third-Party Clients {#privacy-third-party}

With a first-party client, the values exchanged during a WebAuthn ceremony are disclosed only to the entity that operates the authorization server.
With a third-party client, they are also disclosed to the third party.
This includes a platform client operated by another entity, and potentially the requesting application on whose behalf it acts.

Stable identifiers:
: The credential identifier and user handle are the same for every client that the user uses with the authorization server, and do not change over the life of the credential.
  A third-party client that sees them can use them to recognize the user across sessions, and several third parties could use them to correlate the user.
  This defeats measures such as pairwise subject identifiers that the authorization server might otherwise use to prevent correlation.
  Authorization servers that rely on such measures SHOULD consider whether to offer native WebAuthn to third-party clients, or to use `redirect_to_web` instead.

Credential inventory:
: The `allowCredentials` and `excludeCredentials` members list the identifiers of credentials registered to the user's account, and reveal how many credentials the user has and which transports they support.
  {{third-party-reqs}} recommends omitting `allowCredentials` for third-party clients.
  Authorization servers SHOULD weigh the privacy cost of `excludeCredentials` against the usability cost of duplicate registrations.

Account information:
: The `user` object in registration options can contain the user's account name and display name, which the platform shows to the user.
  {{third-party-reqs}} recommends limiting these to values the client already knows or is authorized to receive.

Authenticator information:
: Attestation statements, the AAGUID in the authenticator data, the authenticator attachment, transports, and extension outputs can reveal information about the user's devices and credential manager.

# IANA Considerations {#iana}

## OAuth Parameters Registration

IANA is requested to register the following values in the "OAuth Parameters" registry of {{IANA.oauth-parameters}} established by {{RFC6749}}.

Editor's Note: {{AUTHZ-CHALLENGE}} does not currently register parameter usage locations for its endpoint.
The usage locations below assume that it will.

**Parameter name**: `webauthn_options_request`<br>
**Parameter usage location**: authorization challenge request<br>
**Change controller**: IETF<br>
**Specification document(s)**: {{options-request}} of this document

**Parameter name**: `webauthn_response`<br>
**Parameter usage location**: authorization challenge request<br>
**Change controller**: IETF<br>
**Specification document(s)**: {{webauthn-response}} of this document

**Parameter name**: `webauthn_get_options`<br>
**Parameter usage location**: authorization challenge response, token response<br>
**Change controller**: IETF<br>
**Specification document(s)**: {{options-response}} of this document

**Parameter name**: `webauthn_create_options`<br>
**Parameter usage location**: authorization challenge response<br>
**Change controller**: IETF<br>
**Specification document(s)**: {{options-response}} of this document

## OAuth Extensions Error Registration

IANA is requested to register the following values in the "OAuth Extensions Error Registry" of {{IANA.oauth-parameters}} established by {{RFC6749}}.

**Error name**: `invalid_webauthn_response`<br>
**Error usage location**: authorization challenge response<br>
**Related protocol extension**: OAuth Authorization Challenge Endpoint WebAuthn Challenge<br>
**Change controller**: IETF<br>
**Specification document(s)**: {{error-codes}} of this document

**Error name**: `webauthn_credential_unknown`<br>
**Error usage location**: authorization challenge response<br>
**Related protocol extension**: OAuth Authorization Challenge Endpoint WebAuthn Challenge<br>
**Change controller**: IETF<br>
**Specification document(s)**: {{error-codes}} of this document

## OAuth Authorization Server Metadata Registration

IANA is requested to register the following value in the "OAuth Authorization Server Metadata" registry of {{IANA.oauth-parameters}} established by {{RFC8414}}.

**Metadata name**: `authorization_challenge_webauthn_supported`<br>
**Metadata description**: JSON array of WebAuthn ceremonies supported at the Authorization Challenge Endpoint<br>
**Change controller**: IETF<br>
**Specification document(s)**: {{as-metadata}} of this document


--- back

# Example Flows

This section is non-normative.
Common HTTP headers and some parameters are omitted for brevity.

## Passkey Autofill (No Identifier)

1. When the sign-in screen loads, the client sends an Authorization Challenge Request with `webauthn_options_request=get` and no user identifier.
2. The authorization server returns `insufficient_authorization` with an `auth_session` and `webauthn_get_options` whose `allowCredentials` is empty.
3. The client starts a conditional (autofill) authentication ceremony.
   The user selects a passkey from the platform's autofill suggestions and completes user verification.
4. The client sends the `auth_session` and `webauthn_response`.
5. The authorization server verifies the assertion, identifies the user from the credential, and returns an authorization code.

~~~ http-message
POST /authorize-challenge HTTP/1.1
Host: server.example.com
Content-Type: application/x-www-form-urlencoded

client_id=bb16c14c73415
&response_type=code
&scope=profile
&webauthn_options_request=get
~~~

The authorization server responds with the options shown in {{options-response}}, and the client completes the ceremony and submits the response as shown in {{webauthn-response}}.
The authorization server then responds:

~~~ http-message
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "authorization_code": "uY29tL2F1dGhlbnRpY"
}
~~~

If the user instead types a username into the sign-in field, the client aborts the conditional request and sends the `login_hint` with the same `auth_session`.

## Username First

1. The client collects the username and sends an Authorization Challenge Request with `login_hint`.
2. The authorization server finds that the account has registered WebAuthn credentials and, by its own policy, returns `insufficient_authorization` with `webauthn_get_options`.
   Because the client did not send `webauthn_options_request`, the authorization server relies on its knowledge that the client supports this extension.
3. The client performs a modal authentication ceremony and submits the response.
4. The authorization server verifies that the credential belongs to the identified user and returns an authorization code.

## Passkey Upgrade after One-Time Code

1. The user signs in with a one-time code sent by email, using AS-defined challenge parameters.
2. Having authenticated the user, the authorization server returns `insufficient_authorization` with `webauthn_create_options`, offering the user the chance to create a passkey.
   It also includes an AS-defined member that allows the client to skip this step.
3. The user accepts.
   The client performs a registration ceremony and submits the response.
4. The authorization server verifies and stores the credential and returns an authorization code.

~~~ http-message
HTTP/1.1 403 Forbidden
Content-Type: application/json
Cache-Control: no-store

{
  "error": "insufficient_authorization",
  "auth_session": "a4f1c2e9d07b3e8846d1b",
  "webauthn_create_options": {
    "rp": {
      "id": "login.example.com",
      "name": "Example"
    },
    "user": {
      "id": "8nbqw0ttHkw07bukxPBgza7kZy-D1si11SCIWl38VMY",
      "name": "alice@example.com",
      "displayName": "Alice"
    },
    "challenge": "thcGnOt_Hm1xq_Ue-QJZBofhkBikksEgUzwEekEiCXc",
    "pubKeyCredParams": [
      { "type": "public-key", "alg": -7 },
      { "type": "public-key", "alg": -257 }
    ],
    "timeout": 300000,
    "excludeCredentials": [],
    "authenticatorSelection": {
      "residentKey": "required",
      "userVerification": "required"
    },
    "attestation": "none",
    "extensions": {
      "credProps": true
    }
  }
}
~~~

The client sends the `auth_session` and the registration response, serialized as described in {{webauthn-response}}.
The decoded `webauthn_response` value is shown below (with long lines folded per {{RFC8792}}):

~~~
{
  "id": "9UDr4rkPvXprc7IJzhsZYw3LrvnF9jPGaFVhrB2FrrU",
  "rawId": "9UDr4rkPvXprc7IJzhsZYw3LrvnF9jPGaFVhrB2FrrU",
  "type": "public-key",
  "response": {
    "clientDataJSON": "eyJ0eXBlIjoid2ViYXV0aG4uY3JlYXRlIiwiY2hhbGxlb\
      mdlIjoidGhjR25PdF9IbTF4cV9VZS1RSlpCb2Zoa0Jpa2tzRWdVendFZWtFaUN\
      YYyIsIm9yaWdpbiI6Imh0dHBzOi8vbG9naW4uZXhhbXBsZS5jb20ifQ",
    "authenticatorData": "DGygg5w6VoNVeDP2GKJVZmXfKgiJZHh9U4ULStTTvt\
      xdAAAAAOqbjWZNAR0hPOS2tIy1ddQAIPVA6-K5D716a3OyCc4bGWMNy675xfYz\
      xmhVYawdha61pQECAyYgASFYIK-gg4d83SCknOBNTGu-2ULgCOszR1Bj3nnl_1\
      4jEHcKIlggTVwfFQB10i_D4FiDerzfVz3aUH0Kv7lSzfZHU989Oq8",
    "transports": [
      "hybrid",
      "internal"
    ],
    "publicKey": "MFkwEwYHKoZIzj0CAQYIKoZIzj0DAQcDQgAEr6CDh3zdIKSc4E\
      1Ma77ZQuAI6zNHUGPeeeX_XiMQdwpNXB8VAHXSL8PgWIN6vN9XPdpQfQq_uVLN\
      9kdT3z06rw",
    "publicKeyAlgorithm": -7,
    "attestationObject": "o2NmbXRkbm9uZWdhdHRTdG10oGhhdXRoRGF0YVikDG\
      ygg5w6VoNVeDP2GKJVZmXfKgiJZHh9U4ULStTTvtxdAAAAAOqbjWZNAR0hPOS2\
      tIy1ddQAIPVA6-K5D716a3OyCc4bGWMNy675xfYzxmhVYawdha61pQECAyYgAS\
      FYIK-gg4d83SCknOBNTGu-2ULgCOszR1Bj3nnl_14jEHcKIlggTVwfFQB10i_D\
      4FiDerzfVz3aUH0Kv7lSzfZHU989Oq8"
  },
  "authenticatorAttachment": "platform",
  "clientExtensionResults": {
    "credProps": {
      "rk": true
    }
  }
}
~~~

## Step-Up Authentication

1. A resource server responds to the client with an `insufficient_user_authentication` error {{RFC9470}} that requests an `acr_values` value the authorization server maps to phishing-resistant authentication.
2. The client sends an Authorization Challenge Request with the `auth_session` from its earlier sign-in and the requested `acr_values`.
3. The authorization server returns `insufficient_authorization` with `webauthn_get_options`.
   The `allowCredentials` member lists the user's credentials and `userVerification` is `required`.
4. The client performs the ceremony and submits the response.
5. The authorization server verifies the assertion and the UV flag, and returns an authorization code.
   The resulting access token reflects the requested `acr`.

## Re-authentication on Refresh

1. The client sends a refresh token request to the token endpoint.
2. Its policy requires the authorization server to re-authenticate the user.
   It returns `insufficient_authorization` with an `auth_session` and `webauthn_get_options`.
3. The client performs the ceremony and submits the response, with the `auth_session`, to the Authorization Challenge Endpoint.
4. The authorization server returns an authorization code, which the client exchanges for new tokens.

## Third-Party Client

In this example, the authorization server has associated a third-party application with its RP ID, and authenticates the application using client attestation.

1. The client sends an Authorization Challenge Request with its client attestation, a DPoP proof, and `webauthn_options_request=get`.
2. The authorization server identifies the client as a third-party client, verifies the attestation, and binds a new `auth_session` to the client and its DPoP key.
   It returns `insufficient_authorization` with `webauthn_get_options` that has no `allowCredentials` member.
3. The client performs the ceremony.
   The user sees the platform's user interface, which shows the authorization server's RP ID.
4. The client submits the response with the `auth_session` and a DPoP proof.
5. The authorization server verifies the assertion, the origin, and the binding of the `auth_session` to the client.
   The user has not yet consented to the client's request, so the authorization server returns a `redirect_to_web` error with a `request_uri`.
6. The client opens the browser.
   The authorization server recognizes the user from the `auth_session`, so it does not prompt for authentication again, and asks the user to approve the client's request.
7. The authorization server redirects back to the client with an authorization code, which the client exchanges for tokens.

## Platform Client Acting for an Application

In this example, a platform client performs the sign-in on behalf of a requesting application, in a context the platform trusts.

1. The platform client sends an Authorization Challenge Request with client attestation provided by the platform, and `webauthn_options_request=get`.
2. The authorization server authenticates the platform client and applies its policy for platform clients.
   It returns `insufficient_authorization` with `webauthn_get_options`.
3. The platform shows the user a WebAuthn prompt that identifies the RP ID and the requesting application.
   The user approves it.
4. The platform client submits the response.
5. The authorization server verifies the assertion, including the origin it accepts for the platform client.
   It obtains the user's consent according to its policy, and issues an authorization code to the platform client.

# Platform API Mapping {#platform-mapping}

This section is non-normative.
Platform APIs change over time; consult the platform documentation.

Web browsers:
: The client can convert the options using `PublicKeyCredential.parseRequestOptionsFromJSON()` or `PublicKeyCredential.parseCreationOptionsFromJSON()`, call `navigator.credentials.get()` or `navigator.credentials.create()`, and serialize the result using `PublicKeyCredential.toJSON()`.
  Note that {{AUTHZ-CHALLENGE}} does not recommend its use by browser-based applications.

Android:
: Credential Manager {{ANDROID-CREDMAN}} accepts the options as a JSON string (for example, in `GetPublicKeyCredentialOption` and `CreatePublicKeyCredentialRequest`) and returns the response as a JSON string, which the client can send as the `webauthn_response` value without modification.

Apple platforms:
: The AuthenticationServices framework {{APPLE-PASSKEYS}} takes the RP ID, challenge, and other options as typed values, and returns the client data, authenticator data, signature, user handle, credential ID, and attestation object as raw bytes.
  The client constructs `AuthenticationResponseJSON` or `RegistrationResponseJSON` by base64url-encoding these values.
  As described in {{as-registration}}, redundant registration members that the platform does not return can be omitted.

# Open Issues

This section is to be removed before publication.

- Should this extension define a client-to-AS signal for WebAuthn client errors (for example, user cancellation or no credentials available), so that the authorization server can offer an alternative immediately?
- Should the client be able to signal support for this extension explicitly, rather than the authorization server relying on configuration?
- Should a client metadata parameter be defined for the set of acceptable origins ({{origin-validation}}), or should this stay out of scope?
- Error-code naming and the parameter usage locations depend on how {{AUTHZ-CHALLENGE}} handles extension registrations (see oauth-wg/oauth-first-party-apps issue #171).
- Should a WebAuthn Signal API equivalent for `signalAllAcceptedCredentials` and `signalCurrentUserDetails` be conveyed in the authorization code response?
- If {{AUTHZ-CHALLENGE}} adopts an interaction-type model similar to `interaction_types_supported` and `interaction_type_required` in {{OPENID4VCI}}, should this extension define interaction types for the `get` and `create` ceremonies, replacing `webauthn_options_request`?
- How will {{AUTHZ-CHALLENGE}} classify clients as first-party or third-party, and what does it require for consent with third-party clients?
  {{client-types}} assumes that the authorization server can make this determination.
- With third-party clients, a standard way to register the acceptable origins for a client becomes more valuable.
  Should a client metadata parameter be defined?
- Should the authorization server metadata, or the response, indicate whether native WebAuthn is available to third-party clients?
- Should a platform client be able to identify the requesting application to the authorization server?
  Possible approaches include a value carried in the client data, similar to `topOrigin` in {{WEBAUTHN}}, or an actor-style request parameter.* Platform association cannot be scoped to particular uses.
  Should this document recommend that third-party clients be associated with a separate RP ID, at the cost of requiring separate credentials?

# Document History

-00

- Initial version, derived from oauth-wg/oauth-first-party-apps pull request #93 and restructured as an extension to {{AUTHZ-CHALLENGE}}.
- Support for first-party, third-party, and platform clients, with security and privacy considerations for each.

# Acknowledgments
{:numbered="false"}

This document is based on work done in the context of {{AUTHZ-CHALLENGE}}.
