---
title: PingFederate
weight: 65
description: Protect MCP servers, HTTP routes, and the agentgateway UI with PingFederate as the identity provider.
---

[PingFederate](https://docs.pingidentity.com/pingfederate/) is the federation and OAuth authorization server from Ping Identity. You can use it as the authorization server for your MCP servers without a `provider` setting. PingFederate serves the OAuth metadata and supports the resource indicators that the [MCP authorization specification](https://modelcontextprotocol.io/specification/draft/basic/authorization) relies on.

In this guide, you register a public client for MCP clients in PingFederate and protect a sample MCP server with that client. Then, you verify that agentgateway rejects unauthenticated requests and sends MCP clients to PingFederate to sign in.

After the MCP steps, you can also [protect HTTP routes with PingFederate tokens](#jwt), [sign in browser users](#oidc), and [secure the agentgateway UI](#ui).

You can use the same setup for other identity providers that have no native provider in agentgateway and do not let MCP clients register themselves. The identity provider must meet the following requirements.

- Serve OAuth or OpenID Connect discovery metadata.
- Accept the `resource` parameter.
- Issue JSON Web Token (JWT) access tokens.
- Allow redirect URIs with a wildcard port.

## How agentgateway works with PingFederate {#why}

MCP clients start without a client ID. They expect to get one from the authorization server through Dynamic Client Registration (DCR, [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591.html)). DCR is an optional feature in PingFederate. When DCR is off, PingFederate still lists a `registration_endpoint` in its metadata. MCP clients send their registration request to that endpoint, PingFederate returns `404`, and the client stops.

When you set `clientId`, agentgateway handles registration for PingFederate as follows.

- **Registration.** Agentgateway answers registration requests itself and returns the client that you pre-register in PingFederate. PingFederate receives no registration request.
- **Discovery.** Agentgateway presents itself as the authorization server in the metadata that MCP clients discover, and points `registration_endpoint` at the gateway.
- **Sign-in and tokens.** The `authorization_endpoint` and `token_endpoint` in that metadata remain PingFederate's. Users sign in at PingFederate, and PingFederate issues the tokens that agentgateway validates.

PingFederate needs two settings for this flow, which you configure in [Step 2](#register) and [Step 3](#resource).

- **Redirect URIs with a port wildcard.** MCP clients listen for the OAuth callback on a local port, and some clients choose that port at run time.
- **The MCP server URL as a resource URI.** MCP clients send the MCP server URL in the `resource` parameter ([RFC 8707](https://www.rfc-editor.org/rfc/rfc8707.html)). PingFederate rejects the request with `invalid_target` unless an access token manager lists that URL.

For the underlying `mcpAuthentication` fields, see [MCP authentication]({{< link-hextra path="/documentation/configuration/security/authentication/mcp-authn" >}}).

## Before you begin {#before-you-begin}

1. [Install the agentgateway binary]({{< link-hextra path="/documentation/setup/install/binary/" >}}), version 1.8.0 or later. When no `provider` is set, earlier versions send MCP clients to PingFederate's registration endpoint, and registration fails.
2. Install [Node.js](https://nodejs.org/) so that `npx` can run the sample MCP server.
3. Install [jq](https://jqlang.org/) to read values out of PingFederate's API responses.
4. Have a PingFederate environment with the following setup. This guide was tested with PingFederate 12.3.
   - An administrator account that can call the PingFederate administrative API.
   - An authentication flow that signs users in for OAuth clients, such as an HTML Form Adapter with an IdP adapter grant mapping.
   - A JWT access token manager that is mapped to that flow. Agentgateway validates JWT access tokens locally, so reference tokens do not work. The token manager must sign with PingFederate's centralized signing key, which you check in [Step 1](#token-manager).
   - The `openid` and `profile` scopes defined in PingFederate. PingFederate rejects a request for a scope that it does not define with `invalid_scope`.

The examples use `https://pingfederate.example.com:9031` for the PingFederate runtime and `https://pingfederate.example.com:9999` for the administrative API. Replace these values with your PingFederate URLs throughout.

## Step 1: Collect the token settings {#token-manager}

Agentgateway validates the issuer, audience, and signature of each access token. Look up the values that your access token manager puts in its tokens.

1. Set the administrative API URL and your administrator credentials.

   ```sh
   export PF_ADMIN_API=https://pingfederate.example.com:9999/pf-admin-api/v1
   export PF_ADMIN_AUTH='administrator:<YOUR_PASSWORD>'
   ```

2. List the access token managers, and save the ID of the JWT access token manager that you want MCP clients to use.

   ```sh
   curl -s -u "${PF_ADMIN_AUTH}" -H 'X-XSRF-Header: PingFederate' \
     "${PF_ADMIN_API}/oauth/accessTokenManagers" \
     | jq -r '.items[] | "\(.id)\t\(.pluginDescriptorRef.id)"'

   export PF_ATM_ID='<YOUR_TOKEN_MANAGER_ID>'
   ```

   JWT access token managers have a plug-in ID that ends in `JwtBearerAccessTokenManagementPlugin`.

3. Read the issuer, audience, and signing settings of that token manager.

   ```sh
   curl -s -u "${PF_ADMIN_AUTH}" -H 'X-XSRF-Header: PingFederate' \
     "${PF_ADMIN_API}/oauth/accessTokenManagers/${PF_ATM_ID}" \
     | jq '[.configuration.fields[] | select(.name == "Issuer Claim Value" or .name == "Audience Claim Value" or .name == "Use Centralized Signing Key")] | map({(.name): .value}) | add'
   ```

   Example output:

   ```json
   {
     "Use Centralized Signing Key": "true",
     "Issuer Claim Value": "https://pingfederate.example.com:9031",
     "Audience Claim Value": "mcp-gateway"
   }
   ```

   The following table describes how agentgateway uses each value.

   | Setting | Description |
   | ------- | ----------- |
   | `Issuer Claim Value` | The `iss` claim of the access token. It must be set, and it must equal the `issuer` that you configure in agentgateway. Use the PingFederate base URL, which is also the `issuer` in PingFederate's metadata. |
   | `Audience Claim Value` | The `aud` claim of the access token. You list this value under `audiences` in agentgateway. |
   | `Use Centralized Signing Key` | Must be `true` for this guide. PingFederate then publishes the signing keys at `/pf/JWKS` on the runtime port, and you set this URL as `jwks.url` in agentgateway. |

## Step 2: Create a public client {#register}

Create the client that agentgateway returns to MCP clients. MCP clients are public clients that use Proof Key for Code Exchange (PKCE), because they cannot keep a client secret.

1. Create the client. In the PingFederate administrative console, you find the same settings under **Applications > OAuth > Clients**.

   ```sh
   curl -s -u "${PF_ADMIN_AUTH}" -H 'X-XSRF-Header: PingFederate' \
     -H 'Content-Type: application/json' -X POST "${PF_ADMIN_API}/oauth/clients" -d "{
       \"clientId\": \"agentgateway-mcp\",
       \"name\": \"agentgateway MCP clients\",
       \"enabled\": true,
       \"clientAuth\": {\"type\": \"NONE\"},
       \"requireProofKeyForCodeExchange\": true,
       \"grantTypes\": [\"AUTHORIZATION_CODE\", \"REFRESH_TOKEN\"],
       \"redirectUris\": [
         \"http://localhost:*/callback\",
         \"http://127.0.0.1:*/callback\",
         \"http://localhost:*/oauth/callback\",
         \"http://127.0.0.1:*/oauth/callback\",
         \"http://localhost:*/oauth/callback/debug\",
         \"http://127.0.0.1:*/oauth/callback/debug\"
       ],
       \"defaultAccessTokenManagerRef\": {\"id\": \"${PF_ATM_ID}\"},
       \"bypassApprovalPage\": true
     }" | jq '{clientId, redirectUris}'
   ```

   Example output:

   ```json
   {
     "clientId": "agentgateway-mcp",
     "redirectUris": [
       "http://localhost:*/callback",
       "http://127.0.0.1:*/callback",
       "http://localhost:*/oauth/callback",
       "http://127.0.0.1:*/oauth/callback",
       "http://localhost:*/oauth/callback/debug",
       "http://127.0.0.1:*/oauth/callback/debug"
     ]
   }
   ```

   If `clientId` prints as `null`, the client was not created. Re-run the request without the `| jq` filter to see the validation error that PingFederate returned.

   The following table describes the settings that matter for MCP.

   | Setting | Description |
   | ------- | ----------- |
   | `clientAuth` | Must be `NONE`. MCP clients cannot keep a client secret, so they do not authenticate at the token endpoint. PKCE ties the authorization code to the client that requested it. |
   | `requireProofKeyForCodeExchange` | Requires PKCE on every authorization request. |
   | `grantTypes` | MCP clients use `AUTHORIZATION_CODE`. `REFRESH_TOKEN` lets them renew the access token without another sign-in. |
   | `redirectUris` | The callback URLs that MCP clients can use. The `*` in the port position accepts any port. MCP Inspector uses `/oauth/callback` and `/oauth/callback/debug`. Claude Code uses `/callback` on a port that it picks at run time. All MCP clients share this one client, so this list controls which clients can sign in. Use the port wildcard on loopback addresses only. For a web-hosted MCP client, add its exact callback URL. |
   | `defaultAccessTokenManagerRef` | The JWT access token manager from [Step 1](#token-manager). |
   | `bypassApprovalPage` | Skips PingFederate's Request for Approval page. Set it to `false` if you want users to approve each client. |

## Step 3: Allow the MCP server URL as a resource {#resource}

Add the URL of your MCP server to the resource URIs of the access token manager. The value must equal the `resourceMetadata.resource` that you configure in agentgateway in [Step 4](#configure).

1. Add the resource URI. In the PingFederate administrative console, you find this setting under **Applications > OAuth > Access Token Management**, on the **Resource URIs** tab of the access token manager.

   ```sh
   export MCP_RESOURCE=http://localhost:3000/mcp

   curl -s -u "${PF_ADMIN_AUTH}" -H 'X-XSRF-Header: PingFederate' \
     "${PF_ADMIN_API}/oauth/accessTokenManagers/${PF_ATM_ID}" \
     | jq --arg r "${MCP_RESOURCE}" \
       '.selectionSettings.resourceUris = ((.selectionSettings.resourceUris // []) + [$r] | unique)' \
     | curl -s -u "${PF_ADMIN_AUTH}" -H 'X-XSRF-Header: PingFederate' \
       -H 'Content-Type: application/json' -X PUT \
       "${PF_ADMIN_API}/oauth/accessTokenManagers/${PF_ATM_ID}" -d @- \
     | jq '.selectionSettings'
   ```

   Example output:

   ```json
   {
     "resourceUris": [
       "http://localhost:3000/mcp"
     ]
   }
   ```

## Step 4: Configure and start agentgateway {#configure}

Protect a sample MCP server with the client and token settings from the previous steps. The configuration has no `provider` field.

1. Create a `config.yaml` that exposes a sample MCP server on port 3000 and protects it with PingFederate. Replace the issuer, audience, and JWKS URL with the values from [Step 1](#token-manager).

   ```yaml
   # yaml-language-server: $schema={{< reuse "agw-docs/snippets/schema.md" >}}
   mcp:
     port: 3000
     policies:
       cors:
         allowOrigins: ["*"]
         allowHeaders: ["*"]
         exposeHeaders: ["Mcp-Session-Id"]
       mcpAuthentication:
         mode: strict
         issuer: https://pingfederate.example.com:9031
         audiences:
         - mcp-gateway
         clientId: agentgateway-mcp
         jwks:
           url: https://pingfederate.example.com:9031/pf/JWKS
         resourceMetadata:
           resource: http://localhost:3000/mcp
           scopesSupported:
           - openid
           - profile
           bearerMethodsSupported:
           - header
     targets:
     - name: everything
       stdio:
         cmd: npx
         args: ["@modelcontextprotocol/server-everything"]
   ```

   {{< reuse "agw-docs/snippets/review-table.md" >}}

   | Setting | Description |
   | ------- | ----------- |
   | `mcpAuthentication.issuer` | The PingFederate base URL. This value must match the `iss` claim in the token. Agentgateway also fetches PingFederate's metadata from `{issuer}/.well-known/oauth-authorization-server`. |
   | `mcpAuthentication.audiences` | The `Audience Claim Value` of the access token manager. |
   | `mcpAuthentication.clientId` | The client ID of the public client that you created in PingFederate. Agentgateway returns this client to MCP clients that attempt Dynamic Client Registration. |
   | `mcpAuthentication.jwks.url` | The URL of PingFederate's signing keys. Without a `provider`, agentgateway looks for keys at `{issuer}/.well-known/jwks.json`. PingFederate does not serve that path, so set this URL explicitly. |
   | `mcpAuthentication.resourceMetadata.resource` | The URL that MCP clients use to reach the MCP server. MCP clients send this value to PingFederate as the `resource` parameter, so it must match the resource URI from [Step 3](#resource). |
   | `mcpAuthentication.resourceMetadata.scopesSupported` | The scopes that MCP clients can request. List only scopes that PingFederate defines. |

2. Start agentgateway. If PingFederate's runtime certificate is signed by a private certificate authority (CA), set `SSL_CERT_FILE` to a file that contains that CA so that agentgateway trusts it.

   ```sh
   agentgateway -f config.yaml
   ```

## Step 5: Verify MCP discovery {#verify}

Agentgateway runs in the foreground, so run the following commands in another terminal.

1. Send an MCP `initialize` request without a token.

   ```sh
   curl -i -X POST http://localhost:3000/mcp \
     -H 'content-type: application/json' \
     -H 'accept: application/json, text/event-stream' \
     -d '{"jsonrpc":"2.0","method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"curl","version":"1.0"}},"id":1}'
   ```

   Agentgateway returns `401` with a `WWW-Authenticate` header that points MCP clients at the protected resource metadata.

   ```
   HTTP/1.1 401 Unauthorized
   www-authenticate: Bearer resource_metadata="http://localhost:3000/.well-known/oauth-protected-resource/mcp"
   ```

2. Inspect the protected resource metadata.

   ```sh
   curl -s http://localhost:3000/.well-known/oauth-protected-resource/mcp \
     | jq '{resource, authorization_servers}'
   ```

   The authorization server is the gateway, not PingFederate.

   ```json
   {
     "resource": "http://localhost:3000/mcp",
     "authorization_servers": [
       "http://localhost:3000/mcp"
     ]
   }
   ```

3. Inspect the gateway's authorization server metadata.

   ```sh
   curl -s http://localhost:3000/.well-known/oauth-authorization-server/mcp \
     | jq '{issuer, authorization_endpoint, token_endpoint, registration_endpoint}'
   ```

   The `issuer` matches the authorization server from the previous step, and `registration_endpoint` points at the gateway. The authorization and token endpoints are PingFederate's.

   ```json
   {
     "issuer": "http://localhost:3000/mcp",
     "authorization_endpoint": "https://pingfederate.example.com:9031/as/authorization.oauth2",
     "token_endpoint": "https://pingfederate.example.com:9031/as/token.oauth2",
     "registration_endpoint": "http://localhost:3000/.well-known/oauth-authorization-server/mcp/client-registration"
   }
   ```

4. Register a client against the gateway's registration endpoint.

   ```sh
   curl -s -X POST http://localhost:3000/.well-known/oauth-authorization-server/mcp/client-registration \
     -H 'content-type: application/json' \
     -d '{"client_name":"mcp-inspector","redirect_uris":["http://localhost:6274/oauth/callback"],"grant_types":["authorization_code"],"response_types":["code"],"token_endpoint_auth_method":"none"}' \
     | jq '{client_id, token_endpoint_auth_method}'
   ```

   The gateway answers with the client that you configured in `clientId`, and creates nothing in PingFederate.

   ```json
   {
     "client_id": "agentgateway-mcp",
     "token_endpoint_auth_method": "none"
   }
   ```

## Step 6: Connect an MCP client {#connect}

1. Point your MCP client at `http://localhost:3000/mcp`. The client registers at the gateway and opens PingFederate's sign-in page in your browser. The authorization request includes the `agentgateway-mcp` client ID, a PKCE challenge, and the MCP server URL as the `resource` parameter.
2. Sign in at PingFederate. The client exchanges the authorization code for an access token and a refresh token at PingFederate's token endpoint.
3. List the tools of the sample MCP server, and call the `echo` tool. The call succeeds, which confirms that agentgateway accepts PingFederate's token and forwards the request to the MCP server.

## Protect HTTP routes with PingFederate tokens {#jwt}

Validate PingFederate access tokens on a route that serves HTTP or LLM traffic, and allow only the clients that you list in an authorization rule. Services get their tokens with the client credentials grant. In PingFederate, the access token manager that issues those tokens must have an access token mapping for the client credentials context.

1. List the access token managers that have a client credentials mapping, and save the ID of the JWT access token manager that you want services to use.

   ```sh
   curl -s -u "${PF_ADMIN_AUTH}" -H 'X-XSRF-Header: PingFederate' \
     "${PF_ADMIN_API}/oauth/accessTokenMappings" \
     | jq -r '.[] | select(.context.type == "CLIENT_CREDENTIALS") | .accessTokenManagerRef.id'

   export PF_API_ATM_ID='<YOUR_TOKEN_MANAGER_ID>'
   ```

2. Read the issuer, audience, and signing settings of that token manager. The values have the same meaning as in [Step 1](#token-manager).

   ```sh
   curl -s -u "${PF_ADMIN_AUTH}" -H 'X-XSRF-Header: PingFederate' \
     "${PF_ADMIN_API}/oauth/accessTokenManagers/${PF_API_ATM_ID}" \
     | jq '[.configuration.fields[] | select(.name == "Issuer Claim Value" or .name == "Audience Claim Value" or .name == "Use Centralized Signing Key")] | map({(.name): .value}) | add'
   ```

   Example output:

   ```json
   {
     "Use Centralized Signing Key": "true",
     "Issuer Claim Value": "https://pingfederate.example.com:9031",
     "Audience Claim Value": "api-gateway"
   }
   ```

3. Create a confidential client for the service that calls the gateway.

   ```sh
   export SERVICE_CLIENT_SECRET="$(openssl rand -hex 24)"

   curl -s -u "${PF_ADMIN_AUTH}" -H 'X-XSRF-Header: PingFederate' \
     -H 'Content-Type: application/json' -X POST "${PF_ADMIN_API}/oauth/clients" -d "{
       \"clientId\": \"agentgateway-service\",
       \"name\": \"agentgateway service client\",
       \"enabled\": true,
       \"clientAuth\": {\"type\": \"SECRET\", \"secret\": \"${SERVICE_CLIENT_SECRET}\"},
       \"grantTypes\": [\"CLIENT_CREDENTIALS\"],
       \"defaultAccessTokenManagerRef\": {\"id\": \"${PF_API_ATM_ID}\"}
     }" | jq '{clientId, grantTypes}'
   ```

   Example output:

   ```json
   {
     "clientId": "agentgateway-service",
     "grantTypes": [
       "CLIENT_CREDENTIALS"
     ]
   }
   ```

4. Stop agentgateway if it still runs from the previous steps. Then, create an `http-config.yaml` file with a route that requires a PingFederate token. Replace the issuer, audience, and JWKS URL with the values from step 2. The route returns a fixed response, so the example runs without a backend.

   ```yaml
   # yaml-language-server: $schema={{< reuse "agw-docs/snippets/schema.md" >}}
   gateways:
     default:
       port: 3000
   routes:
   - name: api
     matches:
     - path:
         pathPrefix: /api
     policies:
       jwtAuth:
         mode: strict
         issuer: https://pingfederate.example.com:9031
         audiences:
         - api-gateway
         jwks:
           url: https://pingfederate.example.com:9031/pf/JWKS
       authorization:
         rules:
         - allow: 'jwt.client_id == "agentgateway-service"'
       directResponse:
         status: 200
         body: "Hello from the API route\n"
   ```

   | Setting | Description |
   | ------- | ----------- |
   | `jwtAuth.mode` | With `strict`, agentgateway rejects requests that have no valid token. |
   | `jwtAuth.issuer` | The `Issuer Claim Value` of the access token manager. |
   | `jwtAuth.audiences` | The `Audience Claim Value` of the access token manager. |
   | `jwtAuth.jwks.url` | The URL of PingFederate's signing keys, `/pf/JWKS` on the runtime port. |
   | `authorization.rules` | PingFederate puts the client ID in the `client_id` claim of the access token. The rule allows only the `agentgateway-service` client. |
   | `directResponse` | The fixed response of the route. In your own configuration, list `backends` instead. |

5. Start agentgateway.

   ```sh
   agentgateway -f http-config.yaml
   ```

6. In another terminal, send a request without a token. Verify that agentgateway returns a 401 HTTP response code.

   ```sh
   curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/api/hello
   ```

   Example output:

   ```
   401
   ```

7. Request a token for the service client at PingFederate's token endpoint, and repeat the request with that token. Run the commands in the terminal where you set `SERVICE_CLIENT_SECRET`.

   ```sh
   export TOKEN="$(curl -s -X POST https://pingfederate.example.com:9031/as/token.oauth2 \
     -u "agentgateway-service:${SERVICE_CLIENT_SECRET}" \
     -d grant_type=client_credentials | jq -r .access_token)"

   curl -s http://localhost:3000/api/hello -H "Authorization: Bearer ${TOKEN}"
   ```

   Example output:

   ```
   Hello from the API route
   ```

   A valid token from any other PingFederate client passes authentication, but the authorization rule rejects the request with a 403 HTTP response code.

## Sign in browser users with PingFederate {#oidc}

Protect a route with the [OIDC browser authentication]({{< link-hextra path="/documentation/configuration/security/authentication/oidc" >}}) policy. Agentgateway redirects browser users to PingFederate to sign in, validates the ID token, and keeps the session in an encrypted cookie. PingFederate issues ID tokens according to its OpenID Connect policies, which you find in the administrative console under **Applications > OAuth > OpenID Connect Policy Management**. A client uses the default policy unless you assign another policy to it.

1. Create a confidential client for the gateway. The second redirect URI is for the UI gateway that you add in [Secure the agentgateway UI with PingFederate](#ui).

   ```sh
   export BROWSER_CLIENT_SECRET="$(openssl rand -hex 24)"

   curl -s -u "${PF_ADMIN_AUTH}" -H 'X-XSRF-Header: PingFederate' \
     -H 'Content-Type: application/json' -X POST "${PF_ADMIN_API}/oauth/clients" -d "{
       \"clientId\": \"agentgateway-browser\",
       \"name\": \"agentgateway browser sign-in\",
       \"enabled\": true,
       \"clientAuth\": {\"type\": \"SECRET\", \"secret\": \"${BROWSER_CLIENT_SECRET}\"},
       \"requireProofKeyForCodeExchange\": true,
       \"grantTypes\": [\"AUTHORIZATION_CODE\", \"REFRESH_TOKEN\"],
       \"redirectUris\": [
         \"http://localhost:3000/oauth/callback\",
         \"http://localhost:4001/oauth/callback\"
       ],
       \"bypassApprovalPage\": true
     }" | jq '{clientId, redirectUris}'
   ```

   Example output:

   ```json
   {
     "clientId": "agentgateway-browser",
     "redirectUris": [
       "http://localhost:3000/oauth/callback",
       "http://localhost:4001/oauth/callback"
     ]
   }
   ```

   | Setting | Description |
   | ------- | ----------- |
   | `clientAuth` | The gateway keeps the client secret and sends it to PingFederate's token endpoint when it exchanges the authorization code. |
   | `requireProofKeyForCodeExchange` | Requires PKCE on every authorization request. Agentgateway sends a PKCE challenge automatically. |
   | `grantTypes` | The gateway uses `AUTHORIZATION_CODE` for the sign-in. With `REFRESH_TOKEN`, the gateway renews the session when the ID token expires. |
   | `redirectUris` | The exact callback URL of each gateway that signs users in. The value must equal the `redirectURI` of the `oidc` policy. |

2. Generate the key that agentgateway uses to encrypt session cookies. Run the command in the terminal where you set `BROWSER_CLIENT_SECRET`, because you start agentgateway from that terminal later.

   ```sh
   export OIDC_COOKIE_SECRET="$(python3 -c 'import os; print(os.urandom(32).hex())')"
   ```

3. Add an `app` route with an `oidc` policy to the `routes` list in your `http-config.yaml` file, after the `api` route. Replace the issuer with your PingFederate base URL, and replace `<YOUR_USER>` with the user name of a PingFederate user.

   ```yaml
   - name: app
     policies:
       oidc:
         issuer: https://pingfederate.example.com:9031
         clientId: agentgateway-browser
         clientSecret: ${BROWSER_CLIENT_SECRET}
         redirectURI: http://localhost:3000/oauth/callback
         scopes:
         - profile
       authorization:
         rules:
         - allow: 'jwt.sub == "<YOUR_USER>"'
       directResponse:
         status: 200
         body: "Hello from the browser route\n"
   ```

   | Setting | Description |
   | ------- | ----------- |
   | `oidc.issuer` | The PingFederate base URL. Agentgateway fetches the OpenID Connect discovery document from `{issuer}/.well-known/openid-configuration`. |
   | `oidc.clientId` | The client ID of the confidential client that you created in PingFederate. |
   | `oidc.clientSecret` | The client secret. Agentgateway reads the value from the `BROWSER_CLIENT_SECRET` environment variable when it starts. |
   | `oidc.redirectURI` | The callback URL on this gateway. The value must equal a redirect URI of the client in PingFederate. |
   | `oidc.scopes` | The scopes to request in addition to `openid`. List only scopes that PingFederate defines. |
   | `authorization.rules` | The claims of the ID token are available as `jwt` in the rule. The OpenID Connect policy in PingFederate defines the claims of the ID token. |

4. Stop agentgateway, and start it again in the terminal where you set `BROWSER_CLIENT_SECRET` and `OIDC_COOKIE_SECRET`.

   ```sh
   agentgateway -f http-config.yaml
   ```

5. Open [http://localhost:3000/](http://localhost:3000/) in your browser. Agentgateway redirects you to the PingFederate sign-in page.

6. Sign in as the user from the authorization rule. PingFederate redirects you to the gateway, and the browser shows the response of the route.

   ```
   Hello from the browser route
   ```

   When another PingFederate user signs in, agentgateway returns a 403 HTTP response code.

## Secure the agentgateway UI with PingFederate {#ui}

Serve the agentgateway UI on its own gateway, and require users to sign in at PingFederate before the UI loads. This section uses the `agentgateway-browser` client and the environment variables from [Sign in browser users with PingFederate](#oidc). For more information about the `ui` settings, see [Serve the UI on its own gateway]({{< link-hextra path="/documentation/setup/ui/gateway-ui/" >}}) and [Secure the UI]({{< link-hextra path="/documentation/setup/ui/secure-ui/" >}}).

1. Add a gateway for the UI to the `gateways` section of your `http-config.yaml` file.

   ```yaml
   gateways:
     default:
       port: 3000
     ui-gateway:
       port: 4001
   ```

2. Add a `ui` section at the top level of the same file. Replace the issuer with your PingFederate base URL, and replace `<YOUR_USER>` with the user name of the PingFederate user who administers the gateway.

   ```yaml
   ui:
     gateways:
     - ui-gateway
     policies:
       oidc:
         issuer: https://pingfederate.example.com:9031
         clientId: agentgateway-browser
         clientSecret: ${BROWSER_CLIENT_SECRET}
         redirectURI: http://localhost:4001/oauth/callback
         scopes:
         - profile
       authorization:
         rules:
         - allow: 'jwt.sub == "<YOUR_USER>"'
   ```

   | Setting | Description |
   | ------- | ----------- |
   | `ui.gateways` | The gateways that serve the UI. The UI is then available on port 4001 instead of the admin address. |
   | `ui.policies.oidc` | The same settings as the `oidc` policy of the `app` route, with the callback URL of the UI gateway as the `redirectURI`. |
   | `ui.policies.authorization` | The users who can open the UI. Every user who passes the rule can view and change the gateway configuration. |

3. Stop agentgateway, and start it again in the terminal where you set `BROWSER_CLIENT_SECRET` and `OIDC_COOKIE_SECRET`.

   ```sh
   agentgateway -f http-config.yaml
   ```

4. Open [http://localhost:4001/ui/](http://localhost:4001/ui/) in your browser, and click **Sign in with SSO**. Agentgateway redirects you to the PingFederate sign-in page.

5. Sign in as the user from the authorization rule. The UI loads and shows your user name in the header.

## Troubleshooting {#troubleshooting}

### PingFederate returns `invalid_target` {#invalid-target}

**What's happening:**

Instead of the sign-in page, the browser shows a PingFederate error page with the following message.

```
400 - invalid_target: The specified resource(s) did not match any access token manager for the selected client and authentication context
```

**Why it's happening:**

PingFederate does not recognize the `resource` parameter of the authorization request. PingFederate matches the `resource` parameter against the resource URIs of the access token manager. The scheme, host, and port must be identical. The path of the `resource` parameter must start with the path of the resource URI. For example, a resource URI of `http://localhost:3000/mcp` does not match a request for `http://127.0.0.1:3000/mcp` or `https://localhost:3000/mcp`.

**How to fix it:**

Add the `resourceMetadata.resource` value to the resource URIs of the access token manager, as described in [Step 3](#resource).

### The MCP client reports `Registration failed: 404` {#registration-404}

**What's happening:**

The MCP client stops before it opens a browser and reports that registration failed with a `404` response.

**Why it's happening:**

The MCP client sent its registration request to PingFederate instead of the gateway.

**How to fix it:**

Check `authorization_servers` in the protected resource metadata, as described in [Step 5](#verify). If it lists PingFederate instead of the gateway, confirm that `clientId` is set in `mcpAuthentication` and that you run agentgateway version 1.8.0 or later.

## Clean up {#cleanup}

Stop agentgateway, and delete the clients that you created in PingFederate.

```sh
for client in agentgateway-mcp agentgateway-service agentgateway-browser; do
  curl -s -u "${PF_ADMIN_AUTH}" -H 'X-XSRF-Header: PingFederate' \
    -X DELETE "${PF_ADMIN_API}/oauth/clients/${client}"
done
```

If you no longer need the resource URI from [Step 3](#resource), remove it from the access token manager.

## Learn more

- [PingFederate documentation](https://docs.pingidentity.com/pingfederate/)
- [MCP authentication]({{< link-hextra path="/documentation/configuration/security/authentication/mcp-authn" >}})
- [MCP authorization]({{< link-hextra path="/documentation/configuration/security/authorization/mcp-authz" >}})
- [JWT authentication]({{< link-hextra path="/documentation/configuration/security/authentication/jwt-authn" >}})
- [OIDC browser authentication]({{< link-hextra path="/documentation/configuration/security/authentication/oidc" >}})
- [HTTP authorization]({{< link-hextra path="/documentation/configuration/security/authorization/http-authz" >}})
