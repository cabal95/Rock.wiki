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

# 