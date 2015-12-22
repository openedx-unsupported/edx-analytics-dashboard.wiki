_Note: This is a temporary space for these notes. Do not expect them to be here long-term._

See [this pipeline wiki page](https://github.com/edx/edx-analytics-pipeline/wiki/Configuring-Insights-for-Open-ID-Connect-SSO-with-LMS) for more detailed guidelines.

**LMS**

1. Using the admin portal, create a new _confidential_ OAuth2 client.

   In the LMS, go to admin/oauth2/client/add/  and add an entry
    Sample: 
    name:Insights Auth
    url: http://insights.example.org
    redirect uri: http://insights.example.org/complete/edx-oidc/
    (client id and secret will be auto-generated after you save the object)

2. Make the newly-created client a *trusted* client.

   Go to /admin/oauth2_provider/trustedclient/add/
   select the client from the drop down

3. Set `OAUTH_ENFORCE_SECURE` to False, if running locally.

**Insights**

1. Add your OAuth2 client ID and secret to settings.
2. Ensure that: `SOCIAL_AUTH_EDX_OIDC_ID_TOKEN_DECRYPTION_KEY = SOCIAL_AUTH_EDX_OIDC_SECRET`
3. Set `SOCIAL_AUTH_EDX_OIDC_URL_ROOT` to `'http://127.0.0.1:8000/oauth2'`. Remember to use the correct protocol (https, if available) and host/port. (you can use django-sslserver to get https on your dev machine.)
