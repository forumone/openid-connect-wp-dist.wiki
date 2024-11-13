A simple client that provides SSO or opt-in authentication against a generic OAuth2 Server implementation.

## Description

This plugin allows to authenticate users against OpenID Connect OAuth2 API with Authorization Code Flow.
Once installed, it can be configured to automatically authenticate users (SSO), or provide a "Login with OpenID Connect"
button on the login form. After consent has been obtained, an existing user is automatically logged into WordPress, while 
new users are created in WordPress database.

## Installation

### Manual ###

1. Upload to the `/wp-content/plugins/` directory.
2. Activate the plugin.
3. Browse to `Settings > WP-CFM` to configure.

### Git Updater ###

1. Download the free version, or purchase the premium version, of the [Git Updater plugin](https://git-updater.com/).
2. Upload to the `/wp-content/plugins/` directory.
3. Activate the plugin.
4. Follow the plugin [installation instructions](https://git-updater.com/knowledge-base/remote-installation/) on the Git Updater website.

### Composer

[OpenID Connect Generic on packagist](https://packagist.org/packages/forumone/openid-connect-wp)

Installation:

`composer require forumone/openid-connect-wp`
