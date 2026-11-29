# MSC4593: Clarify allowed OAuth response modes

<https://spec.matrix.org/v1.19/client-server-api/#authorisation-code-flow> currently states that

> To avoid disclosing the parameters to the web server hosting the `redirect_uri`,
> clients SHOULD use the `fragment` response mode if the `redirect_uri` is an HTTPS
> URI with a remote host.

<https://spec.matrix.org/v1.19/client-server-api/#authorisation-code-grant> has conflicting information, it says

> To use this grant, homeservers and clients MUST:
> * ...
> * Use the fragment response mode as per
>   [OAuth 2.0 Multiple Response Type Encoding Practices](https://openid.net/specs/oauth-v2-multiple-response-types-1_0.html)
>   for clients with an HTTPS redirect URI.

The OAuth2 proposal ([MSC2964](https://github.com/matrix-org/matrix-spec-proposals/pull/2964))
also used both "must" and "should" in different places.

## Proposal
The proposal is to remove the strict "MUST" requirement. To be specific,
when the `redirect_uri` is an HTTPS URI:

* Homeservers MUST NOT enforce use of the `fragment` response mode and MUST
  allow `query`.
* Clients that run fully in a browser MUST keep using the `fragment` response
  mode to avoid leaking the code to the web server.
* Clients that run on the server serving the `redirect_uri` MAY use the `query`
  response mode.

## Potential issues
None.

## Alternatives
Server-side clients could use an interstitial page that sends the code to the server
with JavaScript. However, this is an unnecessary step when the OAuth redirect could
just send the code directly in a query parameter.

## Security considerations
In-browser clients might accidentally use the query response mode, since nothing
enforces the use of the fragment mode. Client developers should carefully review
security-sensitive code (like auth and crypto) to ensure such mistakes aren't made.

## Unstable prefix
Not applicable, this proposal just clarifies requirements for existing fields and values.

## Dependencies
None.
