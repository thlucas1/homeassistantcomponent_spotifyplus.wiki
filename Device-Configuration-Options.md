# Spotify Developer Application Configuration

This integration utilizes the Spotify Web API services to control the Spotify Connect Player, as well as access information on behalf of your Spotify user account(s).  Spotify secures access to its Web API services using the OAuth 2.0 authorization standard, so there are some pre-requisites to complete before installing the integration to Home Assistant.

This page is fairly lengthy, so use the following index to get to where you want to be:
* [OAuth2 Authorization Protocol](#oauth2-authorization-protocol)
* [Pre-Installation Requirements](#pre-installation-requirements)
  * [Create Spotify User Account(s)](#step-1---create-a-spotify-user-accounts)
  * [Create Spotify Developer App(s)](#step-2---create-spotify-developer-applications)
* [Home Assistant Application Credentials](#step-3---home-assistant-application-credentials)
  * [Add Application Credentials](#step-3a---add-application-credentials)
* [Integration Install](#integration-install)
  * [Integration Install](#step-4a---integration-install)
  * [Select Application Credential](#step-4b---select-application-credential)
  * [Spotify Login](#step-4c---spotify-login)
  * [Spotify Authorization](#step-4d---spotify-authorization)
  * [Home Assistant Link Account](#step-4e---home-assistant-link-account)
  * [Verify Results](#step-4f---verify-results)
  * [Resolving OAuth-related Errors](#resolving-oauth-related-errors)
    * [INVALID_CLIENT: Invalid client](#oauth-error---invalid_client-invalid-client)
    * [No application_credentials platform for spotifyplus](#oauth-error---no-application_credentials-platform-for-spotifyplus)
    * [NGINX Considerations, 500 Internal Server Error](#oauth-error---nginx-considerations-500-internal-server-error)
* [Integration Remove](#integration-remove)
  * [Remove Integration](#step-5a---remove-integration)
  * [Remove Application Credential](#step-5b---remove-application-credential)
  * [Remove Integration Manually](#remove-integration-manually)
* [Integration Options](#integration-options)
  * [Integration Options - Basic](#integration-options---basic)
    * [Default Player Device ID](#default-player-device-id)
    * [Hide Source List Devices](#hide-source-list-devices)
    * [Turn On Script](#turn-on-script)
    * [Turn Off Script](#turn-off-script)
    * [Spotify Polling Scan Interval](#spotify-polling-scan-interval)
    * [Always On](#always-on)
    * [Auto Pause on Turn OFF](#auto-pause-on-turn-off)
    * [Auto Resume on Turn ON](#auto-resume-on-turn-on)
    * [Auto Select Source on Turn ON](#auto-select-source-on-turn-on)
  * [Integration Options - Player](#integration-options---player)
    * [Spotify Connect Device LoginId](#spotify-connect-device-loginid)
    * [Spotify Connect Device Username](#spotify-connect-device-username)
    * [Spotify Connect Device Password](#spotify-connect-device-password)
* [Integration Debugging](#integration-debugging)
  * [Integration Debugging - Enable](#integration-debugging---enable)
  * [Integration Debugging - Disable](#integration-debugging---disable)
* [Integration Log Filtering](#integration-log-filtering)  
* [Google Chromecast Device Support](#google-chromecast-device-support)
* [Spotify Soloist Device Support](#spotify-soloist-device-support)
* [Spotify Desktop Player Authentication Configuration](#spotify-desktop-player-authentication-configuration)
  * [Python Environment Setup Instructions](#python-environment-setup-instructions)
  * [Token Creation Instructions](#token-creation-instructions)
  * [Token Cache File Format](#token-cache-file-format)
* [librespot Device Support](#librespot-device-support)
  * [go-librespot Service Support](#go-librespot-service-support)
  * [raspotify Service librespot Support](#raspotify-service-librespot-support)
  * [Snapcast Server librespot Support](#snapcast-server-librespot-support)
  * [SpoCon Service librespot Support](#spocon-service-librespot-support)
  * [SpotifyPlus librespot Credentials File](#spotifyplus-librespot-credentials-file-format)
  * [spotifyd Service librespot Support](#spotifyd-service-librespot-support)
  * [Spotify Connect AddOn librespot Support](#spotify-connect-addon-librespot-support)
  * [Volumio librespot Service Support](#volumio-librespot-support)
  * [librespot Credentials Generator](#librespot-credentials-generator)
* [Spotify Password Changes](#spotify-password-changes)
* [Common Spotify Connect Issues](#common-spotify-connect-issues)
  * [Disappearing Device ID's](#disappearing-device-ids)

Or continue reading for detailed information on how things work pertaining to the installation process.

## OAuth2 Authorization Protocol

For those already familiar with OAuth 2.0 and how it works, you can probably skip this section.  If you're not familiar with OAuth2, then read on.

OAuth 2.0 (or OAuth2), which stands for “Open Authorization”, is a standard designed to allow an application to access resources hosted by other applications on behalf of a user.  OAuth2 provides consented access and restricts actions of what the client application can perform on resources on behalf of the user, without ever sharing the user's logon credentials.

The OAuth2 protocol provides a way for resource owners to provide a client application with secure delegated access to server resources.  It specifies a process for resource owners to authorize third-party access to their server resources without providing credentials.  OAuth2 essentially allows access tokens to be issued to third-party clients by an authorization server, with the approval of the resource owner (you).  The third party client then uses the access token to access the protected resources hosted by the resource server.

In the case of Home Assistant and our integration, the following can be used when interpreting the OAuth2 authorization flow explained below:

- Client: the Home Assistant OAuth2 Authorization Provider.
- Resource: the Spotify data accessed - a users playlist, media player commands, etc.
- Consumer: the SpotifyPlus integration accessing the Resource.

The Spotify Web API supports the OAuth2 `Authorization Code` authorization flow type.  More information on Spotify Authorization Flows can be found on the [Spotify Developer Documentation, Authorization](https://developer.spotify.com/documentation/web-api/concepts/authorization) page.

The following lists the basic authorization flow that is performed when accessing Spotify resources.

In the case of our integration, all but the last of the following steps will happen when the integration is installed to Home Assistant and a new Application Credential is defined by using the "Add Service" link.

- The user shows intent.  Basically, it means any access to a restricted resource that requires them to sign in.  It signifies the user's intent to initiate the OAuth2 process to grant access to their data.  

- The user gets permission.  Here, the client prepares an OAuth2 request and directs the user to the OAuth2 authorization server. The server will show a consent screen, listing the kinds of data the client wants to access and what actions it wants to perform.

- The user is redirected to the service provider.  The user is redirected to the authorization server's UI (a web page) where they must log in with their credentials and approve the permissions requested by the client.

- The user gives permission.  Once the user has authenticated, they give consent for the permissions requested.  This is done by clicking on the “Agree” button on the authorization server's UI.

- The consumer obtains an access token.  After successful authentication and approval, the user is redirected back to the client with an authorization code. The client then exchanges this code for an access token by making a server-to-server request.

- The consumer accesses the protected resource.  Finally, the client uses the acquired access token to access the protected resources hosted by the resource server. Depending on the OAuth2 flow, this token can be short-lived and optionally refreshed.

Again, all of the above happens without Home Assistant having to store your Spotify username and password.  Theat's the beauty of OAuth2.

## Pre-Installation Requirements

The following steps need to be completed prior to installing the integration.

### Step 1 - Create a Spotify User Account(s)

An active Spotify account is required (Premium account recommended).

> [!TIP]
> If you already have a Spotify account, then proceed to [Step 2 - Create Spotify Developer Application(s)](#step-2---create-spotify-developer-applications)

If you don't have a Spotify user account, then browse to the Spotify web-site and [create / signup for a Premium account](https://www.spotify.com/us/signup?forward_url=https%3A%2F%2Fopen.spotify.com%2F).

As of 2026/02/11, a premium-level account is required in order to use the Spotify Web API [due to Spotify Developer Access changes](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security).  The premium-level membership does require a monthly service fee.

A free-level membership no longer works after the 2026/02/11 date.

### Step 2 - Create Spotify Developer Application(s)

> [!TIP]
> If you already have Spotify Developer Application(s) created, and have your OAuth client id and secret values, AND you are confident the redirect URI's are stup correctly, then proceed to [Step 3 - Home Assistant Application Credential(s)](#step-3---home-assistant-application-credentials).  

In order for our integration to access Spotify user resources, you must define a Spotify Developer Application in the Spotify Developer Portal.  An Application provides the client id / secret needed by the Home Assistant OAuth2 Authorization Provider to request an access token.  The access token will be created when you define the Application Credentials in Home Assistant.  

> [!WARNING]
> You can use the same Spotify Developer Application client id and secret for the SpotifyPlus integration that you use for the HA Spotify integration.  You just have to create a new HA OAuth Application Credential for SpotifyPlus.  The HA Spotify integration and the SpotifyPlus integration require separate authorization tokens to access the Spotify Web API.  This allows you to use both Spotify and SpotifyPlus integrations at the same time for comparison if you like.

__If using multiple Spotify user (or family) accounts__   
You will need to create a separate Spotify Developer Application for each Spotify user account that you wish to access from HA, as each account needs its own client id / secret values.  This allows you to access the Spotify Web API for each account separately.  This allows you to play content on each account at the same time (different devices of course), and also allows you to keep track of user favorites separately for each account (not shared).

You may proceed to [Step 3 - Home Assistant Application Credential(s)](#step-3---home-assistant-application-credentials) if you have already created a Spotify Developer Application(s), and have your client id / secret values. 

Otherwise, use the following steps to create a Spotify Developer Application(s).

#### Step 2a - Spotify Developer Portal Login

Go to the [Spotify for Developers portal](https://developer.spotify.com/) and log in using the Spotify credentials for the account you wish to add.  The login button is located toward the upper-right of the screen.  Once you are logged in, go to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).  The dashboard (see Figure 2a) is where you can create apps, control the API credentials bound to the app, or just get some nice app usage statistics.  

_Figure 2a - Spotify Developer Dashboard_  
<img src="images/DeviceConfig/SpotifyApp_01DeveloperDashboard.png?v01_20250226">
  
#### Step 2b - Create Application

Click on the `Create App` button to start the application create process (see Figure 2b). 

Use the following details for the input fields on the form.  
Avoid using any special characters in the App Name and Description fields (e.g. `+ % & #` etc).

__Spotify Developer App details__

- App name: `Home Assistant SpotifyPlus Integration`
- App description: `Home Assistant integration that allows Spotify content to be played for a Premium user account.`
- Website: `https://www.home-assistant.io/`
- Redirect URI: `https://my.home-assistant.io/redirect/oauth`
- API/SDKs used: `Web API`
- Accept the terms and conditions by checking the box.

> [!NOTE]
> It is VERY IMPORTANT that you get the `Redirect URI` value correct, as it is case-sensitive and must match exactly!  If you are using an external provider (Coudfare, DuckDNS, etc) to access your HA instance, then you will need to add an additional `Redirect URI` value that contains your external address.  For example, if you access your HA instance with `https://haprod.mydomain.com`, you will need to add a `Redirect URI` value of `https://haprod.mydomain.com/auth/external/callback`.  That’s the callback Spotify (or your external provider) must use during OAuth authorization.  Note that the `https://my.home-assistant.io/redirect/oauth` entry is still required.

- Click the `Save` button to save the application.

  If you plan on using Google Cast or Sonos devices, then you will need to add an additional `Redirect URI` value of `http://127.0.0.1:8080/`.  Note that this can only be done AFTER you save your initial settings, since you can only enter 1 redirect uri value in the initial settings.
  
_Figure 2b - Spotify Developer Create App_  
<img src="images/DeviceConfig/SpotifyApp_02CreateApplication.png?v01_20240225">

Now that the application has been created, you can look at the settings to retrieve the client id / secret values.

#### Step 2c - Get Client ID / Secret Values

Click on the `Settings` button to view the application details form (see Figure 2c).  

_Figure 2c - Spotify Developer App Details Form_  
<img src="images/DeviceConfig/SpotifyApp_03AppClientID.png?v01_20240225">

You will need to click on the `View Client Secret` link in order to view the secret.  

Copy down the Client ID and the Client Secret values, and store them in a safe place.  You will be entering these values into Home Assistant in a later step.  In our example, the client id is `95576e7c24e94c2d839068aa1b2e7f5e`, and the client secret is `28e0224edc8c4419b9adb6feddf33ca6`.  Note that you cannot use these example values, as they have been deleted by the time this document is published.

Your new application contains your client id / secret needed to authorize the SpotifyPlus integration to use Spotify resources via Home Assistant.

> [!NOTE]
> __If using multiple Spotify user accounts__  
> The above steps will need to be done for each Spotify user-account that you wish to access from the Home Assistant SpotifyPlus integration, regardless of membership level (premium or free); each account needs its own client id / secret values.

We are now ready to configure the Home Assistant Application Credential for the integration.

### Step 3 - Home Assistant Application Credential(s)

> [!TIP]
> If you only have 1 Spotify Account to add, or you already have HA Application Credentials created for __SpotifyPlus__, then you can proceed to the [Integration Install](#integration-install) instructions.  __Note that HA Spotify Application Credentials CANNOT be used with the SpotifyPlus integration__.

We are now ready to add Home Assistant Application Credentials for each of the Spotify Developer Applications that were created in [Step 2](#step-2---create-spotify-developer-applications).

Go to the [Application Credentials](http://homeassistant.local:8123/config/application_credentials) page to list any existing OAuth2 application credentials, as well as define new ones.  This is located under Settings \ Devices & Services \ Application Credentials (have to click the 3 dots menu in the upper right corner).

#### Step 3a - Add Application Credential(s)

Click the `Add Application Credentials` button to add a new credential.

Fill in the Credential Form fields (see Figure 3a):
- Integration: `SpotifyPlus` (select from dropdown list).  
  Note - if you don't see the `SpotifyPlus` entry in the list, then it denotes that a problem occured with the HACS installation (e.g. failed, HA was not restarted, browser cache was not cleared, etc).  Note that the `SpotifyPlus` integration will appear at the bottom of the list if you did not reboot Home Assistant after the HACS installation.
- Name: Enter a name for the credential.  I would suggest using "Spotify FIRST LAST" for this value, with FIRST being the Spotify user first name and LAST being the Spotify user last name (e.g. "Spotify John Smith").
- OAuth client ID: The Client ID value for the Spotify User.
- OAuth client secret: The Client Secret value for the Spotify User.
- click `Add` to add the credential.

> [!WARNING]
> Some users have reported receiving a `No application_credentials platform for spotifyplus` error when trying to add credentials using the [Application Credentials](http://homeassistant.local:8123/config/application_credentials) page.  If you receive this error, then just use the `Add Integration` method described in the [Integration Install](#integration-install) instructions.

_Figure 3a - Home Assistant Application Credentials Form_  
<img src="images/DeviceConfig/AppCredentials_Add.png?v01_20240225">

For multiple Spotify User support, repeat the above step for each of the Spotify Developer Applications that you created.  Once you are done, your Application Credentials list should contain individual SpotifyPlus credential entries for each Spotify account (see Figure 3b).

_Figure 3b - Home Assistant Application Credentials List_  
<img src="images/DeviceConfig/AppCredentials_List.png?v01_20250219">

We are now ready to add the SpotifyPlus integration.

## Integration Install

Use the following steps to install / configure the integration.

> [!IMPORTANT]
> Please restart Home Assistant and clear your browser cache (including files, cookies, and images) prior to executing the following steps!  There have been quite a few issues with HA OAuth2 Authorization with Spotify and cached pages of late, so just to save you (and me) some headaches: __clear your browser cache before installing the integration__.

### Step 4a - Integration Install

> [!IMPORTANT]
> Prior to installing the SpotifyPlus integration for the first time, or adding a new service instance, open a new default browser window to [Spotify Web](https://open.spotify.com/) and log out of Spotify.  The log out option can be found by clicking on your profile icon in the upper-right, and selecting `Log Out`.  This will log the current user out of Spotify, and will force a re-login to occur when you re-authorize the HA Application Credential in the next few steps.  This will ensure that you are prompted for the correct Spotify Credentials, and that the access token is generated for the correct Spotify user account (very important if you utilize multiple Spotify accounts).  Return to the Home Assistant browser tab after logging out of Spotify.

Go to the [Integrations Dashboard](http://homeassistant.local:8123/config/integrations/dashboard) page.  This is located under `Settings \ Devices & Services`.  

Look for the `SpotifyPlus` integration in the list of configured integrations:

- If it's NOT in the list, then you will need to click on the `Add Integration` button to create a new integration configuration.  You can then proceed to the [Add Initial Service Entry](#step-4a---adding-initial-service-entry) section of the docs to walk you through the process of adding the initial service entry.

- If it IS in the list, then you can click on the `SpotifyPlus` entry to display the current integration configuration.  You can then proceed to the [Add Another Service Entry](#step-4a---adding-another-service-entry) section of the docs to walk you through the process of adding a new service entry.

#### Step 4a - Adding Initial Service Entry

If this is the first time setting up the integration configuration (or you removed all existing Service instances), then you will need to setup an initial service instance.  What is currently displayed in your HA UI will depend on if you have Application Credentials defined for the integration or not.

- If __no Application Credentials__ have been defined for the integration, then you will automatically be prompted to enter a new Application Credential for the service you are adding (see [Step 3a - Add Application Credentials](#step-3a---add-application-credentials)).  After adding the new credential and clicking Submit, you will automatically be redirected to the Spotify Authorization Server to authorize the access for the credential (proceed to [Step 4c - Spotify Login](#step-4c---spotify-login)).

- If a __single Application Credential__ has been defined for the integration, then you will automatically be redirected to the Spotify Authorization Server to authorize the access for the credential (proceed to [Step 4c - Spotify Login](#step-4c---spotify-login)).

- If __multiple Application Credentials__ have been defined for the integration, then you will be prompted to select a credential that will be used to authenticate to the Spotify Authorization Server.  After selecting the credential and clicking Submit, you will automatically be redirected to the Spotify Authorization Server to authorize the access for the credential (proceed to [Step 4b - Select Application Credential](#step-4b---select-application-credential)).

### Step 4a - Adding Another Service Entry

You should now be displaying the [SpotifyPlus Integration Configuration Details](http://homeassistant:8123/config/integrations/integration/spotifyplus) page.  

<img src="images/DeviceConfig/AddService.png?v01_20250923">  

Click on the `Add Service` button to add a new service for another Spotify user.

What is currently displayed in your HA UI will depend on if you have Application Credentials defined for the integration or not.

- If __no Application Credentials__ have been defined for the integration, then you will automatically be prompted to enter a new Application Credential for the service you are adding (see [Step 3a - Add Application Credentials](#step-3a---add-application-credentials)).  After adding the new credential and clicking Submit, you will automatically be redirected to the Spotify Authorization Server to authorize the access for the credential (proceed to [Step 4c - Spotify Login](#step-4c---spotify-login)).

- If a __single Application Credential__ has been defined for the integration, then you will automatically be redirected to the Spotify Authorization Server to authorize the access for the credential (proceed to [Step 4c - Spotify Login](#step-4c---spotify-login)).

  > [!WARNING]
  > If you already have a service defined for the credential, then it's configuration options will be re-initialized after you complete the authorization steps.  If you are adding another Spotify user account, then you will first want to create a new Application Credential for the new user service you are adding (see [Step 3a - Add Application Credentials](#step-3a---add-application-credentials)).

- If __multiple Application Credentials__ have been defined for the integration, then you will be prompted to select a credential that will be used to authenticate to the Spotify Authorization Server.  After selecting the credential and clicking Submit, you will automatically be redirected to the Spotify Authorization Server to authorize the access for the credential (proceed to [Step 4b - Select Application Credential](#step-4b---select-application-credential)).

### Step 4b - Select Application Credential

The OAuth Application Credential selection form (see Figure 4b) should be displayed at this point.  This will allow you to select the Application Credential that was defined earlier for the Spotify user you wish to add access for.

Check the button next to the Application Credential item that was previously defined, and click `Submit` to start the Spotify authorization process.

_Figure 4b - Select SpotifyPlus OAuth Credential Form_  
<img src="images/DeviceConfig/AddService_01AppCredentialSelect.png?v01_20250923">  

### Step 4c - Spotify Login

Home Assistant OAuth2 security will now open a secure browser window to the Spotify authorization web-site, prompting you for the Spotify login credentials of the user account to be added (see Figure 4c).  

Note that the Spotify login prompt may be bypassed if you have logged into Spotify before and are using cached credentials.  If that is the case, you will see the Authorization Form instead (see Figure 4d).  If this happens, MAKE SURE that the Spotify user display name is the same Spotify account that you entered Application Credentials for!

Enter the Spotify username credential for the user account being added.  

_Figure 4c - Spotify Login Form_  
<img src="images/DeviceConfig/AddService_02SpotifyLogin.png?v01_20251007">  

It should then re-direct you to enter a two-factor authentication PIN number.

_Figure 4c2 - Spotify Login PIN Form_  
<img src="images/DeviceConfig/AddService_02SpotifyLoginPIN.png?v01_20251007">  

### Step 4d - Spotify Authorization

You should now see an `Allow Spotify to Connect to` response that contains the Spotify Developer Application name that you entered in [Step 2b - Create Application](#step-2b---create-application) for the account that it is associated with.

Verify that the Spotify account logged in is correct (it will display the account avatar and name above the "Not You?" text just above the agreement text).  If that is NOT the correct account, then click the "Not You?" link, which will prompt you to login to Spotify.com with the correct user account.

Click on `Agree` on the Spotify Authorization Access Form (see Figure 4d) to allow Home Assistant to access Spotify resources on behalf of the specified user account.  

_Figure 4d - Spotify Authorization Access Form_  
  <img src="images/DeviceConfig/AddService_03SpotifyAccessApprove.png?v01_20240225">  
  <img src="images/DeviceConfig/AddService_04SpotifyAccessApprove02.png?v01_20240225">  

### Step 4e - Home Assistant Link Account

Click on `Link Account` (see Figure 4e) to allow Home Assistant to link the OAuth2 Application Credential to Spotify.  

> [!IMPORTANT]
> Note the hi-lited URL prefix value in the Figure 4e example (top of the page in the URL); this should match (one of) the Redirect URI value(s) (e.g. `https://my.home-assistant.io/redirect/oauth`) that you entered for the Spotify Developer Application in [Step 2b - Create Application](#step-2b---create-application).  If it does NOT match, then you will need to modify the Spotify Developer Application settings and add it as an allowed Redirect URI value.  Note that you can specify more than one Redirect URI value in the Spotify Developer Application settings.  You can adjust the Spotify Developer Application settings after this step is complete if need be.

> [!IMPORTANT]
> Note the `Your Instance URL` value in the Figure 4e example (toward the bottom); this must exactly match how you access your HA instance from the browser when setting up the integration.  The value should only contain the base url value (no trailing slash, no `/auth/...`, etc).  For example, the value would be `http://homeassistant.local:8123` if accessing from your local network; the value would be `https://haprod.mydomain.com` if accessing from an external provider (e.g. Cloudfare, etc).  You may also need to adjust the `http://` to `https://` if you access your HA instance via Secure Sockets Layer (SSL), or if you access two different HA instances (e.g. Test and Prod) from the same browser.  Note that this value is only relevant at the time of integration installation; you can use either the internal or external url to access HA after the integration install process is complete.  

Click the pencil icon to the right of the `Your Instance URL` value to adjust the entry if necessary.

_Figure 4e - Home Assistant Link Account Form_  
<img src="images/DeviceConfig/AddService_05HALinkAccount.png?v01_20251007">  

The following screen (Figure 4e2) will be displayed if you have to change the `Your Instance URL` value.  Just enter the updated URL value and click the `Update` button.

_Figure 4e2 - Home Assistant Link Account Form - URL Change_  
<img src="images/DeviceConfig/AddService_05HALinkAccount_UrlChange.png?v01_20251007">  

### Step 4f - Verify Results

Verify the result (see Figure 4f) and click on `FINISH` to complete the setup for this user if the addition was successful.

_Figure 4f - Integration Added Form_  
<img src="images/DeviceConfig/AddService_06Success.png?v01_20240225">  

Repeat the [Integration Install](#integration-install) steps for each Spotify user account that needs to be added.

### Resolving OAuth-related Errors
OAuth errors can occur for a number of reasons: Application Credentials are created in error; authenticated credentials do not match the Spotify Developer Application owner; invalid redirect URI specified in the Spotify Developer App settings; etc.

The following topics discuss how to resolve some of the most common errors.

#### OAuth Error - INVALID_CLIENT: Invalid client
This error can occur sometimes when initially installing (or reinstalling) the integration.  I believe it's either due to a malformed Redirect URI value in the Spotify Developer Application details, or when something doesn't get cleaned up correctly during the integration uninstall process.

To fix this, you need to do ALL of the following:
1) verify that the `https://my.home-assistant.io/redirect/oauth` uri is listed in the [Spotify Developer Application](https://developer.spotify.com/dashboard) settings "Redirect URIs" list.  This is an internal url that Home Assistant uses to intercept the OAuth2 request redirect result.  The entry must be listed exactly as it is spelled (case-sensitive), and without the ending slash.  

    If you are using an external provider (Coudfare, DuckDNS, etc) to access your HA instance, then you will need to add an additional `Redirect URI` value that contains your external address.  For example, if you access your HA instance with `https://haprod.mydomain.com`, you will need to add a `Redirect URI` value of `https://haprod.mydomain.com/auth/external/callback`.  That’s the callback Spotify (or your external provider) must use during OAuth authorization.  Note that the `https://my.home-assistant.io/redirect/oauth` entry is still required.

2) Go to the Home Assistant Application Credentials settings (under Settings \ Devices, click on 3 vertical dots menu in upper right and select Application Credentials) and see if it created any OAuth application credentials related to SpotifyPlus (or Spotify if you're installing HA Spotify).  If so, delete them.

3) Open the [Spotify Web Player](https://open.spotify.com) in a new browser window and logout of Spotify.  This will force you into a logon screen the next time you try to authorize the OAuth request.

4) Restart Home Assistant.  After HA is restarted, force a browser refresh to clear any system cache entries.  You might also clear the browser cache as well, to be on the safe side.  HA does some weird things with cache, and it's better to ensure that the cache is fully cleared before trying to reauthenticate the OAuth Application Credentials.

#### OAuth Error - No application_credentials platform for spotifyplus
This error can occur when unexpected HA OAuth installation errors occur.  To be honest, I still do not have a clue on what causes it. I’m thinking it has something to do with the way HA mis-handles OAuth2 related errors which then cause something in the HA internals to get screwed up, but not for sure. This has only happened a handful of times in the life of the integration, but has never happened to me personally. 

Some users have reported success by going to `Settings \ Devices & Services` and just adding the SpotifyPlus integration using the "Add Integration"; it will then prompt you to enter new Application Credentials.

Some users have reported having to remove things manually or restore from a previous backup in order to get it going again.  One user also reported that it was not related to SpotifyPlus, after still having issues after a complete system restore that was taken prior to installing SpotifyPlus.

Per HA internal code, you should see one of the following messages in the HA System Log when you see the `No application_credentials platform for XXXX` error message in a dialog:
- `Integration 'spotifyplus' does not exist: ...`
- `Integration 'spotifyplus' does not provide application_credentials: ...`
- `Integration 'spotifyplus' platform spotifyplus did not implement 'async_get_authorization_server' or 'async_get_auth_implementation'`

I would suggest enabling debug logging for the HA `application_credentials` component, which will log more detailed messages as to why it's failing.  
To enable, add the following to your `configuration.yaml` file:
```
logger:
# Debug HA Application Credentials processing.
#  default: info   # you could also turn on info level debugging for the entire HA instance.
  logs:
    homeassistant.components.application_credentials: debug
```
Save your configuration changes, reboot Home Assistant, then try the same steps you used that caused the `No application_credentials platform for spotifyplus` error.  You can then browse the HA System Log for more details on what led to that message and (hopefully) find an answer.  Search the log for anything related to `spotifyplus` or `authenticate`.

If the above yields no clues, then try turning on debug mode for the complete HA instance.  
To enable, add the following to your `configuration.yaml` file:
```
logger:
  # Debug Home Assistant.
  default: debug
```
Save your configuration changes, reboot Home Assistant, then try the same steps you used that caused the `No application_credentials platform for spotifyplus` error.  You can then browse the HA System Log for more details on what led to that message and (hopefully) find an answer.  Search the log for anything related to `spotifyplus` or `authenticate`.

Note that this will generate a LOT of data to the log, so you don't want to leave it on for very long.  Enable it, run through the steps to create the error message, download the system logs (10,000 lines option), disable it (comment out logger `debug:` line), and reboot HA.

I would also suggest using the [Manual Integration Removal](#remove-integration-manually) instructions to completely remove the integration, then try re-installing starting with the [HACS Installation Instructions](./Installation-Instructions#hacs-installation-instructions).

#### OAuth Error - NGINX Considerations, 500 Internal Server Error

This is a known and very specific Home Assistant + reverse-proxy failure mode, and it shows up exactly as the following when creating Application Credentials (OAuth) behind an NGINX SSL proxy.
```
Config flow could not be loaded: 500 Internal Server Error Server got itself in trouble
```

__What is actually failing__  
Application Credentials flows require HA to:
- Generate an external callback URL
- Match it against one of the following:
  - external_url
  - internal_url
  - forwarded proxy headers
- Serve a config flow websocket + redirect

If HA thinks it is running on HTTP, but the browser is on HTTPS, the config flow crashes with the 500 error code.

__Root causes (one or more usually apply)__  
1) external_url / internal_url not set (most common).  
   Without these, HA guesses — and guesses wrong behind a proxy.

2) Missing or incorrect proxy headers, especially:
  - `X-Forwarded-Proto`
  - `X-Forwarded-For`
  - `Host`

3) `use_x_forwarded_for` / `trusted_proxies` not configured.  
  HA rejects or misinterprets the proxy request.

4) WebSocket upgrade not forwarded.  
  OAuth flows rely on the frontend websocket.

__REQUIRED Home Assistant configuration__  
The following needs to be set in `configuration.yaml` (restart HA required after this change):
```
homeassistant:
  external_url: "https://ha.example.com"
  internal_url: "http://192.168.1.10:8123"
http:
use_x_forwarded_for: true
trusted_proxies:
- 127.0.0.1
- ::1
- 192.168.1.0/24   # adjust for your LAN
```

__REQUIRED NGINX proxy configuration__  
This is the minimum correct block for HA + OAuth:  
```
location / {
    proxy_pass http://127.0.0.1:8123;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;

    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

`X-Forwarded-Proto https` is critical!  
WebSocket headers are mandatory

__If you are using NGINX Proxy Manager__  
Ensure:
- Websockets: ON
- Block Common Exploits: OFF (temporarily for testing)
- Forward Host Header: ON
- SSL set to Full, not Flexible

__How to confirm this is the issue__  
Check `Settings \ System \ Logs`, you’ll usually see one of these:
- Invalid callback URL
- URL scheme mismatch
- Expected https but got http
- Config flow failed to load
- aiohttp.client_exceptions.ClientConnectorError
If yes, then proxy config is the cause.

__Fast workaround (to unblock setup)__  
If you need to create credentials immediately:
- Temporarily access HA directly using `http://192.168.1.10:8123`
- Create the Application Credential
- Switch back to HTTPS proxy
OAuth credentials persist once created.


## Integration Remove

Use the following steps to remove the integration.

### Step 5a - Remove Integration

Go to the [SpotifyPlus Integration Dashboard](http://homeassistant:8123/config/integrations/integration/spotifyplus) page to remove the integration.  This is located under Settings \ Devices & Services \ Spotify Plus.

From the Integration Summary Form (see Figure 5a), click the 3 dots menu next to the service that you want to remove and select the `Delete` menu item.  A confirmation dialog box will be displayed - just click `DELETE` to confirm the action.

_Figure 5a - Integration Remove Confirm Form_  
<img src="images/DeviceConfig/RemoveService_01Integration.png?v01_20240225">   

_Figure 5a2 - Integration Remove Confirm Form_  
<img src="images/DeviceConfig/RemoveService_02Confirm.png?v01_20240225">  

### Step 5b - Remove Application Credential

Home Assistant will also prompt you (see Figure 5b) to remove the Application Credentials associated with the integration.  You can either keep the Application Credentials or delete them.  

I would suggest keeping them if you are going to re-install the integration later, which will save you the process of re-entering them again later.  If you choose to keep them, but decide later that you don't need them, they can still be removed via the [Application Credentials](http://homeassistant.local:8123/config/application_credentials) page.

_Figure 5b - Application Credential Remove Confirm Form_  
<img src="images/DeviceConfig/RemoveService_03ApplicationCredentials.png?v01_20240225">  


### Remove Integration Manually

This section will walk you through how to manually remove the SpotifyPlus integration references from HA internal configurations.  I offer these instructions in the event that something gets screwed up with the HA install / uninstall process, and the integration must be removed (manually) outside of the HA user interface.

> [!WARNING]
> It should only be attempted by experienced users that are confident in manually making changes to HA configuration files and folders.  TO BE CLEAR ... It should not be attempted by novice users or beginners!

> [!WARNING]
> Be careful when editing HA internal storage files and configurations if asked to do so!!! Most of these files are JSON file format, meaning commas and bracket placement are important!  One comma or curly-bracket out of place or missing could cause your system to fail on reboot!  If you have not done so, I highly recommend taking a [backup of your HA system](https://www.home-assistant.io/common-tasks/general#backups) BEFORE performing ANY of the following steps!

Be sure to turn off word wrap if using an editor that supports word wrapping.  Lines can be quite long, but each configuration entry SHOULD be on its own line in most of the files below.  Also watch out for entries that are the last line in a block of curly brackets (e.g. `{` `}`) - if the line you are deleting does not end with a comma, then remove the comma on the line above it after deleting the found entry (JSON formatting).

Ok, enough with the warnings ... let's get to it!

Use the following steps to manually remove the integration.

1) Delete the `spotifyplus` folder from the HA custom components directory.  This directory contains all of the files and sub-directories that were installed via HACS (or manually) for the SpotifyPlus integration.
   
    Location: `<config>/custom_components/spotifyplus`  

2) Verify there are no SpotifyPlus entries in the HA Application Credentials configuration file.  This file contains OAuth2 Application Credentials that have been defined via the UI.  If there are any entries in this file for `"domain": "spotifyplus"` then remove them.  
   
    Location: `<config>/.storage/application_credentials`  
    Note that the `.storage` directory could be hidden from view.

    In this example, I have 2 application credentials stored; one for the HA Spotify integration (e.g. `"domain": "spotify"`) and one for the SpotifyPlus integration (e.g. `"domain": "spotifyplus"`).  

    __Pre-update__
    ```
    {
      "version": 1,
      "minor_version": 1,
      "key": "application_credentials",
      "data": {
        "items": [
          {
            "id": "spotify_xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
            "domain": "spotify",
            "client_id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
            "client_secret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
            "name": "Todd L Premium"
          },
          {
            "id": "spotifyplus_xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
            "domain": "spotifyplus",
            "client_id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
            "client_secret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
            "name": "Todd L Premium"
          }
        ]
      }
    }  
    ```   
    __Post-update__
    ```
    {
      "version": 1,
      "minor_version": 1,
      "key": "application_credentials",
      "data": {
        "items": [
          {
            "id": "spotify_xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
            "domain": "spotify",
            "client_id": "xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
            "client_secret": "xxxxxxxxxxxxxxxxxxxxxxxxxxxx",
            "name": "Todd L Premium"
          }
        ]
      }
    }  
    ```   

3) Verify there are no SpotifyPlus entries in the HA Core Config Entries configuration file.  This file contains HA core configuration data for each component installed in HA.  
  
    Location: `<config>/.storage/core.config_entries`  

    Remove any lines in this file that contain any of the following phrases:
    - `"domain":"spotifyplus"`
    - `"auth_implementation":"spotifyplus_`

3) Verify there are no SpotifyPlus entries in the HA Core Device Registry configuration file.  This file contains HA device registration data.  

    Location: `<config>/.storage/core.device_registry`  

    Remove any lines in this file that contain any of the following phrases:
    - `"configuration_url":"homeassistant://hacs/repository` and `"name":"SpotifyPlus"`

4) Verify there are no SpotifyPlus entries in the HA Core Entity Registry configuration file.  This file contains HA entity registration data.  This will contain entity data for anything that relates to SpotifyPlus (media players, scripts, automations, etc).  There could be quite a few entries in here related to SpotifyPlus.  

    Location: `<config>/.storage/core.entity_registry`  

    Remove any lines in this file that contain any of the following phrases:
    - `"entity_id":"media_player.spotifyplus_t`

    Note that you don't have to remove them all if you think you will be re-installing the integration.  If that is the case, then I would only remove the `media_player.spotifyplus_` entries.  This will prevent new entities being added with different entitiy names (e.g. `media_player.spotifyplus_x_2`), which will invalidate any script / automation references.

5) Verify there are no SpotifyPlus entries in the HACS data configuration file.  This file contains HACS Repository configuration data.

    Location: `<config>/.storage/hacs.data`  

    Remove the HACS repository definition for any blocks that contain the following phrase:
    - `"name": "SpotifyPlus",`

    Note there are multiple lines that need to be removed for 1 HACS repository entry.  

    __Pre-update__
    ```
      {
        "id": "277201070",
        "full_name": "toreamun/amshan-homeassistant"
      },
      {
        "id": "763230666",
        "repository_manifest": {
          "name": "SpotifyPlus",
          "filename": "spotifyplus.zip",
          "hide_default_branch": true,
          "homeassistant": "2023.8.0",
          "render_readme": true,
          "zip_release": true,
          "persistent_directory": "data"
        },
        "full_name": "thlucas1/homeassistantcomponent_spotifyplus",
        "authors": [
          "@thlucas1"
        ],
        "category": "integration",
        "description": "Home Assistant integration for Spotify Player control, services, and soundtouchplus integration support.",
        "domain": "spotifyplus",
        "downloads": 20,
        "etag_repository": "W/\"382bf90507780c77b5743226417e6e741a45b8ca97bc6c6f3a7bd37032fd613b\"",
        "last_updated": "2025-09-23T21:29:39Z",
        "stargazers_count": 148,
        "topics": [
          "home-assistant-component",
          "home-assistant-integration",
          "python3",
          "soundtouchplus",
          "spotify"
        ],
        "installed_commit": "72f9167",
        "installed": true,
        "last_commit": "72f9167",
        "last_version": "v1.0.164",
        "manifest_name": "SpotifyPlus",
        "releases": true,
        "version_installed": "v1.0.164",
        "last_fetched": 1758675624.87567
      },
      {
        "id": "461906076",
        "full_name": "markvader/ha-rpi_rf"
      },
    ```
    __Post-update__
    ```
      {
        "id": "277201070",
        "full_name": "toreamun/amshan-homeassistant"
      },
      {
        "id": "461906076",
        "full_name": "markvader/ha-rpi_rf"
      },
    ```

6) Verify there are no SpotifyPlus entries in the HACS repository configuration file.  This file contains HACS Repository registration data.

    Location: `<config>/.storage/hacs.repositories`  

    Remove the HACS repository definition for any blocks that contain the following phrase:
    - `"name": "SpotifyPlus",`

    Note there are multiple lines that need to be removed for 1 HACS repository entry.  

    __Pre-update__
    ```
    ...
        "p1",
        "smart-meter",
        "tibberpulse"
      ],
      "last_fetched": 1759437415.762593
    },
    "763230666": {
      "repository_manifest": {
        "name": "SpotifyPlus",
        "filename": "spotifyplus.zip",
        "hide_default_branch": true,
        "homeassistant": "2023.8.0",
        "render_readme": true,
        "zip_release": true,
        "persistent_directory": "data"
      },
      "full_name": "thlucas1/homeassistantcomponent_spotifyplus",
      "authors": [
        "@thlucas1"
      ],
      "category": "integration",
      "description": "Home Assistant integration for Spotify Player control, services, and soundtouchplus integration support.",
      "domain": "spotifyplus",
      "downloads": 20,
      "etag_repository": "W/\"382bf90507780c77b5743226417e6e741a45b8ca97bc6c6f3a7bd37032fd613b\"",
      "last_updated": "2025-09-23T21:29:39Z",
      "stargazers_count": 148,
      "topics": [
        "home-assistant-component",
        "home-assistant-integration",
        "python3",
        "soundtouchplus",
        "spotify"
      ],
      "installed_commit": "72f9167",
      "installed": true,
      "last_commit": "72f9167",
      "last_version": "v1.0.164",
      "manifest_name": "SpotifyPlus",
      "releases": true,
      "version_installed": "v1.0.164",
      "last_fetched": 1758675624.87567
    },
    "461906076": {
      "repository_manifest": {},
      "full_name": "markvader/ha-rpi_rf",
      "category": "integration",
      "description": "Home Assistant Raspberry Pi GPIO RF Integration",
      ...
    ```
    __Post-update__
    ```
    ...
        "p1",
        "smart-meter",
        "tibberpulse"
      ],
      "last_fetched": 1759437415.762593
    },
    "461906076": {
      "repository_manifest": {},
      "full_name": "markvader/ha-rpi_rf",
      "category": "integration",
      "description": "Home Assistant Raspberry Pi GPIO RF Integration",
      ...
    ```

7) Clear your browser cache, and remove any cookies for your Home Assistant url (e.g. `homeassistant.local`) as well as the `home-assistant.io` cookie.
    > [!WARNING]
    > Do not skip this step!!!  HA utilizes heavy caching for its front-end processing; failure to clear the cache could cause old references to still be used!

8) Reboot Home Assistant.
    > [!WARNING]
    > Do not skip this step!!!

This completes the Manually Removing Integration Details section.


## Integration Options

The SpotifyPlus Service Options Forms allow you to customize various aspects of the integration.  Adjust the settings to your taste.  The integration options span 2 different dialog forms, as there are quite a few options that are customizable.

Integration options can be found under the Home Assistant `Settings \ Devices & Services` menu, then click on the `SpotifyPlus` integration.  The integration services screen looks like this (note that I have 2 SpotifyPlus service instances listed):

<img src="images/DeviceConfig/IntegrationOptions.png?v01_20250415b">  

You then click on the `Configure` button next to the service whose options you want to adjust.

### Integration Options - Basic

The Basic Options Form (Figure 6a) allows you to customize basic functionality of the integration.  Adjust the settings to your taste.  Click the `Next` button once you are finished to advance to the next options form, or the `X` button at the top right to cancel without saving.

_Figure 6a - SpotifyPlus Service Basic Options Form_  

<img src="images/DeviceConfig/ServiceOptions_01_options_basic.png?v01_20250425">   
  
The following fields are available for this form:

### Default Player Device ID
This option contains the Device Name and ID of the Spotify Connect device that will be used to play content when ANY of the following conditions are met:
* when there is no active device.
* when the default player device id (e.g. `*`) is specified for a service that requires a device id parameter (e.g. play, pause, transfer playback, etc).  
* when the media player is initially powered on; in this case, the active player is transferred to the specified default player device id if there is no previously selected source.

A dropdown list of Spotify Connect device id's (gathered when the options form is opened) are displayed to select an entry from.  If you don't see your desired device id in the list, then start playing some Spotify content on the device of choice, and close / re-open the configuration options; the desired device should then be present.  

Select an item from the dropdown list to set the default player for the specified integration.  If no selection is made, then the previously active player will be used.  If no player is active, then the player command will probably fail as there will be no active device.  

You may also enter a default player device name manually, which is handy for devices that change their device id without notice.

__Static Device ID's__  
Some Spotify Connect capable devices retain the same device id for the life of the device (e.g. static / does not change).  For example, the Bose SoundTouch line of speakers utilize the same Spotify Connect Player device id, even between power cycles.  Static device id's are the best choice when assigning a default player device id.  

__Dynamic Device ID's__  
Some Spotify Connect capable devices retain the device id for the life of the session (e.g. dynamic / will change frequently).  For example, web and mobile based players as well as Google Cast devices will create a new device id when establishing a new session to Spotify Connect.  This is why dynamic device id's are not a good choice when assigning a default player device id - they will not exist when you need them.

__Disappearing Device ID's__  
Regardless of whether you have a dynamic or static device id, the device id WILL disappear from the Spotify Web API available device list once the session or application has been shut down or a period of inactivity has passed (e.g. approximately 10 minutes).  In this case, you need a way of "waking up" the device so that it is re-discovered by the Spotify Web API as an available device.  You can utilize the SpoytifyPlus [Turn On Script](#turn-on-script) configuration option to accomplish this.

### Hide Source List Devices
This option allows you to specify a list of device names / id's (semi-colon delimited) that will be hidden from the HA media player UI source list.  The device names / id's listed here will not be displayed in the HA media player UI `source_list` attribute of device names.  Note that hidden device names / id's are still accessible via the various integration custom service calls though.  

The device names / id's can be specified case-insensitive (e.g. "bose-st10-1" and "Bose-ST10-1" specify the same device), and have leading / trailing spaces; all comparisons are done with lower-case, and leading / trailing spaces removed.

This option was introduced with integration v1.0.47.

### Turn On Script
This option allows you to specify a script that will be executed when a `turn_on` service request is made to power on the integration.  The script can be used to prepare the audio output device(s) (e.g. speaker, AV receiver, etc) for playing Spotify Connect Player content.  For example, you could have a script that performs the following actions:
- turn on AV receiver.
- switch AV receiver input to AUX 1.
- issue a `media_player.select_source` service call to activate a source on the device (e.g. force the device to be re-discovered by the Spotify Web API as an available device).
- issue a call to service `spotifyplus.player_transfer_playback` to transfer Spotify Player playback to the device.

The script is executed syncronously, which means the integration will wait until the script ends before proceeding with other power-related events.  Any changes to the script take effect immediately - you do not need to restart HA for script changes.

The script configuration option is optional - you don't have to select a script.  If your device or audio equipment does not require any preparation steps to play output then leave the option blank.

#### Turn On Script Example - Bose SoundTouch Speaker
I use the following to prepare my Bose SoundTouch speaker for playing Spotify content.
```
alias: SpotifyPlus Todd L - Turn On
sequence:
  - service: spotifyplus.player_transfer_playback
    data:
      entity_id: media_player.spotifyplus_john_s
      device_id: "*"
      play: true
    enabled: true
    alias: >-
      Transfer Spotify Playback to Bose SoundTouch device.
mode: single
icon: mdi:power
```

### Turn Off Script
This option allows you to specify a script that will be executed when a `turn_off` service request is made to power off the integration.  The script can be used to shut down the audio output device(s) (e.g. speaker, AV receiver, etc) after playing Spotify Connect Player content.  For example, you could have a script that performs the following actions:
- turn off AV receiver.
- turn off speaker device.

The script is executed syncronously, which means the integration will wait until the script ends before proceeding with other power-related events.  Any changes to the script take effect immediately - you do not need to restart HA for script changes.

The script configuration option is optional - you don't have to select a script.  If your audio equipment does not require any shutdown steps after playing output then leave the option blank.

#### Turn Off Script Example - Bose SoundTouch Speaker
I use the following to power down Bose SoundTouch speaker after playing Spotify content.
```
alias: SpotifyPlus Todd L - Turn Off
sequence:
  - service: media_player.turn_off
    target:
      entity_id:
        - media_player.bose_st10_1
    data: {}
mode: single
icon: mdi:power
```

### Spotify Polling Scan Interval
This option specifies the polling scan interval (in seconds) used to query Spotify Player playstate.  Value entered must be in the range of 4 to 60 (seconds).  If not specified, the polling interval is set to 30 seconds.  It is highly recommended that you use the default value (e.g. 30 seconds) for this option; use a lower value (e.g. 5 seconds) if you control the Spotify Player from another application besides Home Assistant (e.g. Spotify Mobile) and want Home Assistant to recognize Spotify Player state changes faster.

A higher value equates to slower detection of Spotify player updates made outside of Home Assistant, but also decreases network bandwidth.  As an example, let's say you set the value to 30 seconds.  This would generate 2,880 requests per day to the Spotify Web API for player updates (e.g. 2 requests per minute; 120 requests per hour; 2,880 requests per day).

A lower value equates to faster detection of Spotify player updates made outside of Home Assistant, but also increases network bandwidth.  It could also get you [rate-limited by Spotify](https://developer.spotify.com/documentation/web-api/concepts/rate-limits), depending on how much other data you are retrieving via the Spotify Web API.  As an example, let's say you set the polling scan interval to 5 seconds.  This would generate 17,280 requests per day to the Spotify Web API for player updates (e.g. 12 requests per minute; 720 requests per hour; 17,280 requests per day).

> [!NOTE]
> The Spotify Web API will not be polled when the media player is turned off - this is by design. It reduces traffic on your local network, as well as the extra load placed on [Spotify Web API](https://developer.spotify.com/documentation/web-api) servers (and your Home Assistant instance) that service the polling request.

### Always On
This option will keep the player in an "always on" state, similar to the HA Spotify integration.

If enabled, the TURN_ON / TURN_OFF features of the media player are disabled and the corresponding `turn_on` / `turn_off` services cannot be called.  The Spotify Web API will also be constantly polled for updates to the player.

If disabled (default), the TURN_ON / TURN_OFF features of the media player are enabled and the corresponding `turn_on` / `turn_off` services may be called.  The Spotify Web API will only be polled when the player state is not set to OFF (e.g. ON, PLAYING, IDLE, etc).

This option was introduced with integration v1.0.85.

### Auto Pause on Turn OFF
This option will automatically pause the Spotify Player when the media player is turned off.

If enabled (default), a pause command is sent to the Spotify Web API to pause the player when the integration is turned off.

If disabled, no commands are sent to the Spotify Web API to pause the player; Spotify will continue playing on the selected device until you pause / stop the player via an external player (e.g. Spotify Mobile, web, desktop, etc). Note that you cannot pause the player via an HA service call, as that will automatically turn the player back on.

This option is only relevant if the player TURN_ON / TURN_OFF features are enabled.

This option was introduced with integration v1.0.113.

### Auto Resume on Turn ON
This option will automatically resume the Spotify Player when the media player is turned on.

If enabled (default), a resume command is sent to the Spotify Web API to resume the player when the integration is turned on.

If disabled, no commands are sent to the Spotify Web API to resume the player.

Note that this option is ignored for Google Chromecast devices, as they must always resume play when activated. This is because Chromecast devices do not use the Spotify Connect Zeroconf protocol to control the device. They use the Google Cast protocol, which involves sending a cast message to the device, which then starts a Spotify embedded client app on the device that will then control the player. The cast protocol requires that you resume play within a specified number of seconds on the selected device, otherwise the Spotify embedded client app times out and the activation of the device fails. The disabling of the resume play will work fine for other Spotify Connect Zeroconf device types (e.g. Sonos, Bose, Denon, etc).

This option is only relevant if the player TURN_ON / TURN_OFF features are enabled.

This option was introduced with integration v1.0.113.

### Auto Select Source on Turn ON
This option will automatically select the source device to transfer playback to (True) or not (False) when the media player is turned on.

If enabled (default), the source is automatically selected from the following order:
- Source at power on, if there is one (set in source_select if powered off).
- Currently active Spotify Player source as determined by Spotify Web API PlayerState, if there is one.
- Source at last power off, if there is one.
- SpotifyPlus configuration option default device, if there is one.
- otherwise, source will not be set!

If disabled, the source will be obtained from Spotify Player Playback state active device name / id.  If there is no active Spotify Player device, then a source will not be selected.

This option is only relevant if the player TURN_ON / TURN_OFF features are enabled.

This option was introduced with integration v1.0.116.

### Integration Options - Player

The Player Options Form (Figure 6b) allows you to customize Spotify Connect Player functionality of the integration.  Adjust the settings to your taste.  Click the `Save` button once you are finished to save your changes, or the `X` button at the top left to cancel without saving.

_Figure 6b - SpotifyPlus Service Player Options Form_  

<img src="images/DeviceConfig/ServiceOptions_02_options_player.png?v01_20250712">   
  
The following fields are available for this form:

### Spotify Connect Device LoginId
This option contains the Spotify Connect canonical login ID (e.g. `3758dfdsfjk435hjk6k79lm0n3c4`, `1257898300`, etc) used to login to a Spotify Connect device.  If specified, this MUST be the canonical equivalent value of the `spotifyConnectUsername` value.  Note that for some Spotify accounts, the LoginId and Username values are the same.  Not sure why that is, as it's a Spotify internals kind of thing.

If not specified, this option will default to the loginId of the user profile that is established from the Spotify OAuth2 Authorization token.  

The LoginId value can easily be found using the Spotify Developer Web portal, using the [Get Current Users profile](https://developer.spotify.com/documentation/web-api/reference/get-current-users-profile) service.  Click on the `Try It` button, then find the `id` response value.

This option is required when activating Spotify Connect devices (including `librespot`).

### Spotify Connect Device Username
This option contains the Spotify Connect user name (e.g. `yourusername@mail.com`) used to login to a Spotify Connect device.  This MUST match the account name (or one of them) that was used to configure Spotify Connect on a manufacturer device. Note that for some Spotify accounts, the LoginId and Username values are the same.  Not sure why that is, as it's a Spotify internals kind of thing.

This option is required when activating Spotify Connect devices that utilize a user-id and password authorization parameters.

This option is not required when activating Spotify Connect devices that utilize the `librespot` application.

### Spotify Connect Device Password
This option contains the Spotify Connect password used to login to a Spotify Connect device.

This option is required when activating Spotify Connect devices that utilize a user-id and password authorization parameters.

This option is not required when activating Spotify Connect devices that utilize the `librespot` application.

Note that if you don't have a password setup for your Spotify account (e.g. you utilize the "Continue with Google" or other non-password methods for login), then you will need to define a "device password" in order to use the ZeroConf Connect service; use the [Spotify Set Device Password](https://www.spotify.com/uk/account/set-device-password/) page to define a device password.  You will then use your Spotify username and the device password as your 
Spotify Connect credentials.


## Integration Debugging
Sometimes it is necessary to provide debug logs in order to diagnose a problem.  In these instances, the developer will ask you to turn on debugging while you run through steps to reproduce the problem.  This will generate a file of log entries that the developer can diagnose and try to figure out the problem.

Note that debugging consumes extra resources and should be disabled after problem diagnosis is complete.  It can also increase response times, as well as slow the UI experience down.  It should only be enabled when absolutely necessary.

Basic debugging can be enabled / disabled via the Home Assistant integration services page.  Integration options can be found under the Home Assistant `Settings \ Devices & Services` menu, then click on the `SpotifyPlus` integration.  The integration services page looks like this (note that I have 2 SpotifyPlus service instances listed).

_Integration Services Page_
<img src="images/DeviceConfig/IntegrationOptions.png?v01_20250415b">  

### Integration Debugging - Enable

From the integration services page (see above), click on the `Enable debug logging` in the left-hand menu to enable debugging.  

The integration must be reloaded in order to capture its full state, as there are quite a few things that happen in the initialization phase that can affect functionality later.  To reload, click the 3 dots menu next to the desired integration service entry, and click `Reload` to force the service instance to restart.  You can also restart HA if you wish (reload service is faster though).

Debug messages will then be written to the Home Assistant system log, with a log message type of `[DEBUG]`.  Generated messages will look similar (but not exactly like) the following:
```
2025-04-15 10:58:41.363 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': Component async_setup_entry is creating SpotifyClient instance
2025-04-15 10:58:41.367 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': Component async_setup_entry is setting SpotifyClient AuthToken from OAuth2 session token
2025-04-15 10:58:43.977 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': Component async_setup_entry is creating the media player platform instance data object
2025-04-15 10:58:43.978 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': Component async_setup_entry is forwarding configuration entry setups to create the individual media player platforms
2025-04-15 10:58:43.987 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': MediaPlayer async_setup_entry is creating the SpotifyMediaPlayer instance
2025-04-15 10:58:43.996 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': MediaPlayer is setting supported features for Spotify Premium user
2025-04-15 10:58:43.996 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': MediaPlayer device polling is being enabled, as the device does not support websockets
2025-04-15 10:58:44.014 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': MediaPlayer async_setup_entry is adding SpotifyMediaPlayer instance entities to Home Assistant
2025-04-15 10:58:44.014 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': MediaPlayer async_setup_entry is storing the SpotifyMediaPlayer reference to hass.data[DOMAIN]
2025-04-15 10:58:44.015 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': MediaPlayer async_setup_entry complete
2025-04-15 10:58:44.038 DEBUG (MainThread) [custom_components.spotifyplus] 'SpotifyPlus Username': Component async_setup_entry is complete
... <truncated for brevity>
```

### Integration Debugging - Disable

From the integration services page (see above), click on the `Disable debug logging` in the left-hand menu to enable debugging.  Home Assistant will then generate a debug log file and prompt you for a location to save the log file to.  You can then forward this file on to the developer for diagnosis.

Be careful about attaching any log files to public internet forums!  Sometimes log files can contain confidential information about your environment that you don't want others to know (ip addresses, MAC information, user credentials, etc).

Finally, the integration must be reloaded in order to fully release debugging resources.  To reload, click the 3 dots menu next to the desired integration service entry, and click `Reload` to force the service instance to restart.  You can also restart HA if you wish (reload service is faster though).


## Integration Log Filtering
The SpotifyPlus integration expects a response from Spotify within 1 second.  It should be noted that SpotifyPlus does not call the Spotify Web API every second, but it can call the Spotify Web API every second for 8-10 consecutive seconds in certain scenarios.  

There are times when the Spotify Web API services become overloaded by circumstances beyond our control, and are subsequently sluggish to respond.  In those times, Home Assistant will detect that the SpotifyPlus integration has not responded within the expected 1 second timeframe (because it's waiting on Spotify Web API to return a response).  A System Log warning message is issued when this happens, which will look like the following:

```
2024-07-21 09:37:04.778 WARNING (MainThread) [homeassistant.components.media_player] Updating spotifyplus media_player took longer than the scheduled update interval 0:00:01

2025-10-26 14:22:14.024 WARNING (MainThread) [homeassistant.helpers.entity] Updating state for media_player.spotifyplus_todd_l (<class 'custom_components.spotifyplus.media_player.SpotifyMediaPlayer'>) took 3.595 seconds. Please create a bug report at https://github.com/thlucas1/homeassistantcomponent_spotifyplus/issues
```

To avoid numerous duplicated log messages, it is recommended that you add the following to your `configuration.yaml` to filter out these warning messages:

```
logger:
  filters:
    # filter spotifyplus media_player log warnings for lengthy Spotify responses.
    homeassistant.components.media_player:
      - "Updating spotifyplus media_player took longer than the scheduled update interval"
    homeassistant.helpers.entity:
      - "Updating state for media_player.spotifyplus_"
```


## Google Chromecast Device Support
You can ignore this section if you don't utilize Google Chromecast devices.

As of v1.0.86, the integration supports Spotify Connect devices that are hosted by Google Chromecast devices.  This includes transferring playback to idle Chromecast devices, media control (pause, resume, volume changes, etc), as well as supporting multiple Spotify user accounts.  

Note that the device must still be discoverable via Zeroconf / MDNS advertisement in order to be detected (even if it's idle).  If the device is physically powered off, it will NOT be detected.

Use the [Spotify Desktop Player Authentication Configuration](#spotify-desktop-player-authentication-configuration) instructions to enable this functionality.


## Spotify Soloist Device Support
You can ignore this section if you don't utilize Spotify Soloist devices.

As of v1.0.306, the integration supports Spotify Connect devices that are hosted by Google Chromecast devices.  This includes transferring playback to idle / unpaired Soloist devices, media control (pause, resume, volume changes, etc), as well as supporting multiple Spotify user accounts.  

Note that the device must still be discoverable via Zeroconf / MDNS advertisement in order to be detected (even if it's idle).  If the device is physically powered off, it will NOT be detected.

Use the [Spotify Desktop Player Authentication Configuration](#spotify-desktop-player-authentication-configuration) instructions to enable this functionality.


## Spotify Desktop Player Authentication Configuration
The SpotifyPlus integration uses OAuth2 secure token processing for Spotify Connect devices that require it.  There are more and more devices using this type of token processing, especially after Spotify developers made their July 2026 changes.  Prior to that, only Sonos,Google Chromecast, and Soloist devices utilized this type of token authorization for Spotify Connect authentication.  

In order to accommodate this authentication type, you need to authorize the Spotify Desktop Application for access to your Spotify account via the Spotify Authorization URL.  This will create an OAuth2 authorization access token, which can then be used by SpotifyPlus to authenticate to the device.  This process only needs to be performed once (or when you change your Spotify password), as it will automatically refresh the access token when it expires.

I have created a Python Script to do this for you, but it has to be executed (by you) on your local desktop.  It will open a default browser window and have you authorize the "Allow Spotify to connect to: Spotify for Desktop" request.  You may be prompted to login as part of the authorization if you have not logged in using your desktop before.  It should not matter what operating system you use to execute the script (e.g. Windows, Mac OS, Linux), just as long as it's a desktop and has a default browser available; that said, I have only tested this on Windows, so reach out if you have issues.  Also if using Windows, you will want to use an Administrator MS-DOS Console window - some users have reported failures to run the script when using non-administrator MS-DOS console.

You will need to repeat the python script execution process for each Spotify User account that you will be using with the HA SpotifyPlus integration.

It is important to note that your Spotify login credentials are NOT saved as part of this process; only the token information returned by the Spotify OAuth2 authorization server is stored in the SpotifyPlus Token Cache File.  This file will then be moved to your Home Assistant server once you have authorized all Spotify Login ID's that are used with SpotifyPlus.

To be clear, this is an inconvenient work-around for this issue; but after much trial and error, this is the only way that I could find to do this.  I would much prefer to just login to Spotify using the supplied username and password, but it seems that Spotify is transitioning away from username / password authentication to using OAuth2 authorization for third-party apps.

The following behavior will occur if the authentication configuration is not completed:  
- For Sonos devices, the Sonos Local Queue will be used for playing content; the content playing on the local queue will not be reflected in the Spotify Web API since it's considered a restricted device.
- SpotifyPlus will not be able to activate Google Chromecast devices.
- SpotifyPlus will not be able to activate Spotify Connect devices that were previously activated with a Spotify username and password credentials.

#### Requirements
- [SpotifyPlus integration (>= 1.0.65) is installed](Device-Configuration-Options#pre-installation-requirements) and properly configured.  
- the device in question natively supports the Spotify Connect ZeroConf API and utilizes the `authorization_code` or `accesstoken` token types.
- It is recommended that you assign static ip addresses (via router DHCP reservation) to each of your Spotify Connect devices if you have not done so already.
- ensure you have the Spotify Connect Device [Username](./Device-Configuration-Options#spotify-connect-device-username), [Password](./Device-Configuration-Options#spotify-connect-device-password), and [LoginId](./Device-Configuration-Options#spotify-connect-device-loginid) values set.
- Python version 3.11 or greater installed.
- Knowledge of how to run a Python script.
- [Spotify Developer App](https://developer.spotify.com/dashboard) needs to contain the `http://127.0.0.1:8080/` redirect uri value.

#### Python Environment Setup Instructions
Use any of the following operating-specific instructions to create a new virtual environment for Python on your machine.  This assumes that you already have Python 3.11 (or greater) installed and configured correctly.  Note that the script requires Python 3.11 or greater.  

If you are new to Python, have a look at the [Installing Python from python.org](https://pythontest.com/python/installing-python-3-11/) tutorial on the pythontest.com web-site.

##### Windows
1) open a new MS-DOS Command window (e.g. cmd.exe) using Administrator privileges. 
> [!NOTE]
> Be sure to use an Administrator console window; Some users have reported failure using a non-administrator console.  
2) execute the following command to create a new temporary directory:  
  -> `md tokengen`  
3) execute the following command to switch to the temporary directory:  
  -> `cd tokengen`  
4) execute the following command to create a new Python virtual environment.  This allows us to install temporary packages, so that they are not installed to your permanent Python environment.  Change the `-3.11` to whatever version of Python you have installed.  
  -> `py -3.11 -m venv ./env`  
5) execute the following command to switch to the virtual environment.  
  -> `env\Scripts\activate.bat`  
6) execute the following to install script requirements to the virtual environment.  
  -> `pip install spotifywebapipython -U`  
  -> `pip install lxml`  
7) proceed to the [Token Creation Instructions](#token-creation-instructions).

##### MacOS, CentOS7, Debian, etc
Assumes `pyenv` is installed.
1) open a new Terminal window.
2) execute the following command to create a new temporary directory:  
  -> `mkdir tokengen`
3) execute the following command to switch to the temporary directory:  
  -> `cd tokengen`
4) execute the following commands to create a new Python virtual environment.  This allows us to install temporary packages, so that they are not installed to your permanent Python environment.  
  -> `pyenv install 3.11`       (optional - installs python 3.11 if not present)  
  -> `pyenv local 3.11`         (switch local context to python version 3.11)  
  -> `python -m venv ./env`     (creates `env` virtual environment)  
5) execute the following command to switch to the virtual environment.  
  -> `source env/bin/activate`  
6) execute the following to install script requirements to the virtual environment.  
  -> `pip install spotifywebapipython -U`  
  -> `pip install lxml`  
7) proceed to the [Token Creation Instructions](#token-creation-instructions).

#### Token Creation Instructions
Prior to downloading the python script, ensure you have followed the instructions in the [Python Environment Setup Instructions](#python-environment-setup-instructions) section of this document.  There were also updates made to the `spotifywebapipython` library, which are required to be in place before executing the token generator script; make sure you execute the `pip install spotifywebapipython -U` command to update the python library to the latest version.

1) Download the [SpotifyPlus OAuth2 Authorization Token Updater for Spotify](https://github.com/thlucas1/SpotifyWebApiPython/blob/master/docs/include/samplecode/ZeroconfConnect/AuthTokenGenerator.py) Python script to your temporary directory.  Ensure that you do not rename the script to a common Python class name or reserved word (e.g. "token.py"), as it will cause issues when running the script.  It's best to leave the name as `AuthTokenGenerator.py`.  __Also ensure you download the latest version of the script if it's been more than a few days since you ran it, as it could have changed!__

> [!NOTE]
> Steps 2 thru 5 are optional, and should only be used if instructed to do so by the integration author.  Proceed to step 6 by default.

2) Open the script in your editor of choice (e.g. Notepad, etc).

3) Modify the `tokenProfileId` variable; change the `YourSpotifyLoginId` value to your Spotify Login ID value (in canonical format).  This value can be found by using the [Get Current Users Profile](https://developer.spotify.com/documentation/web-api/reference/get-current-users-profile) Spotify Developer web-site page to retrieve the `id` value via the "Try It" functionality.  This value should look something like `smedjan` or `3758dfdsfjk435hjk6k79lm0n3c4`.

4) Note the value of the `tokenStorageFile` variable.  This variable contains the name of the Token Cache File (e.g. `spotifyplus_tokens.json`), and will contain the token(s) that are generated by this process.  This file will be created in the current directory from where the script is ran.

5) Save script changes and exit the editor.

6) Open a new default browser window to [Spotify Web](https://open.spotify.com/) and log out of Spotify.  The log out option can be found by clicking on your profile icon in the upper-right, and selecting `Log Out`.  This will log the current user out of Spotify, and will force a re-login to occur when the script is ran.  This will ensure that you are prompted for the correct Spotify Credentials, and that the access token is generated for the correct user when adding multiple Spotify accounts.

7) Execute the python script from the open command window that has the Python Virtual Environment activated (see Steps 1 and 5 of the [Python Environment Setup Instructions](#python-environment-setup-instructions)).

   Use the following command to execute the python script:
  -> `python AuthTokenGenerator.py`  

    Follow the prompts in the script console log.

    Eventually, your default browser should open presenting you with a form (see Figure 7a) that will prompt you to authorize the access.  It should prompt you to login to Spotify first, if you completed the Spotify Logout step above.
    
    _Figure 7a - Authorize Spotify for Desktop Request_  
    <img src="images/DeviceConfig/Spotify_AuthTokenGenerator_Sonos_01.png?v01_20250105">

    Verify that the Spotify account logged in is you (it will display your account avatar and name above the `Not You?` text just above the green `Continue to the app` button.  If that is NOT your account, then click the `Not You?` link, which will prompt you to login to Spotify.com.

    Click on the green `Continue to the app` button to authorize the access.  
    
    You can then close the browser window (or tab) when prompted to do so (see Figure 7b).

    _Figure 7b - Authorize Spotify for Desktop Response_  
    <img src="images/DeviceConfig/Spotify_AuthTokenGenerator_Sonos_02.png?v01_20250105">

    Follow the prompts in the script console log.

8) If you only have one Spotify account that will be used with SpotifyPlus, then proceed to step 9.  

   If you have other Spotify accounts to add, then repeat steps 2-7 for each Spotify Login ID that will be used with SpotifyPlus.  The Token Cache file will contain the access tokens for ALL Spotify accounts that are to be used with SpotifyPlus once you have completed the steps for each account.

9) Once the access token(s) have been created, copy the Token Cache File (e.g. `spotifyplus_tokens.json`) from the script current directory to your Home Assistant server configuration directory that contains persistent storage data (e.g. `.storage`).  Note that the storage directory could be hidden from view.

    Use the [How to find the HA configuration directory](https://www.home-assistant.io/docs/configuration#to-find-the-configuration-directory) instructions for how to locate the Home Assistant configuration directory, then the `.storage` directory will be located beneath it.  Here are a few examples of where that may be located on your installation of HA:
    - Home Assistant Operating System (config directory of the installation)  
      `/config/.storage/`
    - Home Assistant Container (config directory that you mounted in your container)  
      `/mnt/data/supervisor/homeassistant/.storage/`
    - Home Assistant Core (config directory passed to the `hass` command)  
      `~/.homeassistant/.storage/`

    Please note that file paths are case-sensitive on some operating systems.

    There are a number of ways to copy the Token Cache File to the Home Assistant server configuration directory.  Here are a few options:

    - via SSH and `nano`.  Check out [this tutorial](https://help.dreamhost.com/hc/en-us/articles/115006413028-Creating-and-editing-a-file-via-SSH) for more information. 
    - via network share.  I do everything on Windows 11, then simply map a drive share to my HA config path; from there it's a simple drag and drop file copy.  Check out [this tutorial](https://smarthomecircle.com/easily-share-files-with-home-assistant-using-samba-share) for how to install and configure SMB (Samba) shares to the HA OS instance.  Be sure to enable `View Hidden Files and Folders` if you want access to the `.storage` location.
    - Home Assistant File Editor add-on.  Check out [this link](https://github.com/home-assistant/addons/blob/master/configurator/README.md) for more information.  Also be sure to [enable access to the `.storage` hidden directory location](https://cln.io/blog/home-assistant-show-reveal-access-the-storage-folder-in-the-file-editor/) in the `config` folder.

10) The process should now be complete.  You do not have to reboot Home Assistant for these changes to take effect.

#### Token Cache File Format
The Token Cache File (e.g. `spotifyplus_tokens.json`) contains authorization tokens for ALL users, with each user token specified as a different key in the file.  The file must be a properly formatted JSON file, meaning commas and bracket placement are important!

__Example__  
The `YourSpotifyLoginId_x` value is the Spotify Logon ID's that were used in Step 3 of the [Token Creation Instructions](#token-creation-instructions).
```
{
    "SpotifyWebApiAuthCodePkce/65b708073fc0480ea92a077233ca87bd/YourSpotifyLoginId_1": {
        "access_token": "BQCbwCS7j54 ...",
        "expires_at": 1752420325,
        "expires_in": 3600,
        "refresh_token": "AQBG1kNs1 ...",
        "scope": [
            "streaming"
        ],
        "token_type": "Bearer"
    },
    "SpotifyWebApiAuthCodePkce/65b708073fc0480ea92a077233ca87bd/YourSpotifyLoginId_2": {
        "access_token": "BQAczAB6k32 ...",
        "expires_at": 1752420325,
        "expires_in": 3600,
        "refresh_token": "AQCH4fOr9 ...",
        "scope": [
            "streaming"
        ],
        "token_type": "Bearer"
    }
}
```

#### Testing
You can test the changes by simply selecting a Sonos or Google Chromecast device from the media player source list to transfer playback to the device.

You can also use the [SpotifyPlus Player Transfer Playback](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#player-transfer-playback) service, specifying any Sonos or Google Chromecast device as the target `device_id`:
```
service: spotifyplus.player_transfer_playback
data:
  entity_id: media_player.spotifyplus_john_s
  device_id: "Sonos-Office"
  play: true
  refresh_device_list: true
```

It should transfer to the device, picking up where it left off from the source player.  

For Sonos devices, you can verify that Spotify Connect is the music source by starting the Sonos Dekstop App and verifying that the device local queue is not in use - e.g. "Queue (not in use)".


## librespot Device Support
You can ignore this section if you don't utilize librespot, spotifyD, or Spotify Connect AddOn services.

The integration supports Spotify Connect devices that are hosted by applications that utilize the [librespot library](https://github.com/librespot-org/librespot) for playback control (e.g. [spotifyd](https://github.com/Spotifyd/spotifyd), [Spotify Connect AddOn](https://github.com/hassio-addons/addon-spotify-connect), etc).  

The application must utilize librespot `discovery mode`, so that it will advertise its available Spotify Connect device(s) via the Zeroconf / mDNS protocol.  __The integration does not support librespot applications that utilize the non-discovery mode of librespot.__  If not ran in "discovery mode", the Spotify Connect device(s) will not be registered to Zeroconf and the integration will not be able to find the device(s).

You must also generate a librespot `credentials.json` file that contains cached Spotify credentials.  The contents of this file will not change, unless you change your Spotify password.  

The location of the file can vary depending on the application that you are using - refer to the following topics for application-specific details:
* [go-librespot Service Support](#go-librespot-service-support)
* [raspotify Service librespot Support](#raspotify-service-librespot-support)
* [Snapcast Server librespot Support](#snapcast-server-librespot-support)
* [SpoCon Service librespot Support](#spocon-service-librespot-support)
* [spotifyd Service librespot Support](#spotifyd-service-librespot-support)
* [Spotify Connect AddOn librespot Support](#spotify-connect-addon-librespot-support)
* [librespot Credentials Generator](#librespot-credentials-generator)


### SpotifyPlus librespot Credentials File
Once you have a librespot credentials file (or files), you can then proceed to create the spotifywebapiPython librespot credentials file.  How that file is created is determined by the number of Spotify accounts that will be accessed by the SpotifyPlus integration.

The SpotifyPlus integration utilizes the `spotifywebapiPython` library to connect to a Spotify Connect enabled device.  The spotifywebapiPython library will load librespot credentials from a file named `SpotifyWebApiPython_librespot_credentials.json`, also know as the SpotifyPlus librespot Credentials File.  To be clear, the _SpotifyPlus librespot Credentials File_ and the _librespot credentials file_ are two different files, even though they may contain the same contents.

The SpotifyPlus librespot Credentials File format is determined by how many Spotify accounts you will be using with the SpotifyPlus integration (e.g. single user vs multi user).  The librespot `credentials.json` file format only supports a single user format (e.g. 1 credential per file).  The SpotifyPlus librespot Credentials File format supports both single user (e.g. 1 credential per file) and multiple users (e.g. 1+ credentials per file).

If you only have 1 Spotify account that will be using the integration, then you will want to utilize the [single user credential format](#single-user-credential-format) for the spotifywebapiPython librespot credentials file.

If you have more than 1 Spotify account that will be using the integration, then you will want to utilize the [multiple user credential format](#multiple-user-credential-format) for the spotifywebapiPython librespot credentials file.

#### Credentials File Location
The SpotifyPlus librespot Credentials File is located in the Home Assistant configuration directory's persistent storage data sub-directory (e.g. `<configuration directory>\.storage`).  Note that the storage directory could be hidden from view.

Use the [How to find the HA configuration directory](https://www.home-assistant.io/docs/configuration#to-find-the-configuration-directory) instructions for how to locate the Home Assistant configuration directory, then the `.storage` directory will be located beneath it.  Here are a few examples of where that may be located on your installation of HA:
- Home Assistant Operating System (config directory of the installation)  
  `/config/.storage/`
- Home Assistant Container (config directory that you mounted in your container)  
  `/mnt/data/supervisor/homeassistant/.storage/`
- Home Assistant Core (config directory passed to the `hass` command)  
  `~/.homeassistant/.storage/`

Please note that file paths are case-sensitive on some operating systems.

If using the File editor or Filebrowser addons to modify the credentials file, you must enable configuration options that allow you to view hidden directories in the file system.  This is due to the HA-specific `.storage` location.  Consult the addon documentation for instructions on how to enable these features.

__Note that if your Spotify account password changes, you must re-generate the librespot credentials file and update the SpotifyPlus librespot Credentials File with the new authorization credentials.__

#### Single User Credential Format
For single user accounts, you can simply copy the librespot `credentials.json` to the `SpotifyWebApiPython_librespot_credentials.json` file; the single user credential format is the same format as the librespot `credentials.json` format.  The spotifywebapiPython package understands this format, and it will read the file "as-is" without modifications.

The single credential file format is organized as follows:
```
{
  "username": "31l77xxxxxxxxxxxxxxxxxxxxxxx",
  "auth_type": 1,
  "auth_data": "QVFET2h6 ... aFp3OHg="
}
```

#### Multiple User Credential Format
For multiple user accounts, you must combine the contents of individual librespot `credentials.json` files (1 file per user account) into a single spotifywebapiPython `SpotifyWebApiPython_librespot_credentials.json` file.  

The multi-credential file format is organized as follows:
```
[
  {
    "username": "31l77xxxxxxxxxxxxxxxxxxxxxxx",
    "auth_type": 1,
    "auth_data": "QVFET2h6 ... aFp3OHg="
  },
  {
    "username": "31dg6xxxxxxxxxxxxxxxxxxxxxxx",
    "auth_type": 1,
    "auth_data": "QVFET2h6 ... aFp3OHg="
  }
  ...
]
```

Note the similarities to the single user format; the multi-user format is simply an array of single user format credentials (e.g. starting bracket `[`, ending bracket `]`, and comma `,` separator between credentials).

With this format, you can add as many user credentials that you need.

#### Requirements
- [SpotifyPlus integration (>= 1.0.59) is installed](Device-Configuration-Options#pre-installation-requirements) and properly configured.  
- librespot application is configured in `discovery mode`.
- librespot `credentials.json` file copied to spotifywebapiPython storage location.

#### librespot Helpful Links
- [GitHub Repository](https://github.com/librespot-org/librespot)
- [Configuration Options](https://github.com/librespot-org/librespot/wiki/Options)
- [OAuth Authentication](https://github.com/librespot-org/librespot/wiki/Options#oauth-authentication)

The following topics discuss how to generate the `credentials.json` file for various applications that utilize librespot.

 
### raspotify Service librespot Support
The `raspotify` Service uses librespot to authenticate to Spotify and control the player.  The service must be ran in "discovery mode", which will advertise itself as a Spotify Connect device to the local network (e.g. `#LIBRESPOT_DISABLE_DISCOVERY=off`).  This means that you cannot use the following options in the service configuration: `LIBRESPOT_USERNAME`, `LIBRESPOT_PASSWORD`.  If configured correctly, you should see the line `Zeroconf server listening on 0.0.0.0:nnnn` in the raspotify service logs (`nnnn` is the LIBRESPOT_ZEROCONF_PORT port).

After you generate the librespot credentials file, you must make a copy of it and place it in the Home Assistant storage directory so that the SpotifyPlus integration can access it.  This is required, as the SpotifyPlus integration is not able to access the librespot credentials file from where it resides on whatever server is hosting your raspotify service.  

Use the following steps to generate the librespot credentials file for the `raspotify` service. 

> [!NOTE]
> You will need to re-run the following steps if you change your Spotify password in the future.

Depending on your Raspberry Pi setup, there are 2 different ways to generate the librespot credentials file for the `raspotify` service.
- [raspotify OAuth Setup with GUI browser](#raspotify-oauth-setup-with-gui-browser)
- [raspotify OAuth Setup Headless System](#raspotify-oauth-setup-headless-system)

#### raspotify OAuth Setup with GUI browser
Use this method if your Raspberry Pi device has a web browser (e.g. GUI) available on the system.

Process steps were copied from the [librespot OAuth](https://github.com/librespot-org/librespot/wiki/Options#oauth) github wiki page.

  1. Open a terminal window, and run the following command to initiate the librespot OAuth process.  
    `librespot --cache ./ --enable-oauth`

  2. If there is no existing cached credentials in the specified directory, you will see a message similar to this:  
      ```
      [INFO  librespot] librespot 0.5.0-dev b68516c (Built on 1980-01-01, Build ID: 315532800, Profile: debug)
      Browse to: https://accounts.spotify.com/authorize?response_type=code&client_id=...
      ```  
  3. Copy / paste the provided `Browse to:` URL in your web browser to complete the login process.  You will basically login to Spotify with your user-id and password, and click on the "Accept" button to authorize the access.  

  4. Skip to the [raspotify OAuth Setup Final Steps](#raspotify-oauth-setup-final-steps)  

#### raspotify OAuth Setup Headless System
Use this method if your Raspberry Pi device does NOT have a web browser (e.g. headless / remote) available on the system.

If your Raspberry Pi device doesn't have a web browser (e.g. headless/remote), run the following and open the provided URL in a browser running on a _different _machine:

Process steps were supplied by user (thanks Simon!) with a headless `NO-GUI bookworm` system.

  1. Open a terminal window, and run the following command to initiate the librespot OAuth process.  
    `librespot --cache ./ --enable-oauth --oauth-port 0`

  2. Open the provided URL in a browser running on a __different machine__.  You will basically login to Spotify with your user-id and password, and click on the "Accept" button to authorize the access.  

  3. When the final OAuth redirect fails to load, copy the entire `http://127.0.0.1/login?code=....` redirect URL from your browser back to the waiting librespot prompt on your headless device.  

  4. Skip to the [raspotify OAuth Setup Final Steps](#raspotify-oauth-setup-final-steps)  

Alternatively, if you want more complicated options ...  
- Run librespot on a different machine, complete the OAuth process there, and copy the resulting cached credentials data back over to your headless device.  
- Use SSH port-forwarding of the oauth-port (default 5588) from your different machine back to your headless device, enabling the final OAuth redirect to complete properly.  

#### raspotify OAuth Setup Final Steps
At this point, you should have a valid librespot `credentials.json` file, located in the cache path; in this example it's `./credentials.json`.  

Please refer to the [SpotifyPlus librespot Credentials File](#spotifyplus-librespot-credentials-file) topic for further instructions on how to utilize the librespot credentials with the SpotifyPlus integration.

#### raspotify Service Helpful Commands
- `sudo journalctl -u raspotify`  
  Displays system log entries for the service.
- `sudo systemctl status raspotify`  
  Displays current status of the service, as well as the last 10 log lines.
- `sudo systemctl restart raspotify`  
  Restarts the raspotify service.
- `/etc/raspotify/conf`  
  Location of the raspotify configuration file.  
  The following are settings I used in my Windows 11 Pro WSL environment.  Note that I could not get audio to play as I did not have audio set up in the WSL environment.  It did show the device name in the Spotify Connect device list though, which indicates that Spotify authentication was working correctly.
  ```
  LIBRESPOT_NAME="raspotify-Debian-Linux03"
  LIBRESPOT_ZEROCONF_PORT="8670"
  #LIBRESPOT_USERNAME=""
  #LIBRESPOT_PASSWORD=""
  #LIBRESPOT_DISABLE_DISCOVERY=off
  LIBRESPOT_DISABLE_AUDIO_CACHE=on
  LIBRESPOT_DISABLE_CREDENTIAL_CACHE=on
  LIBRESPOT_ENABLE_VOLUME_NORMALISATION=on
  LIBRESPOT_VERBOSE=off
  LIBRESPOT_QUIET=off
  LIBRESPOT_BITRATE="160"
  LIBRESPOT_FORMAT="S16"
  LIBRESPOT_DEVICE_TYPE="speaker"
  LIBRESPOT_CACHE_SIZE_LIMIT="1M"
  LIBRESPOT_BACKEND="alsa"
  LIBRESPOT_DEVICE="pulse"
  LIBRESPOT_INITIAL_VOLUME="20"
  LIBRESPOT_VOLUME_CTRL="log"
  #LIBRESPOT_VOLUME_RANGE="60.0"
  #LIBRESPOT_NORMALISATION_PREGAIN="0.0"
  #LIBRESPOT_NORMALISATION_THRESHOLD="-2.0"
  #LIBRESPOT_PROXY=""
  TMPDIR=/home/thlucas/.cache/raspotify
  ```

#### raspotify Service Helpful Links
- [GitHub Repository](https://github.com/dtcooper/raspotify)
- [Configuration File Options](https://github.com/dtcooper/raspotify/wiki/Configuration)
- [Basic Setup Guide](https://github.com/dtcooper/raspotify/wiki/Basic-Setup-Guide)
- [WSL TCP Network Forwarding](https://github.com/microsoft/WSL/issues/4150#issuecomment-504209723) - if running raspotify on Windows 11 WSL Debian Linux
- [librespot-auth Credentials Generator](#librespot-credentials-generator)


### go-librespot Service Support
`go-librespot` is a Spotify Connect for Debian package and associated repository which thinly wraps the `librespot` library to control Spotify playback.

#### go-librespot Installation
Use the following steps to install `go-librespot`.  

__Step 1__ - Install the `Go` binary executable, as directed in the [Installation Instructions](https://go.dev/doc/install) documentation.

  1. Open a terminal window.  
  For Windows Subsystem with Linux (WSL), just use `wsl.exe` in start \ run.  

  2. Download the `Go` tar file.  
     `wget https://go.dev/dl/go1.25.0.linux-amd64.tar.gz`  

  3. Install the `Go` binary.  
     `sudo rm -rf /usr/local/go`    <- remove if already installed  
     `sudo tar -C /usr/local -xzf go1.25.0.linux-amd64.tar.gz`  

  4. Add `Go` binary to system path.  
     `export PATH=$PATH:/usr/local/go/bin`  
     `go version`   <- test installed correctly  

__Step 2__ - Install `go-librespot` library, as directed in the [Building from Source](https://github.com/devgianlu/go-librespot/blob/master/README.md#building-from-source) documentation.

  1. Open a terminal window.  
  For Windows Subsystem with Linux (WSL), just use `wsl.exe` in start \ run.

  2. Install the required libraries on Debian-based systems (Debian, Ubuntu, Raspbian).  
    `sudo apt-get install libogg-dev libvorbis-dev libasound2-dev`  

  3. Clone the github repository.  
     `git clone https://github.com/devgianlu/go-librespot`  

__Step 3__ - Generate the librespot `credentials.json` file (process steps were copied from the [librespot OAuth](https://github.com/librespot-org/librespot/wiki/Options#oauth) github wiki page).

  > [!NOTE]
  > You will need to re-run the following steps if you change your Spotify password in the future.  

  1) Open a terminal window, and execute the following command to delete the `credentials.json` file.  
    `rm ./credentials.json`  

  2. Run the following command to initiate the librespot OAuth process.    
    `librespot --cache ./ --enable-oauth`  

      You should see a message similar to this:  
      ```
      [INFO  librespot] librespot 0.6.0 383a6f6 (Built on 2025-01-17, Build ID: jkYzFN5D, Profile: release)
      Browse to: https://accounts.spotify.com/authorize?response_type=code&client_id=...
      [INFO  librespot_oauth] OAuth server listening on 127.0.0.1:5588
      ```
  3. Copy / paste the provided `Browse to:` URL in your web browser to complete the login process.  You will basically login to Spotify with your user-id and password, and click on the "Accept" button to authorize the access.  If successful, a `Go back to your terminal :)` message will be displayed, and you can close the browser page.

      From the terminal window, issue a Control-C to stop the librespot process - you only needed to generate the credentials file.

      At this point, you should have a valid librespot `credentials.json` file, located in the cache path (current directory); in this example it's `./credentials.json`.  Please refer to the [SpotifyPlus librespot Credentials File](#spotifyplus-librespot-credentials-file) topic for further instructions on how to utilize the librespot credentials with the SpotifyPlus integration.

#### go-librespot Configuration
Use the following steps to configure `go-librespot`.  

__Step 4__ - Create the `go-librespot` configuration and state files.

  1. Create the `~/.config/go-librespot/config.yml` configuration settings file.  

     This configuration will force `go-librespot` to advertise itself via Zeroconf / mdns on port 32741. I just picked 32741 out of the blue, you can choose whatever port you want. I like a dedicated (vs random) port, in case you need to open firewalls. If you do have to open firewalls, open activity for 32741 TCP and 5353 UDP (mdns advertise).

     I would also avoid spaces in the `device_name` parameter, as some Spotify Clients have issues with handling spaces in the name.

     Adjust the ALSA audio options to your environment specifics.

     Use the following options:
      ```  
      # Logging options.
      log_level: info                 # Log Level: trace, debug, info, warn, error

      # Zeroconf options.
      # Suggest using static port (if firewalls are enabled), or 0 to use random port.
      zeroconf_enabled: true          # Whether to keep the device discoverable at all times
      zeroconf_port: 32741            # Port to use for Zeroconf

      # Authentication options.
      # suggest using type zeroconf (persisted) credentials, as it's the easiest to configure.
      credentials:
        type: zeroconf
        zeroconf:
          persist_credentials: true   # Whether to persist zeroconf user credentials even after disconnecting.

      # Spotify Connect Remote options.
      # Use device_id: '' to auto-generate a unique device id.
      device_name: 'GoLibrespot'      # Spotify device name
      device_id: 'a7bc55853ac18d82d8db3cf334c0589b2c471cca' # Spotify device ID
      device_type: computer           # Spotify device type (icon)

      # Spotify Audio options.
      bitrate: 320                    # Playback bitrate (96, 160, 320)
      volume_steps: 100               # Volume steps count
      initial_volume: 100             # Initial volume in steps (not applied to the mixer device)
      external_volume: false          # Whether volume is controlled externally 
      disable_autoplay: false         # Whether autoplay of more songs should be disabled

      # Audio Backend options.
      audio_backend: alsa             # Audio backend to use (alsa, pipe, pulseaudio)
      audio_device: pulse             # ALSA audio device to use for playback (default, pulse)
      mixer_device: ''                # ALSA mixer device for volume synchronization 
      mixer_control_name: Master      # ALSA mixer control name for volume synchronization
      audio_buffer_time: 500000       # Audio buffer time in microseconds, ALSA only
      audio_period_count: 4           # Number of periods to request, ALSA only
      audio_output_pipe: ''           # Path to a named pipe for audio output
      audio_output_pipe_format: s16le # Audio output pipe format (s16le, s32le, f32le)
      ```

  2. Create the `~/.config/go-librespot/state.json` state file.  

     Use the following options, replacing the following values:  
      - `YOUR_DEVICE_ID` - needs to exactly match the `device_id` value from `config.yml`.  
      - `YOUR_AUTH_USERNAME` - needs to exactly match the `username` value from the librespot `credentials.json` file.  
      - `YOUR_AUTH_DATA` - needs to exactly match the `auth_data` value from the librespot `credentials.json` file.  
      ```  
      {
          "device_id": "YOUR_DEVICE_ID",
          "event_manager": null,
          "credentials": {
              "username": "YOUR_AUTH_USERNAME",
              "data": "YOUR_AUTH_DATA"
          }
      }    
      ```

#### go-librespot Execution
Use the following steps to start / execute `go-librespot`.  

Check out the [Run Go Executable as a SystemD Service](https://fabianlee.org/2022/10/29/golang-running-a-go-binary-as-a-systemd-service-on-ubuntu-22-04/) article if you want to run `go-librespot` as a `systemd` service.

__Step 5__ - Start the `go-librespot` executable, as directed in the [Building from Source](https://github.com/devgianlu/go-librespot/blob/master/README.md#building-from-source) documentation.

  1. Change directory, and start the daemon.  
     `cd ./go-librespot`  
     `go run ./cmd/daemon`  

     If configured correctly, you should see something similar to the following in the service log:
      ```
      INFO[0000] running go-librespot dev
      INFO[0000] zeroconf server listening on port 32741
      INFO[0000] loading previously persisted zeroconf credentials  username="xx************************xx"
      INFO[0000] authenticated AP                              username="xx************************xx"
      INFO[0000] authenticated Login5                          username="xx************************xx"
      ```

#### go-librespot Service Helpful Links
- [GitHub Repository](https://github.com/devgianlu/go-librespot)
- [Basic Setup Guide](https://github.com/devgianlu/go-librespot/blob/master/README.md#configuration)
- [Configuration File Schema](https://github.com/devgianlu/go-librespot/blob/master/config_schema.json)
- [librespot-auth Credentials Generator](#librespot-credentials-generator)
- [Run Go Executable as a SystemD Service](https://fabianlee.org/2022/10/29/golang-running-a-go-binary-as-a-systemd-service-on-ubuntu-22-04/)
- [Configure PulseAudio for Windows 11 WSL](https://www.linkedin.com/pulse/sound-wsl2-windows-11-pulseaudio-configuration-made-easy-pedro-fabri-fu9mf/)


### Snapcast Server librespot Support
Snapcast can use the librespot stream source to authenticate to Spotify and control the player.  These instructions are for the `librespot` stream source, and will not work for other Snapcast server stream sources.

The snapcast server librespot stream sources must be ran in "discovery mode", which will advertise them as Spotify Connect devices to the local network.  This means that you cannot use the following options in the librespot stream source configuration: `username`, `password`.  If configured correctly, you should see the line `no usable credentials found, enabling discovery` in the snapcast server logs.

When ran in "dicovery mode", the snapcast server will store the librespot `credentials.json` file to the location specified by the ["cache" librespot configuration parameter](https://github.com/badaix/snapcast/blob/develop/doc/configuration.md#librespot) (e.g. `/tmp/snapserver-cache/credentials.json`).

After you generate the librespot credentials file, you must make a copy of it and place it in the Home Assistant storage directory so that the SpotifyPlus integration can access it.  This is required, as the SpotifyPlus integration is not able to access the librespot credentials file from where it resides on whatever server is hosting your librespot application.  

Use the following steps to generate the librespot credentials file for the `snapserver` service.

  1. Edit the `/etc/snapserver.conf` to add the cache parameter to one of your defined librespot stream source devices (which Snapcast calls a "source").  Note that this only needs to be done for a single device, as it is assumed that the same credentials are used across multiple devices.

      Example:  
        `source = spotify:///librespot?bitrate=320&devicename=All Speakers&cache=/tmp/snapserver-cache`

  2. Restart the Snapcast server.  
    `sudo systemctl restart snapserver`

  3. Connect with any of the official Spotify clients (e.g. Mobile, Desktop, etc) to the Snapcast device that you configured the cache for (in step 1).  In this example, it's "All Speakers".

  4. Revert the change in /etc/snapserver.conf and restart the server again.  
    `source = spotify:///librespot?bitrate=320&devicename=All Speakers`  
    `sudo systemctl restart snapserver`

At this point, you should have a valid librespot `credentials.json` file, located in the cache path; in this example it's `/tmp/snapserver-cache/credentials.json`, as specified in step 1.  

Please refer to the [SpotifyPlus librespot Credentials File](#spotifyplus-librespot-credentials-file) topic for further instructions on how to utilize the librespot credentials with the integration.

#### Snapcast Server Helpful Links
- [GitHub Repository](https://github.com/badaix/snapcast/)
- [Snapcast Server Configuration Options](https://github.com/badaix/snapcast/?tab=readme-ov-file#configuration)
- [librespot Snapcast Configuration Options](https://github.com/badaix/snapcast/blob/develop/doc/configuration.md#librespot)
- [HA Snapcast Integration](https://www.home-assistant.io/integrations/snapcast/)
- [Snapcast Server Installation on Linux](https://github.com/badaix/snapcast/?tab=readme-ov-file#installation)
- [librespot-auth Credentials Generator](#librespot-credentials-generator)


### SpoCon Service librespot Support
SpoCon is a Spotify Connect for Debian package and associated repository which thinly wraps the librespot-java library. It works out of the box on all three revisions of the Pi, immediately after installation.

Adjust your SpoCon `/opt/spocon/config.toml` configuration settings to use the following options for librespot Zeroconf authentication:

```
# Spotify Connect device name and info
deviceName = "My-Spocon"
deviceType = "COMPUTER" 
preferredLocale = "en"

[auth] # use zeroconf authentication (no username, password, blob)
strategy = "ZEROCONF"

[zeroconf] # listen on all interfaces, and bind to specific port 8600
listenPort = 8600
listenAll = true

[cache] # enable cache path for librespot auth credentials
enabled = true
dir = "./cache/"
doCleanUp = true
```

That should force SpoCon to advertise itself via Zeroconf / mdns on port 8600. I just picked 8600 out of the blue, you can choose whatever port you want. I like a dedicated (vs random) port, in case you need to open firewalls. If you do have to open firewalls, open activity for 8600 TCP and 5353 UDP (mdns advertise).

I would also avoid spaces in the `deviceName` parameter, as some Spotify Clients have issues with handling spaces in the name.

You must also enable the `[cache]` settings section so that librespot can store its `credentials.json` file.  This file contains the authorization credentials that are sent from the Spotify client, which will be used by the SpotifyPlus integration.

Use the following steps to generate the librespot credentials file for the SpoCon service.

  1. Edit the SpoCon `/opt/spocon/config.toml` configuration settings as described above.  Zeroconf discovery mode should be enabled, and cache enabled with a specified directory.

  2. Restart the SpoCon service to apply configuration settings.  
    `sudo systemctl restart spocon`

  3. Connect with any of the official Spotify clients (e.g. Desktop, Mobile, etc) to the configured SpoCon device.  In this example, it's "My-Spocon".

At this point, you should have a valid librespot `credentials.json` file, located in the cache directory.  In this example, it's `./cache/credentials.json`.  

Please refer to the [SpotifyPlus librespot Credentials File](#spotifyplus-librespot-credentials-file) topic for further instructions on how to utilize the librespot credentials with the integration.

#### SpoCon Service Helpful Links
- [SpoCon Configuration Options](https://spocon.github.io/spocon/)
- [librespot-java GitHub Repository](https://github.com/librespot-org/librespot-java)
- [librespot-auth Credentials Generator](#librespot-credentials-generator)


### spotifyd Service librespot Support
The spotifyd Service uses librespot to authenticate to Spotify and control the player.  The service must be ran in "discovery mode", which will advertise itself as a Spotify Connect device to the local network.  This means that you cannot use the following options in the service configuration options: `username`, `username_cmd`, `password`.  If configured correctly, you should see the line `no usable credentials found, enabling discovery` in the spotifyd service logs.

When ran in "dicovery mode", the spotifyd service will store the librespot `credentials.json` file to the location specified by the `CACHE_PATH` configuration setting (e.g. `/home/<user>/.cache/spotifyd/credentials.json`).

After you generate the librespot credentials file, you must make a copy of it and place it in the Home Assistant storage directory so that the SpotifyPlus integration can access it.  This is required, as the SpotifyPlus integration is not able to access the librespot credentials file from where it resides on whatever server is hosting your spotifyd service.  

Use the following steps to generate the librespot credentials file for the `spotifyd` service.

  1. Set `cache_path` to a writable directory (e.g. `/home/<user>/.cache/spotifyd`).

  2. Start `spotifyd` in discovery mode (by commenting all the `username`, `username_cmd`, `password` options). You should see the line `no usable credentials found, enabling discovery` in the spotifyd logs.

  3. Connect with any of the official Spotify clients to `spotifyd` (which has to be on the same network), and start playing a track.

  4. Stop `spotifyd`. Make sure that in the cache directory that you set before, there is now a file called `credentials.json`.

At this point, you should have a valid librespot `credentials.json` file, located in the cache path; in this example it's `/home/<user>/.cache/spotifyd/credentials.json`, as specified in step 1.  

Please refer to the [SpotifyPlus librespot Credentials File](#spotifyplus-librespot-credentials-file) topic for further instructions on how to utilize the librespot credentials with the integration.


#### spotifyd Service Helpful Links
- [GitHub Repository](https://github.com/Spotifyd/spotifyd)
- [Configuration File Options](https://docs.spotifyd.rs/config/File.html)
- [spotifyD Installation on Linux](https://www.stableit.blog/2023/01/spotifyd-installation-ubuntu-linux-2204.html)
- [WSL TCP Network Forwarding](https://github.com/microsoft/WSL/issues/4150#issuecomment-504209723) - if running spotifyD on Windows 11 WSL Debian Linux
- [librespot-auth Credentials Generator](#librespot-credentials-generator)


### Spotify Connect AddOn librespot Support
The Spotify Connect AddOn utilizes the `spotifyd` service, which in turn uses librespot to authenticate to Spotify and control the player.  As of 2024/08, the Spotify Connect AddOn can no longer authenticate using the username and password configuration options; you must initiate player control from a Spotify Client (mobile, desktop, etc), and then the player can be controlled from Home Assistant.  This is a big limitation, as it restricts you from starting the Spotify player directly from HA.

There is a workaround for this limitation, and that is to copy the librespot authorization credentials to a file which can then be used by SpotifyPlus to authenticate to Spotify.  The integration will then pass the credentials on to the Spotify Connect Zeroconf `addUser` endpoint to authenticate to Spotify.  This is the same way the official Spotify apps do it, but they store the credentials on their own file systems.

See the [librespot-auth Credentials Generator](#librespot-credentials-generator) topic below for detailed instructions on how to generate the librespot `credentials.json` file.

#### Spotify Connect AddOn Helpful Links
- [GitHub Repository](https://github.com/hassio-addons/addon-spotify-connect)
- [Configuration Options](https://github.com/hassio-addons/addon-spotify-connect/blob/main/spotify/DOCS.md)
- [librespot-auth Credentials Generator](#librespot-credentials-generator)


### Volumio librespot Support
Volumio supports Spotify Connect through its built-in, official Spotify plugin, which you can find and install from the plugin store within Volumio's settings. To set it up, navigate to `Settings > Plugins`, search for the Spotify plugin, install it, and then enter your Spotify Premium account credentials in the plugin's settings. Once authorized, your Volumio device will appear as a Connect endpoint in the Spotify app, allowing you to control music playback remotely. 

As I do not have a Volumio device for testing, a user provided the following installation guidelines.

1) Setup Volumio box, install spotify plugin, authorize plugin.
2) Install the SpotifyPlus plugin from HACS.
3) Reboot HAOS, wait for it to fully load.
4) On a linux command line, make sure packages `git` and `cargo` are installed. On Debian and related variants, this can be done with `sudo apt-get update && sudo apt-get install git cargo`.  Please refer to the documentation for your distribution.
5) Clone the `librespot-auth` repository with `git clone https://github.com/dspearson/librespot-auth`
6) Access the cloned repository directory with "cd librespot-auth/".
7) Build the credentials validator with `cargo build --release`.
8) Start the credentials validator with `./target/release/librespot-auth --name "Librespot-Auth" --class=computer`.
9) On the same network / subnet (need IGMP and Avahi if your Spotify and your client are on different subnets for advanced network configs), connect your desktop or mobile spotify client to the new "Librespot-Auth" device which shows up as a Spotify Connect streaming device.
10) This should create a file called "credentials.json" in the "librespot-auth" directory.
11) Copy & reneame `credentials.json` file, or the contents of this file into the a file named `SpotifyWebApiPython_librespot_credentials.json` on your HAOS box. This file should reside in the `.config/.storage/` directory. You can do this via the "Samba (SMB)" add-on in HAOS, or use the "Studio Code Server" add-on to edit files and directoris. Please keep in mind that you may need to show hidden directories to access this directory.
12) Reboot HAOS.

Please refer to the [SpotifyPlus librespot Credentials File](#spotifyplus-librespot-credentials-file) topic for further instructions on how to utilize the librespot credentials with the integration.

#### Volumio Helpful Links
- [Volumio web-site](https://volumio.com/)
- [librespot-auth Credentials Generator](#librespot-credentials-generator)


## librespot Credentials Generator
`librespot-auth` is a simple program for populating a `credentials.json` file via Spotify's Zeroconf authentication.  It was developed by Dominic Pearson, and is hosted on the [librespot-auth Credentials Generator](https://github.com/dspearson/librespot-auth) GitHub repository.

This program is useful in cases where you run librespot on remote hosts on a different network (thus complicating Zeroconf).  As of version 3.203.235 of the Spotify eSDK, the SpConnectionLoginPassword API has been removed.

This program only needs to be ran initially, or whenever you change your Spotify password.  

#### How librespot-auth Works
While running on the same network as a Spotify client, it should appear as a Spotify Connect device with the given name. Select it once as an output device, and the Spotify client will transmit the required authentication blob. This blob is received by the application, written to the specified credentials path, and the application immediately exits.  

#### librespot-auth Command-Line Arguments
* `--name` - Spotify Connect device name (default: "Speaker").  Note that the name is not saved with the authorization credentials.  You should also avoid using spaces in the name, as some Spotify clients have trouble with spaces in the name.
* `--path` - Target path for credentials file (default: `credentials.json`, relative to execution current directory).  
* `--class` - Spotify Connect device class (default is "speaker").  Valid values are: `computer`, `tablet`, `smartphone`, `speaker`, `tv`, `avr`, `stb`, `audiodongle`, `gameconsole`, `castaudio`, `castvideo`, `automobile`, `smartwatch`, `chromebook`, `carthing`, `homething`.  Some users have pointed out that if you select a device type of class `computer` then premium is not required.

#### How To Build librespot-auth
The source code is written in the Rust programming language, so you must have the Rust compiler installed to build it.  Check out the [rust toolchain site](https://rustup.rs/) for more information on how to install the Rust compiler if required.

> [!IMPORTANT]
> This should be done from a machine on the same network where you run your Spotify client (e.g. Spotify Desktop) from, ensuring no proxy is in use that may interfere with Zeroconf connectivity.

Use the following steps to clone the repository to your local workspace, and build the binary executable.

1) open a new terminal window on Linux.  This should run on any flavor of Linux; I personally use Windows 11 WSL Debian for mine, but I'm a Windows guy (don't hate me :) ).

2) clone the `librespot-auth` github repository to your local machine.  
  `git clone https://github.com/dspearson/librespot-auth`

3) change directory to the cloned repository.  
  `cd librespot-auth`

4) build the library.  
  `cargo build --release`

#### How To Execute librespot-auth

Use the following steps to execute the program.  It should be ran from the same location where you built the binary using the [How To Build librespot-auth](#how-to-build-librespot-auth) instructions.

1) execute the program.  
  `./target/release/librespot-auth --name "Librespot-Auth" --class=computer`  

    You should see the following console message:  
    `Open Spotify and select output device: Librespot-Auth`

2) Open the Spotify Desktop Player application from a machine on the same network as you ran this, ensuring no proxy is in use that may interfere with zeroconf.  Note that the Spotify Mobile Player application does not find devices immediately like the Spotify Desktop Player application does.  It is suggested that you use the Spotify Desktop Player application for this process.

3) Use the Spotify client "Connect to a Device" menu to select the `Librespot-Auth` device name that you specified on the command-line in step 1 (or whatever you chose as the device name using the `--name` command-line option).

4) The credentials are then saved to `credentials.json` in the provided path (using the `--path` command-line option).

    You should see the following console message:  
    `Credentials saved: credentials.json`

    The tool should then exit, returning control back to the command prompt.

At this point, you should have a valid librespot `credentials.json` file, located in the listed `Credentials saved` path.

Please refer to the [SpotifyPlus librespot Credentials File](#spotifyplus-librespot-credentials-file) topic for further instructions on how to utilize the librespot credentials with the integration.


## Spotify Password Changes
Use the following checklist when updating your Spotify Password.  These are various places that your Spotify credentials could be specified in / indirectly accessed from.

- [Spotify.com](https://open.spotify.com/)

- Home Assistant Integrations  
  - [SpotifyPlus configuration options](http://homeassistant.local:8123/config/integrations/integration/spotifyplus)  
  - [Spotify Desktop Player Authentication Configuration](#spotify-desktop-player-authentication-configuration)  
  - [Application Credentials](http://homeassistant.local:8123/config/application_credentials) (do you need to re-authorize?)
  - librespot cached credentials
   `/config/.storage/SpotifyWebApiPython_librespot_credentials.json`

- Home Assistant AddOns:
  - [SpotifyConnect configuration options](http://homeassistant.local:8123/hassio/addon/a0d7b954_spotify/config)

- spotifyd / librespot cached credentials
  - `/home/<user>/.cache/spotifyd/credentials.json`

- [Snapcast librespot cached credentials](#snapcast-server-librespot-support)

- Device manufacturer applications (web, desktop, mobile, etc)
  - Bose Soundtouch App
  - Google Home / Cast App
  - Sonos App


## Common Spotify Connect Issues  
The following tries to document solutions to various common problems that arise when using devices that utilize Spotify Connect functionality.

### Disappearing Device ID's
Regardless of whether you have a dynamic or static device id, the device id WILL disappear from the Spotify Web API available device list (for some manufacturers) once the session or application has been shut down or a period of inactivity has passed (e.g. approximately 10 minutes).  In this case, you need a way of "waking up" the device so that a Spotify Connect client will re-add it to the active device list.

Note that Google Cast devices do not stay in the device list unless they are currently the active player; they will be awakened automatically when a transfer of playback is performed.

#### Requirements
- [SpotifyPlus integration (>= 1.0.175) is installed](Device-Configuration-Options#pre-installation-requirements) and properly configured.  
- the device in question natively supports the Spotify Connect ZeroConf API.  You will need to consult the manufacturer specifications of the device to determine if it supports Spotify Connect or not.
- It is recommended that you assign static ip addresses (via router DHCP reservation) to each of your Spotify Connect devices if you have not done so already.

__The Solution__  
Use the [Player Transfer Playback](Services-Provided#player-transfer-playback) service to automatically re-activate the device.  Use `play: false` if you want to re-activate the device without resuming play.

Once the service call completes, the device should appear in the device list of the Spotify Connect player client.

```
service: spotifyplus.player_transfer_playback
data:
  entity_id: media_player.YOUR_SPOTIFYPLUS_ENTITY_ID  
  device_id: "Bose-ST300"  # Could also use device id if you want
  play: true
```

Another alternative is to use the [Get Spotify Connect Device](Services-Provided#get-spotify-connect-device) service, which will get information about a specific Spotify Connect player device and (optionally) activate the device if it requires it.

```
service: spotifyplus.get_spotify_connect_device
data:
  entity_id: media_player.YOUR_SPOTIFYPLUS_ENTITY_ID
  device_value: Bose-ST300  # Could also use device id if you want
  activate_device: true  
```
