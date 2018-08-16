This is a collection of thoughts on possibly implementing 2FA authentication in Rock.

# Overview

* 2FA would be optionally enabled on a per-user basis.
* 2FA could be disabled by a setting in web.config (in case suddenly networking is not working so that Admins can get back in and fix things).
* 2FA would feature E-mail and SMS initially but should be written in a way to support push notifications and a dedicated "authenticator app" that would allow Yes/No responses in addition to the user manually typing the code in - as well as other possible methods (such as a voice call via Twilio).
* Global Attribute to set how many days (hours?) before a re-authentication is required. Example, if set to 7 days then I would still need to log in with username/password each time I open my browser, but it would only do the 2FA every 7 days IF I am using the same browser. Basically, store a secondary cookie that indicates when 2FA was last verified on that browser/device.
* API would support 2FA with a new endpoint.

# Per-user Settings

The thought is to set the 2FA flag on the `UserLogin` entity rather than on the Person record.

Upside: This would allow the one login to require 2FA (say a database login) but another login to not require 2FA (say an AD login).

Downside: 2FA might end up bypassed unexpectedly if you create a new login for an existing user but forget to enable 2FA on that login, despite it being enabled on the other login. This means more Admin work is required to make sure you are not allowing staff to have multiple logins.

We had considered making this a per-site setting, but the issue is the API. The API is so powerful that you can use it to bypass 2FA if you want by logging in as an Admin to the API, updating the site to not require 2FA, and then logging into the Rock site.

# Disable via web.config

Whether it's a web.config file or some file in `App_Data`, there should be some way for an admin to temporarily disable 2FA. For example, if moving a production database to development, you might have a script that disables SMS and Email, which would disable 2FA from working too and leave you locked out. Also if you are having network issues, or need to switch Email servers, etc.

# 2FA Providers

Some sort of provider system should be implemented (whether a public one that plugins can leverage or just an internal one) so that we can fairly easily add new methods. Initially SMS and Email would be provided.

## Developer thoughts

My thought is that each Provider should have a method that is something like:

```c#
public IList<TwoFactorChallenge> GetChallengesForPerson( Person person ) { ... }
```

The challenge would contain information such as an `Data` and `Description` that would be displayed to the user. The Description is displayed and if they pick that challenge then the Data is passed back in another method to initiate that challenge. For example, the SMS component might return these first two items while the Email component returns the last:

1. Data = `555-555-1234` (encrypted); Description = `Send a code via text message to xxx-xxx-x234`
2. Data = `555-555-7288` (encrypted); Description = `Send a code via text message to xxx-xxx-x288`
3. Data = `teddecker@inbox.com` (encrypted); Description `Send a code via e-mail to te*****@in******`

The reason to encrypt the data is so the user cannot simply view source on the page and see the full phone numbers or e-mail addresses. So the SMS component would look at the Person record and see that two numbers have SMS enabled and return two challenges. The Email component would see that there is a valid e-mail and return a challenge for that (I think there is plans for "alternate e-mails" that would be lookup only, those might be supported too).

# Device Authentication (time to live)

Basically, what we are authenticating is the "device", that is the web browser. We store a secondary cookie in the browser saying it's a "known device". This cookie is updated anytime a 2FA is performed and has encoded in it the most recent UserName that was verified as well as when it was verified.

Coupled with that is a global setting for now long 2FA is good for. Meaning, if you set it to 48 hours, then anytime a login is performed, if the time since the last 2FA was performed is greater than 48 hours a new 2FA login is required. This would allow each church to decide how often 2FA is performed. Daily, Weekly, Monthly, etc.

## Example

So lets look at an example. Let's assume the 2FA TTL is set to 7 days.

1. User logs in on Desktop on Jan 1 and has to perform 2FA.
2. User logs in on Desktop on Jan 2 and skips 2FA.
3. User logs in on Laptop on Jan 4 and has to perform 2FA (because this browser doesn't have 2FA cookie).
4. User logs in on Desktop on Jan 5 and skips 2FA.
5. User logs in on Desktop on Jan 8 and has to perform 2FA (because it has been more than 7 days on the Desktop).

# API

If a username is marked as 2FA, the current API login endpoint will throw an error stating that 2FA is required (and possibly a response header `X-ROCK-TWOFACTOR: Required` would be added). This would prevent 2FA logins from doing a standard login. If the `.ROCK` login cookie already exists it will be accepted by the other endpoints as valid - so if the user logs into Rock with 2FA and one of the pages has a block that uses the API to pull data, it will still accept their login as valid - they just would not be able to user the `/api/Auth/Login` endpoint.

There are two ways we can handle API login:

1. A new endpoint, `/api/Auth/Login2FA`, to handle 2FA logins via the API. The original login endpoint would be called, and then when the `X-ROCK_TWOFACTOR` header is seen it would switch to the new endpoint. The initial request would send the username and password and would then return a list of challenges to pick from. The app would present these to the user, allow them to pick one and then again send the username and password along with the chosen challenge method back to the server. Finally, once the user enters the access code they would send a third request, again with the username, password and the challenge code to validate the login.
2. We could use an OAUTH style login that would send the user to a web page to do the actual authentication and then give back the authenticated cookie.

# Support for "no code" challenge responses

A "new" way of 2FA that is becoming popular is the ability to authorize a login without requiring the code be entered. Many of the "... Authenticator" apps on the iOS App Store do this. The app gets a push notification and displays the code AND a set of Approve/Deny buttons. The user can either enter the code in the web browser, or just tap the Approve button in the app and it will send something back to the server saying its okay to login.

I think it would be smart to include support for this so that it can be implemented down the road as this would 1) be cheaper than text messages and 2) provide a faster way for users to login and thus reduce the push back during implementation.

On a web login, this would be done using a SignalR socket back to the server so that we can tell the browser authentication has succeeded (we can either set the cookie at the same time if browsers allow or the browser can simply refresh and be given the cookie).

On an API login, this would probably be an every 1 second poll while waiting for the user to enter the code to see if the authorization came through by other means.