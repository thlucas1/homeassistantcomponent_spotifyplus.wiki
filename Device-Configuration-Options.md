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
* [Integration Remove](#integration-remove)
  * [Remove Integration](#step-5a---remove-integration)
  * [Remove Application Credential](#step-5b---remove-application-credential)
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
    * [Spotify Web Player Cookie Credentials SP_DC, SP_KEY](#spotify-web-player-cookie-credentials-sp_dc-sp_key)
* [Integration Debugging](#integration-debugging)
  * [Integration Debugging - Enable](#integration-debugging---enable)
  * [Integration Debugging - Disable](#integration-debugging---disable)
* [Integration Log Filtering](#integration-log-filtering)  
* [Spotify Web Player Authentication Configuration](#spotify-web-player-authentication-configuration)
  * [Spotify Web Player Authentication Setup](#spotify-web-player-authentication-setup)
  * [Spotify Web Player Authentication Setup Verification](#spotify-web-player-authentication-setup-verification)
* [Spotify Web Player Authentication Credentials](#spotify-web-player-authentication-credentials)
* [Google Chromecast Device Support](#google-chromecast-device-support)
* [OAuth2 Token for TokenType=Authorization_Code Devices](#oauth2-token-for-tokentypeauthorization_code-devices)
  * [Python Environment Setup Instructions](#python-environment-setup-instructions)
  * [Token Creation Instructions](#token-creation-instructions)
* [librespot Device Support](#librespot-device-support)
  * [raspotify Service librespot Support](#raspotify-service-librespot-support)
  * [Snapcast Server librespot Support](#snapcast-server-librespot-support)
  * [SpoCon Service librespot Support](#spocon-service-librespot-support)
  * [SpotifyPlus librespot Credentials File](#spotifyplus-librespot-credentials-file-format)
  * [spotifyd Service librespot Support](#spotifyd-service-librespot-support)
  * [Spotify Connect AddOn librespot Support](#spotify-connect-addon-librespot-support)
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

NOTE - You can use the same Spotify Developer Application (Client ID and Secret) that you use for the HA Spotify (not SpotifyPlus) integration.  You just have to create two separate HA OAuth Application Credentials (one for Spotify and one for SpotifyPlus) as each integration requires a separate token value to access the Spotify Web API.  This allows you to use both Spotify and SpotifyPlus integrations at the same time for comparison if you like.

### Step 1 - Create a Spotify User Account(s)

An active Spotify account is required.  If you don't have a Spotify user account, then hop out to the Spotify web-site and [create an account](https://www.spotify.com/us/signup?forward_url=https%3A%2F%2Fopen.spotify.com%2F).

A premium-level account is recommended, as Spotify limits playback operations (e.g. play, pause, adjust volume, skip to the next track, etc) to premium-level accounts.  You will need a premium-level membership if you want to control the Spotify Connect player from Home Assistant.  Note that the premium-level membership does require a monthly service fee.

A free-level membership will also work, but you will only be able to browse media and retrieve player playback status with it (no player control, no playing of media content from Home Assistant).

### Step 2 - Create Spotify Developer Application(s)

In order for our integration to access Spotify user resources, we must define a Spotify Developer Application in the Spotify Developer Portal.  An Application provides the Client ID and Client Secret needed by the Home Assistant OAuth2 Authorization Provider to request an access token.  The access token will be created when we define the Application Credentials in Home Assistant.  

You can use the same Spotify Developer Application (Client ID and Secret) that you use for the HA Spotify (not SpotifyPlus) integration.  You just have to create two separate HA OAuth Application Credentials (one for Spotify and one for SpotifyPlus) as each integration requires a separate token value to access the Spotify Web API.  This allows you to use both Spotify and SpotifyPlus integrations at the same time for comparison if you like.

If using multiple Spotify user accounts ... you will need to create a separate Spotify Developer Application for each Spotify user account that you wish to access from HA, regardless of membership level (premium or free).  This allows you to access the Spotify Web API for each account separately.

You may proceed to [Step 3 - Home Assistant Application Credential(s)](#step-3---home-assistant-application-credentials) if you have already created a Spotify Developer Application(s), and have your Client ID / Client Secret values. 

Otherwise, use the following steps to create a Spotify Developer Application(s).

#### Step 2a - Spotify Developer Portal Login

Go to the [Spotify for Developers portal](https://developer.spotify.com/) and log in using your Spotify credentials.  The login button is located toward the upper-right of the screen.  Once you are logged in, go to the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).  The dashboard (see Figure 2a) is where you can create apps, control the API credentials bound to the app, or just get some nice app usage statistics.  

_Figure 2a - Spotify Developer Dashboard_  
<img src="images/DeviceConfig/SpotifyApp_01DeveloperDashboard.png?v01_20250226">
  
#### Step 2b - Create Application

Click on the `Create App` button to start the application create process (see Figure 2b). 

Use the following details for the input fields on the form.

NOTE - it is VERY IMPORTANT that you get the `Redirect URI` correct, as it is case-sensitive and must match exactly what is specified below!  I would also avoid any special characters in the App Name and Description fields (e.g. `+ % & #` etc).

- App name: `Home Assistant Spotify Plus Integration`
- App description: `Home Assistant integration that allows Spotify content to be played for a Premium user account.`
- Website: `https://www.home-assistant.io/`
- Redirect URI: `https://my.home-assistant.io/redirect/oauth`
- API/SDKs used: `Web API`
- Accept the terms and conditions by checking the box.
- Click the `Save` button to save the application.

_Figure 2b - Spotify Developer Create App_  
<img src="images/DeviceConfig/SpotifyApp_02CreateApplication.png?v01_20240225">

Now that the application has been created, we can look at the settings to retrieve the client id and client secret values.

#### Step 2c - Get Client ID / Secret Values

Click on the `Settings` button to view the application details form (see Figure 2c).  

_Figure 2c - Spotify Developer App Details Form_  
<img src="images/DeviceConfig/SpotifyApp_03AppClientID.png?v01_20240225">

You will need to click on the `View Client Secret` link in order to view the secret.  

Copy down the Client ID and the Client Secret values, and store them in a safe place.  We will be entering these values into Home Assistant in a later step.  In our example, the client id is `95576e7c24e94c2d839068aa1b2e7f5e`, and the client secret is `28e0224edc8c4419b9adb6feddf33ca6`.  Note that you cannot use OUR example values, as they have been deleted by the time this document is published.

Your new application contains your Client ID and Client Secret needed to authorize the SpotifyPlus integration to use Spotify resources via Home Assistant.

NOTE - The above steps will need to be done for each Spotify user-account that you wish to access from the Home Assistant SpotifyPlus integration, regardless of membership level (premium or free).

We are now ready to configure the Home Assistant Application Credential for the integration.

### Step 3 - Home Assistant Application Credential(s)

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

_Figure 3a - Home Assistant Application Credentials Form_  
<img src="images/DeviceConfig/AppCredentials_Add.png?v01_20240225">

For multiple Spotify User support, repeat the above step for each of the Spotify Developer Applications that you created.  Once you are done, your Application Credentials list should contain all of your SpotifyPlus credential entries (see Figure 3b).

_Figure 3b - Home Assistant Application Credentials List_  
<img src="images/DeviceConfig/AppCredentials_List.png?v01_20250219">

We are now ready to add the SpotifyPlus integration.

## Integration Install

Use the following steps to install / configure the integration.

__*** IMPORTANT ***__   
Please restart Home Assistant and clear your browser cache (including files, cookies, and images) prior to executing the following steps!  There have been quite a few issues with HA OAuth2 Authorization with Spotify and cached pages of late, so just to save you (and me) some headaches: clear your browser cache before installing the integration.

### Step 4a - Integration Install

Go to the [Integrations Dashboard](http://homeassistant.local:8123/config/integrations/dashboard) page.  This is located under Settings \ Devices & Services.  

Look for the `SpotifyPlus` integration in the list.  
- If it's NOT in the list, then you will need to click on the `Add Integration` button to create a new integration instance; this will then prompt you for the Application Credential to configure (see [Step 4b - Select Application Credential](#step-4b---select-application-credential)).

- If it IS in the list, then click on the entry to display the [SpotifyPlus Integration Details](http://homeassistant:8123/config/integrations/integration/spotifyplus) page.  

  <img src="images/DeviceConfig/AddService.png?v01_20240225">  

  Click on the `ADD SERVICE` button to add service for another Spotify user.

### Step 4b - Select Application Credential

The OAuth Application Credential selection form (see Figure 4b) should be displayed at this point.  This will allow you to select the Application Credential that was defined earlier for the Spotify user you wish to add access for.

Check the button next to the Application Credential item that was previously defined, and click `Submit` to start the Spotify authorization process.

_Figure 4b - Select SpotifyPlus OAuth Credential Form_  
<img src="images/DeviceConfig/AddService_01AppCredentialSelect.png?v01_20240225">  

### Step 4c - Spotify Login

Home Assistant OAuth2 security will now open a secure browser window to the Spotify authorization web-site, prompting you for the Spotify login credentials of the user account to be added (see Figure 4c).  

Note that the Spotify login prompt may be bypassed if you have logged into Spotify before and are using cached credentials.  If that is the case, you will see the Authorization Form instead (see Figure 4d).  If this happens, MAKE SURE that the Spotify user display name is the same Spotify account that you entered Application Credentials for!

Enter the Spotify username and password credentials for the user account being added.  

_Figure 4c - Spotify Login Form_  
<img src="images/DeviceConfig/AddService_02SpotifyLogin.png?v01_20240225">  

### Step 4d - Spotify Authorization

Verify that the Spotify account logged in is correct (it will display the account avatar and name above the "Not You?" text just above the agreement text).  If that is NOT the correct account, then click the "Not You?" link, which will prompt you to login to Spotify.com with the correct user account.

Click on `Agree` on the Spotify Authorization Access Form (see Figure 4d) to allow Home Assistant to access Spotify resources on behalf of the specified user account.  

_Figure 4d - Spotify Authorization Access Form_  
  <img src="images/DeviceConfig/AddService_03SpotifyAccessApprove.png?v01_20240225">  
  <img src="images/DeviceConfig/AddService_04SpotifyAccessApprove02.png?v01_20240225">  

### Step 4e - Home Assistant Link Account

Click on `Link Account` (see Figure 4e) to allow Home Assistant to link the OAuth2 Application Credential to Spotify.  

__IMPORTANT__ - Note the hi-lited URL prefix value in the Figure 4e example (top of the page in the URL); this should match the Redirect URI value (e.g. `https://my.home-assistant.io/redirect/oauth`) that you entered for the Spotify Developer Application in [Step 2b - Create Application](#step-2b---create-application).  If it does NOT match, then you will need to modify the Spotify Developer Application settings and add it as an allowed Redirect URI value.  Note that you can specify more than one Redirect URI value in the Spotify Developer Application settings.  You can adjust the Spotify Developer Application settings after this step is complete if need be.

__IMPORTANT__ - Note the `Your Instance URL` value in the Figure 4e example (toward the bottom); this should match the url that you use to access Home Assistant.  You may need to adjust the `http://` to `https://` if you access your instance of Home Assistant via Secure Sockets Layer (SSL).

_Figure 4e - Home Assistant Link Account Form_  
<img src="images/DeviceConfig/AddService_05HALinkAccount.png?v01_20240505">  

### Step 4f - Verify Results

Verify the result (see Figure 4f) and click on `FINISH` to complete the setup for this user if the addition was successful.

_Figure 4f - Integration Added Form_  
<img src="images/DeviceConfig/AddService_06Success.png?v01_20240225">  

Repeat the [SpotifyPlus Integration Install](#spotifyplus-integration-install) steps for each Spotify user account that needs to be added.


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

The Player Options Form (Figure 6b) allows you to customize Spotify Connect Player functionality of the integration.  Adjust the settings to your taste.  Click the `Save` button once you are finished to save your changes, or the `X` button at the top right to cancel without saving.

_Figure 6b - SpotifyPlus Service Player Options Form_  

<img src="images/DeviceConfig/ServiceOptions_02_options_player.png?v01_20250308">   
  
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

### Spotify Web Player Cookie Credentials SP_DC, SP_KEY
These options contain the Spotify Web Player Cookie credentials `sp_dc` and `sp_key` values.

Refer to the [Spotify Web Player Authentication Credentials](#spotify-web-player-authentication-credentials) topic for how to obtain the `sp_dc` and `sp_key` values.  Once you have the values, come back to this point to update the configuration option values.

> [!NOTE]
> The `sp_dc` and `sp_key` options credentials are NOT updated automatically when you change your Spotify password.  You must manually update the `sp_dc` and `sp_key` options on this form if you change your Spotify password via the Spotify Web UI.

__How Do These Credentials Work?__

The Spotify Web Player Authentication Credentials configuration options give the integration the same access as the Spotify Web Player.  The calls to the Spotify Web API are still using your user credentials just like the Spotify Web Player does; there is no extra access that is allowed, and you still have to authorize the access via OAuth2 security (which happens when you login to the Spotify Web Player).  Why this works like this is fully controlled by the underlying Spotify Web API endpoint source code, with the only difference being the authorization access token that is used. 

The (SpotifyPlus integration) need for this configuration arose after the Spotify Developer Team [deprecated various functionality](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) of their Spotify Web API for third-party applications.  This caused various functionality to return different results, or worst case stop working altogether.  Note that applications with existing extended mode Web API access that were relying on these endpoints remain unaffected by this change.  

__Advantages To Configuring These Credentials__

1) Player-related services run under the Spotify Web Player access token, which give them the same access that they have when using them from the Spotify Web Player via a browser.  Chromecast devices that have dropped off the Spotify Player active device list can be re-activated and added back into the device list; Sonos devices will transfer playback under Spotify Connect control.

2) [Previously deprecated functions](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) for accessing Spotify algorithmic content are re-enabled: `GetArtistRelatedArtists`, `GetTrackRecommendations`, `GetTracksAudioFeatures`, `GetFeaturedPlaylists`, `GetCategoryPlaylists`, `GetGenres`.  

3) [Previously deprecated functions](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) for retrieving Spotify music catalog information will now return Spotify algorithmic data: `GetPlaylist`, `GetPlaylistItems`, and `GetPlaylistFavorites`.  

4) For Spotify Free accounts, basic player controls are enabled (pause, resume, next track, volume up / down / mute).

__Disadvantages To NOT Configuring These Credentials__

1) Player-related services run under the Spotify Web API access token, which give them less access than what they have when using them from the Spotify Web Player via a browser.  Chromecast devices that have dropped off the Spotify Player active device list cannot be accessed nor added back into the device list;  Sonos devices will transfer playback control to the Sonos Local Queue, and player functions are controlled via the Sonos Controller API - this happens outside of Spotify Connect control, which causes incorrect information to be displayed on what's really playing on the Sonos device (it's Local Queue) versus what Spotify Connect reports its playing.

2) [Previously deprecated functions](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) for accessing Spotify algorithmic content are disabled, and will raise a `deprecated` exception if called: `GetArtistRelatedArtists`, `GetTrackRecommendations`, `GetTracksAudioFeatures`, `GetFeaturedPlaylists`, `GetCategoryPlaylists`, `GetGenres`.  

3) [Previously deprecated functions](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) for retrieving Spotify music catalog information will not return Spotify algorithmic data: `GetPlaylist`, `GetPlaylistItems`, and `GetPlaylistFavorites`.    This means that items cannot be retrieved for Spotify algorithmic playlists (e.g. "Made For You" content, "Daily Mix n", "Discover Weekly", etc); The `GetPlaylist` function will return a `404 - Resource not found` error if accessing a Spotify algorithmic playlist.

4) For Spotify Free accounts, basic player controls are completely disabled (pause, resume, next track, volume up / down / mute).  You have to use the Spotify Apps (desktop / mobile / web) to control the player.

__Do I Need To Configure These Credentials?__

If things are working for you without configuring them, then I would suggest you not configure them.  Note that the [deprecated functions](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) will return exceptions / limited data, but if you are not utilizing them then no worries.

__Are My Credentials Setup Correctly?__

Before verifying, the SpotifyPlus integration options must be saved; the integration will reload at that point, and subsequently updates its state.  

To verify that your credentials are setup correctly, go to the HA `Settings \ Developer Tools \ States` UI and select the SpotifyPlus media player entry for the user. Look for a state attribute of `sp_user_has_web_player_credentials`, and ensure its value is `true`.  If the attribute value is `false`, then the credentials are NOT setup properly.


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
2024-07-21 09:37:05.784 WARNING (MainThread) [homeassistant.components.media_player] Updating spotifyplus media_player took longer than the scheduled update interval 0:00:01
2024-07-21 09:37:06.790 WARNING (MainThread) [homeassistant.components.media_player] Updating spotifyplus media_player took longer than the scheduled update interval 0:00:01
```

To avoid numerous duplicated log messages, it is recommended that you add the following to your `configuration.yaml` to filter out these warning messages:

```
logger:
  filters:
    # filter spotifyplus media_player log warnings for lengthy Spotify responses.
    homeassistant.components.media_player:
      - "Updating spotifyplus media_player took longer than the scheduled update interval"
```


## OAuth2 Token for TokenType=Authorization_Code Devices
You can ignore this section if you don't utilize OAuth2 Token functionality, which currently only applies to Sonos devices that support Spotify Connect.

The SpotifyPlus integration uses OAuth2 secure token processing for Spotify Connect devices that utilize the `authorization_code` token type.  As of this writing (08/15/2024), it appears that only Sonos devices utilize this type of token authorization for Spotify Connect authentication.  

In order to accomodate this token type, you need to authorize the Spotify Desktop Application for access to your Spotify account via the Spotify Authorization URL.  This will create an OAuth2 authorization access token, which can then be used by SpotifyPlus to authenticate to the device.  This process only needs to be performed once (or when you change your Spotify password), as it will automatically refresh the access token when it expires.

I have created a Python Script to do this for you, but it has to be executed (by you) on your local desktop.  It will open a default browser window and have you authorize the "Allow Spotify to connect to: Spotify for Desktop" request.  You may be prompted to login as part of the authorization if you have not logged in using your desktop before.  It should not matter what operating system you use to execute the script (e.g. Windows, Mac OS, Linux), just as long as it's a desktop and has a default browser available; that said, I have only tested this on Windows, so reach out if you have issues.  Also if using Windows, you will want to use an Administrator MS-DOS Console window - some users have reported failures to run the script when using non-administrator MS-DOS console.

You will need to repeat the python script execution process for each Spotify User account that you will be using with the HA SpotifyPlus integration.

It is important to note that your Spotify login credentials are NOT saved as part of this process; only the token information returned by the Spotify OAuth2 authorization server is stored in the SpotifyPlus Token Cache File.  This file will then be moved to your Home Assistant server once you have authorized all Spotify Login ID's that are used with SpotifyPlus.

To be clear, this is an inconvenient work-around for this issue; but after much trial and error, this is the only way that I could find to do this.  I would much prefer to just login to Spotify using the supplied username and password, but it seems that Spotify is transitioning away from username / password authentication to using OAuth2 authorization for third-party apps.

Use the [Spotify Web Player Cookie Credentials SP_DC, SP_KEY](#spotify-web-player-cookie-credentials-sp_dc-sp_key) integration configuration options UI to configure support for Spotify Connect player control; the Sonos Local Queue will be used for playing content if the credentials setup is not completed.

#### Requirements
- [SpotifyPlus integration (>= 1.0.65) is installed](Device-Configuration-Options#pre-installation-requirements) and properly configured.  
- the device in question natively supports the Spotify Connect ZeroConf API and utilizes the `authorization_code` token type.
- It is recommended that you assign static ip addresses (via router DHCP reservation) to each of your Spotify Connect devices if you have not done so already.
- ensure you have the Spotify Connect Device [Username](./Device-Configuration-Options#spotify-connect-device-username), [Password](./Device-Configuration-Options#spotify-connect-device-password), and [LoginId](./Device-Configuration-Options#spotify-connect-device-loginid) values set.
- Python version 3.11 or greater installed.
- Knowledge of how to run a Python script.

#### Python Environment Setup Instructions
Use any of the following operating-specific instructions to create a new virtual environment for Python on your machine.  This assumes that you already have Python 3.11 (or greater) installed and configured correctly.  Note that the script requires Python 3.11 or greater.  

##### Windows
1) open a new MS-DOS prompt window (e.g. cmd.exe) using Administrator privileges. 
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
  -> `pip install spotifywebapipython`  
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
  -> `python -m venv ./env311`  (creates env311 virtual environment)  
5) execute the following command to switch to the virtual environment.  
  -> `source env311/bin/activate`  
6) execute the following to install script requirements to the virtual environment.  
  -> `pip install spotifywebapipython`  
  -> `pip install lxml`  
7) proceed to the [Token Creation Instructions](#token-creation-instructions).

#### Token Creation Instructions
Prior to downloading the python script, ensure you have followed the instructions in the [Python Environment Setup Instructions](#python-environment-setup-instructions) section of this document.

1) Download the [SpotifyPlus OAuth2 Authorization Token Updater for Spotify](https://github.com/thlucas1/SpotifyWebApiPython/blob/master/docs/include/samplecode/ZeroconfConnect/AuthTokenGenerator.py) Python script to your temporary directory.  Ensure that you do not rename the script to a common Python class name or reserved word (e.g. "token.py"), as it will cause issues when running the script.  It's best to leave the name as `AuthTokenGenerator.py`.

2) Open the script in your editor of choice (e.g. Notepad, etc).

3) Modify the `tokenProfileId` variable; change the `YourSpotifyLoginId` value to your Spotify Login ID value (in canonical format).  This value can be found by logging into the Spotify Developer web-site, and using the [Get Current Users Profile](https://developer.spotify.com/documentation/web-api/reference/get-current-users-profile) page to retrieve the `id` value via the "Try It" functionality.  This value is also the ending portion of your Spotify User URI (e.g. `spotify:user:xxx`, where `xxx` is the `id` value).

4) Note the value of the `tokenStorageFile` variable.  This variable contains the name of the Token Cache File (e.g. `spotifyplus_tokens.json`), and will contain the token(s) that are generated by this process.  This file will be created in the current directory from where the script is ran.

5) Save script changes and exit the editor.

6) execute the python script, using the following command:  
  NOTE - ensure you have switched to the virtual environment created in step 5 of the _Python Environment Setup Instructions_ first.   
  -> `python AuthTokenGenerator.py`  

    Follow the prompts in the script console log.

    Eventually, your default browser should open presenting you with a form (see Figure 6a) that will prompt you to authorize the access.  It may prompt you to login to Spotify first, if you have not done so before in the browser.  
    
    _Figure 6a - Authorize Spotify for Desktop Request_  
    <img src="images/DeviceConfig/Spotify_AuthTokenGenerator_Sonos_01.png?v01_20250105">

    Verify that the Spotify account logged in is you (it will display your account avatar and name above the `Not You?` text just above the green `Continue to the app` button.  If that is NOT your account, then click the `Not You?` link, which will prompt you to login to Spotify.com.

    Click on the green `Continue to the app` button to authorize the access.  
    
    You can then close the browser window (or tab) when prompted to do so (see Figure 6b).

    _Figure 6b - Authorize Spotify for Desktop Response_  
    <img src="images/DeviceConfig/Spotify_AuthTokenGenerator_Sonos_02.png?v01_20250105">

    Follow the prompts in the script console log.

7) Once the script completes, repeat steps 1-6 for each Spotify Login ID that will be used with SpotifyPlus.  The process will create one authorization access token per Login ID in the Token Cache File.

8) Once all access tokens have been created, copy the Token Cache File (e.g. `spotifyplus_tokens.json`) from the script current directory to your Home Assistant server configuration directory that contains persistent storage data.  

    Use the [How to find the HA configuration directory](https://www.home-assistant.io/docs/configuration/#to-find-the-configuration-directory) instructions for how to locate the Home Assistant configuration directory, then the `.storage` directory will be located beneath it.  Here are a few examples of where that may be located on your installation of HA:
    - Home Assistant Operating System (config directory of the installation)  
      `/config/.storage/`
    - Home Assistant Container (config directory that you mounted in your container)  
      `/mnt/data/supervisor/homeassistant/.storage/`
    - Home Assistant Core (config directory passed to the `hass` command)  
      `~/.homeassistant/.storage/`

    Please note that file paths are case-sensitive on some operating systems.

    There are a number of ways to copy the Token Cache File to the Home Assistant server configuration directory.  Here are a few options:

    - via SSH and `nano`.  Check out [this tutorial](https://help.dreamhost.com/hc/en-us/articles/115006413028-Creating-and-editing-a-file-via-SSH) for more information. 
    - via network share.  I do everything on Windows 11, then simply map a drive share to my HA config path; from there it's a simple drag and drop file copy.
    - Home Assistant File Editor add-on.  Check out [this link](https://github.com/home-assistant/addons/blob/master/configurator/README.md) for more information.

9) The process should now be complete.  You do not have to reboot Home Assistant for these changes to take effect.

#### Testing
You can test the changes by simply selecting a Sonos device from the media player source list to transfer playback to the device.

You can also use the [SpotifyPlus Player Transfer Playback](https://github.com/thlucas1/homeassistantcomponent_spotifyplus/wiki/Services-Provided#player-transfer-playback) service, specifying any Sonos device as the target `device_id`:
```
service: spotifyplus.player_transfer_playback
data:
  entity_id: media_player.spotifyplus_john_s
  device_id: "Sonos-Office"
  play: true
  refresh_device_list: true
```

It should transfer to the Sonos device, picking up where it left off from the source player.  You can verify that Spotify Connect is the music source by starting the Sonos Dekstop App, and verifying that the device local queue is not in use - e.g. "Queue (not in use)".


## Google Chromecast Device Support
You can ignore this section if you don't utilize Google Chromecast devices.

As of v1.0.86, the integration supports Spotify Connect devices that are hosted by Google Chromecast devices.  This includes transferring playback to idle Chromecast devices, media control (pause, resume, volume changes, etc), as well as supporting multiple Spotify user accounts.  

Note that the device must still be discoverable via Zeroconf / MDNS advertisement in order to be detected (even if it's idle).  If the device is physically powered off, it will NOT be detected.

Use the [Integration Options - Player](#integration-options---player) configuration options UI to enable this functionality.


## Spotify Web Player Authentication Configuration
The Spotify Web Player Authentication Credentials configuration options give the integration the same access as the Spotify Web Player.  The calls to the Spotify Web API are still using your user credentials just like the Spotify Web Player does; there is no extra access that is allowed, and you still have to authorize the access via OAuth2 security (which happens when you login to the Spotify Web Player).  Why this works like this is fully controlled by the underlying Spotify Web API endpoint source code, with the only difference being the authorization access token that is used. 

The (SpotifyPlus integration) need for this configuration arose after the Spotify Developer Team [deprecated various functionality](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) of their Spotify Web API for third-party applications.  This caused various functionality to return different results, or worst case stop working altogether.  Note that applications with existing extended mode Web API access that were relying on these endpoints remain unaffected by this change.  

__Advantages To Configuring These Credentials__

1) Player-related services run under the Spotify Web Player access token, which give them the same access that they have when using them from the Spotify Web Player via a browser.  Chromecast devices that have dropped off the Spotify Player active device list can be re-activated and added back into the device list; Sonos devices will transfer playback under Spotify Connect control.

2) [Previously deprecated functions](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) for accessing Spotify algorithmic content are re-enabled: `GetArtistRelatedArtists`, `GetTrackRecommendations`, `GetTracksAudioFeatures`, `GetFeaturedPlaylists`, `GetCategoryPlaylists`, `GetGenres`.  

3) [Previously deprecated functions](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) for retrieving Spotify music catalog information will now return Spotify algorithmic data: `GetPlaylist`, `GetPlaylistItems`, and `GetPlaylistFavorites`.  

4) For Spotify Free accounts, basic player controls are enabled (pause, resume, next track, volume up / down / mute).

__Disadvantages To NOT Configuring These Credentials__

1) Player-related services run under the Spotify Web API access token, which give them less access than what they have when using them from the Spotify Web Player via a browser.  Chromecast devices that have dropped off the Spotify Player active device list cannot be accessed nor added back into the device list;  Sonos devices will transfer playback control to the Sonos Local Queue, and player functions are controlled via the Sonos Controller API - this happens outside of Spotify Connect control, which causes incorrect information to be displayed on what's really playing on the Sonos device (it's Local Queue) versus what Spotify Connect reports its playing.

2) [Previously deprecated functions](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) for accessing Spotify algorithmic content are disabled, and will raise a `deprecated` exception if called: `GetArtistRelatedArtists`, `GetTrackRecommendations`, `GetTracksAudioFeatures`, `GetFeaturedPlaylists`, `GetCategoryPlaylists`, `GetGenres`.  

3) [Previously deprecated functions](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) for retrieving Spotify music catalog information will not return Spotify algorithmic data: `GetPlaylist`, `GetPlaylistItems`, and `GetPlaylistFavorites`.    This means that items cannot be retrieved for Spotify algorithmic playlists (e.g. "Made For You" content, "Daily Mix n", "Discover Weekly", etc); The `GetPlaylist` function will return a `404 - Resource not found` error if accessing a Spotify algorithmic playlist.

4) For Spotify Free accounts, basic player controls are completely disabled (pause, resume, next track, volume up / down / mute).  You have to use the Spotify Apps (desktop / mobile / web) to control the player.

__Do I Need To Configure These Credentials?__

If things are working for you without configuring them, then I would suggest you not configure them.  Note that the [deprecated functions](https://developer.spotify.com/blog/2024-11-27-changes-to-the-web-api) will return exceptions / limited data, but if you are not utilizing them then no worries.


## Spotify Web Player Authentication Setup
As of release v1.0.101, use the [Integration Options - Player](#integration-options---player) configuration options UI to enable this functionality.  The Token Cache File setup method is still supported, but takes more effort to setup.

The Spotify Web Player authentication credentials are stored in a session cookie that is loaded when you open a browser to the [Spotify Web Player](https://open.spotify.com), and successfully authenticate / login to the Spotify Web Player application.  The authentication credentials are stored in the browser session cookie under the `sp_dc` and `sp_key` values.  

The SpotifyPlus integration cannot read the authentication credentials that are stored in the browser session cookie, so they need to be manually copied (by you) and placed in the SpotifyPlus Token Cache File (e.g. `spotifyplus_tokens.json`).  This allows SpotifyPlus to read the contents of the credentials, and use them in the authentication process to the Spotify Web API endpoints.

> [!NOTE]
> The SpotifyPlus Token Cache File credentials are NOT updated automatically when you change your Spotify password.  You must manually update the `sp_dc` and `sp_key` settings in the Token Cache File if you change your Spotify password via the Spotify Web UI.

Use the [Spotify Web Player Authentication Credentials](#spotify-web-player-authentication-credentials) instructions below to obtain the `sp_dc` and `sp_key` values.  Once you have the values, come back to this point to create (or update) the SpotifyPlus Token Cache File entry.

The following entry must be added to the SpotifyPlus Token Cache File to enable restricted device support (e.g. Chromecast, Sonos, etc).  The file uses the standard JSON format, so JSON formatting rules apply.

```
    "SpotifyWebPlayerCookieCredentials/Shared/<your_spotify_loginid>": {
        "sp_dc": "<sp_dc>",
        "sp_key": "<sp_key>",
        "token_type": "CookieCredentials"
    }
```

Make the following adjustments to the above entry with your equivalent values:
* `<your_spotify_loginid>` - contains your Spotify canonical loginid value; it must exactly match the value contained in the [Spotify Connect Device LoginId](#spotify-connect-device-loginid) configuration option entry.  
* `<sp_dc>` - contains the `sp_dc` authentication credential value.  
* `<sp_key>` - contains the `sp_key` authentication credential value.  

Once you have made the adjustments, add the entry to the SpotifyPlus Token Cache File located in the `.storage` sub-directory of your Home Assistant server configuration directory.  

Figure 1 - _`<config>/.storage/spotifyplus_tokens.json`_  
If the file is empty, just add the entry with the beginning `{` bracket and ending `}` bracket, like so:
```
{
    "SpotifyWebPlayerCookieCredentials/Shared/<your_spotify_loginid>": {
        "sp_dc": "<sp_dc>",
        "sp_key": "<sp_key>",
        "token_type": "CookieCredentials"
    }
}
```
If you have multiple accounts that you want to add (or if there are other token entries in the file), add a comma after the closing `}` bracket of the final entry and add the new token entry after it.  Like so:
```
{
    "SpotifyWebPlayerCookieCredentials/Shared/<your_spotify_loginid_01>": {
        "sp_dc": "<sp_dc>",
        "sp_key": "<sp_key>",
        "token_type": "CookieCredentials"
    },  <----- add comma after last entry closing bracket
    "SpotifyWebPlayerCookieCredentials/Shared/<your_spotify_loginid_02>": {
        "sp_dc": "<sp_dc>",
        "sp_key": "<sp_key>",
        "token_type": "CookieCredentials"
    }
}
```

Use the [How to find the HA configuration directory](https://www.home-assistant.io/docs/configuration/#to-find-the-configuration-directory) instructions for how to locate the Home Assistant configuration directory, then the `.storage` directory will be located beneath it.  Here are a few examples of where that may be located on your installation of HA:  
  - Home Assistant Operating System (config directory of the installation)  
    `/config/.storage/`
  - Home Assistant Container (config directory that you mounted in your container)  
    `/mnt/data/supervisor/homeassistant/.storage/`
  - Home Assistant Core (config directory passed to the `hass` command)  
    `~/.homeassistant/.storage/`

If the Token Cache File does not exist in that location then you will need to create it.  Note that file paths are case-sensitive on some operating systems.  The [Home Assistant File Editor add-on](https://github.com/home-assistant/addons/blob/master/configurator/README.md) can be used to create / edit the Token Cache File.

### Spotify Web Player Authentication Setup Verification

The final step is to verify the authentication credentials are setup correctly.

Before verifying, the SpotifyPlus integration must be reloaded in order to update its state.  Use the HA `Settings \ Devices and Services \ SpotifyPlus` integration form, click the 3 dots menu next to the SpotifyPlus service entry, and click `Reload` to force the service instance to restart.  You can also restart HA if you wish (reload service is faster though).

To verify that your credentials are setup correctly, go to the HA `Settings \ Developer Tools \ States` UI and select the SpotifyPlus media player entry for the user. Look for a state attribute of `sp_user_has_web_player_credentials`, and ensure its value is `true`.  If the attribute value is `false`, then the credentials are not setup properly.


## Spotify Web Player Authentication Credentials
Use the following instructions to obtain the `sp_dc` and `sp_key` authentication credential values.

__If using Chrome-based or Firefox Browser__
1) Open a new Incognito browser window to [Spotify.com](https://open.spotify.com) and login to Spotify.  You may not have to login if you have previously logged in.
2) Open Developer Tools menu of the browser by pressing `F12`, or `Command+Option+I` (Mac), or `Control+Shift+I`.
3) Display Application section settings.
4) In the menu on the left go into `Storage` / `Cookies` / `https://open.spotify.com`.
5) Find the `sp_dc` and `sp_key` entries, and copy the values to a temporary.
6) Close the window without logging out; IMPORTANT - do not logout, as it will destroy the cookies, and you will have to do this all over again.

Once you have the `sp_dc` and `sp_key` values, you can then paste them into the SpotifyPlus Token Cache File entry for the specified user.


## librespot Device Support
You can ignore this section if you don't utilize librespot, spotifyD, or Spotify Connect AddOn services.

The integration supports Spotify Connect devices that are hosted by applications that utilize the [librespot library](https://github.com/librespot-org/librespot) for playback control (e.g. [spotifyd](https://github.com/Spotifyd/spotifyd), [Spotify Connect AddOn](https://github.com/hassio-addons/addon-spotify-connect), etc).  

The application must utilize librespot `discovery mode`, so that it will advertise its available Spotify Connect device(s) via the Zeroconf / mDNS protocol.  __The integration does not support librespot applications that utilize the non-discovery mode of librespot.__  If not ran in "discovery mode", the Spotify Connect device(s) will not be registered to Zeroconf and the integration will not be able to find the device(s).

You must also generate a librespot `credentials.json` file that contains cached Spotify credentials.  The contents of this file will not change, unless you change your Spotify password.  

The location of the file can vary depending on the application that you are using - refer to the following topics for application-specific details:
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
The SpotifyPlus librespot Credentials File is located in the Home Assistant configuration directory's persistent storage data sub-directory (e.g. `<configuration directory>\.storage`).  

Use the [How to find the HA configuration directory](https://www.home-assistant.io/docs/configuration/#to-find-the-configuration-directory) instructions for how to locate the Home Assistant configuration directory, then the `.storage` directory will be located beneath it.  Here are a few examples of where that may be located on your installation of HA:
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

Use the following steps to generate the librespot credentials file for the `raspotify` service (process steps were copied from the [librespot OAuth](https://github.com/librespot-org/librespot/wiki/Options#oauth) github wiki page).

> [!NOTE]
> You will need to re-run the following steps if you change your Spotify password in the future.

  1. Open a terminal window, and run the following command to initiate the librespot OAuth process.
    `librespot --cache ./ --enable-oauth`

  2. If there is no existing cached credentials in the specified directory, you will see a message similar to this:  
      ```
      [INFO  librespot] librespot 0.5.0-dev b68516c (Built on 1980-01-01, Build ID: 315532800, Profile: debug)
      Browse to: https://accounts.spotify.com/authorize?response_type=code&client_id=...
      ```
  3. Copy / paste the provided `Browse to:` URL in your web browser to complete the login process.  You will basically login to Spotify with your user-id and password, and click on the "Accept" button to authorize the access.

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

__IMPORTANT__ - this should be done from a machine on the same network where you run your Spotify client (e.g. Spotify Desktop) from, ensuring no proxy is in use that may interfere with Zeroconf connectivity.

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

2) Open the Spotify Desktop client from a machine on the same network as you ran this, ensuring no proxy is in use that may interfere with zeroconf.  Note that the Spotify Mobile client does not find devices immediately like the Spotify Desktop client does.  It is suggested that you use the Spotify Desktop client for this process.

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
  - [Spotify Web Player Authentication Credentials](#spotify-web-player-authentication-credentials) (e.g. `sp_dc` and `sp_key` values)  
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
Regardless of whether you have a dynamic or static device id, the device id WILL disappear from the Spotify Web API available device list once the session or application has been shut down or a period of inactivity has passed (e.g. approximately 10 minutes).  In this case, you need a way of "waking up" the device so that a Spotify Connect client will re-add it to the active device list.

#### Requirements
- [SpotifyPlus integration (>= 1.0.28) is installed](Device-Configuration-Options#pre-installation-requirements) and properly configured.  
- the device in question natively supports the Spotify Connect ZeroConf API.  You will need to consult the manufacturer specifications of the device to determine if it supports Spotify Connect or not.
- It is recommended that you assign static ip addresses (via router DHCP reservation) to each of your Spotify Connect devices if you have not done so already.
- ensure you have the Spotify Connect Device [Username](./Device-Configuration-Options#spotify-connect-device-username) and [Password](./Device-Configuration-Options#spotify-connect-device-password) values set.

__The Solution (for ALL devices)__  
The easiest way to solve this is to utilize the [Player Activate Devices](./Services-Provided#player-activate-devices) service.  This service activates all static Spotify Connect player devices, and (optionally) switches the active user context to the current user context.  Note that this will disconnect other users from all spotify connect player devices defined to the local network.

__Example YAML__
```
service: spotifyplus.player_activate_devices
data:
  entity_id: media_player.spotifyplus_john_s
  verify_user_context: true
  delay: 0.5
```

__The Solution (for INDIVIDUAL devices)__  
Prior to re-connecting, we must discover details of the device using the [SpotifyPlus ZeroConf Discover Devices](Services-Provided#zeroconf-discover-devices) service.  This will return the various details that are used to call the ZeroConf Connect service, namely the ip address, port, and CPath of the device.  Use the following service call to get that information:
```
service: spotifyplus.zeroconf_discover_devices
data:
  entity_id: media_player.YOUR_SPOTIFYPLUS_ENTITY_ID
  timeout: 2
```
This will generate a similar response like the following (abbreviated for brevity) for each device that supports Spotify Connect on your local network.  In this example, I am only listing one device (my Bose ST-10):
```
user_profile:
  display_name: John Smith
  email: jsmith@maildomain.com
  id: 3758dfdsfjk435hjk6k79lm0n3c4
  product: premium
  ...
result:
  - DeviceName: Bose-ST10-1
    HostIpv4Address: 192.168.1.81
    HostIpPort: 8200
    SpotifyConnectCPath: /zc
    SpotifyConnectVersion: "1.0"
...
```
The key pieces of information that we want are:
- `HostIpv4Address` - IPV4 address at which the Spotify Connect Zeroconf API can be reached on the Spotify Connect device (e.g. '192.168.1.81').
- `HostIpPort` - Port number at which the Spotify Connect Zeroconf API can be reached on the Spotify Connect device (e.g. 8200).
- `SpotifyConnectCPath` - Spotify Connect Zeroconf API CPath property value (e.g. '/zc').
- `SpotifyConnectVersion` - Spotify Connect Zeroconf API version number that the device supports (e.g. '1.0').

Armed with these four values, we can then issue a call to the [SpotifyPlus ZeroConf Connect](Services-Provided#zeroconf-device-connect) service to re-connect the device.  In summary, this service causes the device to re-authenticate to Spotify Connect using supplied user credentials.  You can also perform a user account switch if you have multiple Spotify accounts in play.  

Use the following service call to re-connect the device.  Note that you will need to change the `entity_id`, `host_ipv4_address`, `host_ip_port`, `cpath`, `version` to the equivalent values returned from the `zeroconf_discover_devices` call.  You will also need to supply your Spotify user credentials (`username`, `password`) that you use to login to Spotify with.

The example for my Bose ST-10 looks like this:
```
service: spotifyplus.zeroconf_device_connect
data:
  entity_id: media_player.YOUR_SPOTIFYPLUS_ENTITY_ID
  host_ipv4_address: 192.168.1.81
  host_ip_port: 8200
  cpath: "/zc"
  version: "1"
  use_ssl: false
  username: yourusername@mail.com
  password: yourpassword
  pre_disconnect: true
  verify_device_list_entry: true
```

Once the `zeroconf_device_connect` completes, the device should appear in the device list of the Spotify Connect player client.

You can then issue a call to the [Transfer Playback Service](Services-Provided#player-transfer-playback) to transfer play to the Spotify Connect Player device name, like so:
```
service: spotifyplus.player_transfer_playback
data:
  entity_id: media_player.YOUR_SPOTIFYPLUS_ENTITY_ID  
  device_id: "Bose-ST10-1"  # Could also use device id if you want
  play: true
```
