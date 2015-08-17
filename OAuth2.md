# Introduction

An authorization method is a schema the client application uses to gain access to account information. AdWords, DoubleClick AdExchange Buyer and DFP APIs only support OAuth2.0. Formerly, you could use an email address and a password to access the API; however, that has been sunset. Going forward, OAuth2.0 is the only available authentication method.

Previously, in a [blog post](http://googleadsdeveloper.blogspot.com/2012/08/oauth-in-ads-apis.html) we've covered general aspects of OAuth2.0 authorization and its benefits. This article will focus on using these methods within the [official Ruby client library](https://github.com/googleads/google-api-ads-ruby).

# Creating an application identifier

In order to use the OAuth2.0 authorization with Google services, you need to create an application identifier and secret.

Visit [Google Cloud Console](https://cloud.google.com/console) and:

1. Click **CREATE PROJECT** to create a new project.
1. Enter the Project Name (and optionally, choose your own Project ID), and click **Create**.
1. The newly created project should automatically open. Click **APIs & auth** to expand the menu, and then click **Credentials**.
1. Click **CREATE NEW CLIENT ID** to create a new client identifier and client secret.
1. Choose either **Installed application** or **Web application** depending on the style of your application
 * If you wish to use our sample code [setup_oauth2.rb](https://github.com/googleads/google-api-ads-ruby/blob/master/adwords_api/examples/v201506/misc/setup_oauth2.rb) to generate a refresh token, then you have to choose **Installed application**.
 * If you choose **Web application**, you will also need to write your own web application that can complete the OAuth 2.0 flow.
1. Click **Consent screen** and fill out the **Product name** field.
1. Click **CREATE CLIENT ID** to complete the registration. Client ID and client secret will be created and displayed.

![API Access Page](https://developers.google.com/adwords/api/images/oauth2-client-id-secret.png)

The Client ID and secret values are the parameters you will need in the next step.

# Setting up the client library

All required settings can be configured via the relevant API configuration file ([AdWords](https://github.com/googleads/google-api-ads-ruby/blob/master/adwords_api/adwords_api.yml), [DFP](https://github.com/googleads/google-api-ads-ruby/blob/master/dfp_api/dfp_api.yml)). You can also pass them as a Hash in the constructor if this is the way you initialize the library.

The required parameters are:


    :authentication:
     :method: OAuth2                    # tells the library to use the OAuth2.0 method
     :oauth2_client_id: CLIENT_ID_HERE  # used to specify the client ID from the previous step
     :oauth2_client_secret: SECRET_HERE # used to specify the secret from the previous step
    ...

There are a few optional parameters listed in the [configuration file example](https://github.com/googleads/google-api-ads-ruby/blob/master/adwords_api/adwords_api.yml#L15). See the [OAuth2.0](https://developers.google.com/accounts/docs/OAuth2InstalledApp) documentation for more details. The configuration file example also includes parameters that would be useful for setting up service accounts. For more information on service accounts, see the [Service Accounts](https://developers.google.com/identity/protocols/OAuth2ServiceAccount) documentation.

# Running OAuth2.0 example

Each example in our [client libraries](https://developers.google.com/adwords/api/docs/clientlibraries) shows how to execute a request with OAuth2.0 authentication with an installed application flow. For Ruby see the [AdWords example](https://github.com/googleads/google-api-ads-ruby/blob/master/adwords_api/examples/v201506/misc/setup_oauth2.rb) and the [DFP example](https://github.com/googleads/google-api-ads-ruby/blob/master/dfp_api/examples/v201411/common/setup_oauth2.rb) on git. These examples will help you fetch a new refresh token for use with the installed application type of OAuth2.0 authentication.

Provided the configuration file was set up correctly, you will get an authentication URL and a prompt for the verification string when running this example from the command line. Copy and paste the auth URL into a browser to obtain the verification string. You will need to log in with your AdWords account credentials.

![Two screenshots showing the process for getting a verification string](https://lh3.googleusercontent.com/-JT98Oob54ro/UGBKTDeCjkI/AAAAAAAAAHM/oU7D0D1nJc0/s716/blog1.png)

Once you type (or copy) the verification string back to the example, you should see the query result.

# Using OAuth2.0 in a web application

When developing a web application, it is inconvenient to ask the user to copy and paste URLs and verification codes. Instead, a URL callback is used, which is a URL to which the user will be redirected upon a successful authorization. The default callback URL can be set up during the client ID creation process but it can also be altered by the client application. With the client libraries, you can provide the callback URL in the configuration file or via 'authorize' call parameters.

The verification code will be passed as one of the GET parameters and can be obtained by the application. In order to demonstrate this, we've [created a more complex sample application](http://googleadsdeveloper.blogspot.com/2012/06/new-demo-application-using-adwords-api.html) which demonstrates full authentication cycle as well as actual API calls and response processing. The application is built with [Ruby on Rails](http://rubyonrails.org/) and was updated to use the OAuth2.0 method recently.