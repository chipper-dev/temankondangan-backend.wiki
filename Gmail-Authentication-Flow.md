
# The Gmail Authentication Flow 

1. The Gmail login flow will be initiated by the frontend client by sending the user to the endpoint: http://chippermitrais.ddns.net/oauth2/authorize/google?redirect_uri=<redirect_uri_after_login>.

	 The `redirect_uri` is the URI to which the user will be redirected once the authentication with the Google OAuth2 is successful. For example:
	- Web client: http://localhost:3000/oauth2/redirect  
	- Android client: myandroidapp://oauth2/redirect  
	- IOS client myiosapp://oauth2/redirect
	 
	 This is different from the OAuth2 redirectUri.

2. On receiving the authorization request, Spring Security’s OAuth2 client will redirect the user to the AuthorizationUrl of the supplied provider.

	The user now allows/denies permission to your app on the Google's page. 
	- If the user allows permission to the app, the provider will redirect the user to the callback url: http://chippermitrais.ddns.net/oauth2/callback/google with an authorization code. 
	- If the user denies the permission, he will be redirected to the same `callbackUrl` but with an error.

* If the OAuth2 callback results in an error, Spring security will invoke the oAuth2AuthenticationFailureHandler specified in the above SecurityConfig.

* If the OAuth2 callback is successful and it contains the authorization code, Spring Security will exchange the `authorization_code` for an `access_token` and invoke the customOAuth2UserService specified in the above SecurityConfig.

3. The customOAuth2UserService retrieves the details of the authenticated user and creates a new entry in the database or updates the existing entry with the same email.

4. Finally, the oAuth2AuthenticationSuccessHandler is invoked. It creates a JWT authentication token for the user and sends the user to the `redirect_uri` along with the JWT token in a query string.