# Sign in to a FHIR server with SMART

Most EHRs let a system sign in to their FHIR server with **SMART Backend Services**: no person signs in, and no password is exchanged. Integration Soup signs a short message with its private key. The EHR checks it with the public key that you gave its owner, and answers with an access token that is good for a few minutes.

You set this up once for each FHIR server.

## Set it up

1. In the [FHIR Sender](../sender-activities/fhir-sender.md), fill in the **FHIR Address**, and set **Sign-In** to **SMART (signed key)**.
2. Next to **Public Key**, choose **Show**. Integration Soup offers its public key in three ways. Give the owner of the FHIR server the one that they ask for:

    | They ask for | Give them |
    | --- | --- |
    | A JWK Set URL, or a JWKS address | The address under **Published At**. The EHR has to be able to reach it. |
    | A JWK Set, or a JWKS file | What **Copy Key Set** copies |
    | A certificate or a public key file | The file that **Download Certificate** saves, `IntegrationSoupPublicKey.pem` |

3. They register your integration, choose what it may do, and give you a **client ID**. Enter it as **Client ID**.
4. Press **Test**. Integration Soup signs in and reads what the server says about itself. The test changes nothing on the server.

You don't have to look for the address of the sign-in server. The FHIR server names it, and Integration Soup asks for it. If yours does not name it, enter it as **Token Endpoint**, among the details of the activity.

!!! note
    What you give away is the public key. It is no secret. The private key stays on your server, and no page shows it.

## What the integration may do

In SMART, permissions are called scopes. Integration Soup asks for the ones that the activity needs, and the field **Scope** shows them in gray. For an activity that creates patients that is `system/Patient.write`, or `system/Patient.c` if the server supports the shorter names of SMART version 2.

Enter a **Scope** of your own only if the owner of the server asks for a different one.

## The key

- Integration Soup makes the key the first time that it is needed. It is an RSA key of 3072 bits, one for the server and all of its integrations.
- The key does not change by itself.
- The private key is encrypted on the server. It is not part of a recovery package for certificates. If you move Integration Soup to a new computer, a new key is made there, and you give its public key to the owners of the FHIR servers.
- To use a key of your own, install a certificate with its private key on the **Certificates** page, and choose it as **Signing Key** in the activity. It has to be an RSA key of at least 2048 bits, or an ECDSA key.

Some EHRs ask for more. These fields are among the details of the activity:

| Field | Use it when |
| --- | --- |
| **Key Name (kid)** | The EHR gave the key a name of its own. |
| **Key Set Address (jku)** | The EHR asks for the address of the published key at each sign-in. |

## Other ways to sign in

| Sign-In | What it is |
| --- | --- |
| **None** | For a server inside your network that needs no sign-in |
| **Client secret (OAuth 2.0)** | The EHR gives you a client ID and a client secret. Keep the secret in a [global variable](../reference/global-variables.md), and choose the variable here. |
| **User name and password** | Basic authentication |

Each of them can be combined with a client certificate, for servers that ask for mutual TLS.

An access token is used again until shortly before it expires, for all messages of an integration. If a server refuses a token before that, Integration Soup gets a new one and tries once more.

## When the sign-in fails

The error says what the sign-in server answered, and what it usually means.

| The error says | What to look at |
| --- | --- |
| The sign-in server does not know this client ID, or not the public key that goes with it. | Is the client ID right? Did the owner of the FHIR server register the public key of this server? Some EHRs take hours to pass a new key on to all of their servers. Is the clock of your server right? |
| The sign-in server does not give this client the scope 'system/Patient.write'. | Ask the owner of the FHIR server to allow that scope, or enter the one that they allowed. |
| The FHIR server does not say where to sign in. | Ask for the address of the sign-in server, and enter it as **Token Endpoint**. |

## An HTTP Sender with a signed key

An [HTTP Sender](../sender-activities/http-sender.md) can sign in with the key as well, for an API that is not a FHIR server. Set its authentication to OAuth 2.0, and **Client Authentication** to **Signed key**. Enter the token endpoint and the scope yourself.

## Let others sign in to your FHIR Receiver

A [FHIR Receiver](../receiver-activities/fhir-receiver.md) can ask its callers for an access token. See **Who May Call** there.

## See also

- [FHIR in Integration Soup](index.md)
- [FHIR Sender](../sender-activities/fhir-sender.md)
- [Global variables](../reference/global-variables.md)
