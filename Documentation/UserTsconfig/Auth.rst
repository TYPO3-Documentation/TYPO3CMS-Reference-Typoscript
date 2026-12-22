..  include:: /Includes.rst.txt
..  index:: Backend; Redirect after login
..  _user-auth:

====
auth
====

The `auth` key is used for configuration of authentication services.

..  contents::
    :depth: 2

..  _user-auth-properties:

Properties
==========

..  confval-menu::
    :name: auth
    :display: table
    :type:

..  _user-auth-be-redirecttourl:

..  confval:: auth.BE.redirectToURL
    :name: user-auth-be-redirectToURL
    :type: string

    ..  deprecated:: 14.0
        The TSconfig option :tsconfig:`auth.BE.redirectToURL` has been
        deprecated in TYPO3 v14.

        If a redirect after a successful backend login is required, it is
        recommended to create custom PSR-15 middleware to handle the
        redirection.

..  _user-auth-mfa-required:

auth.mfa.required
-----------------

..  confval:: auth.mfa.required
    :name: user-auth-mfa-required
    :type: :ref:`boolean <data-type-boolean>`

    Require multi-factor authentication for a user. This overrules the global configuration
    and can therefore also be used to unset the requirement by using `0` as value.

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/user.tsconfig

        auth.mfa.required = 1

..  _user-auth-mfa-disableproviders:

auth.mfa.disableProviders
-------------------------

..  confval:: auth.mfa.disableProviders
    :name: auth.mfa.disableProviders
    :type: :ref:`string <data-type-string>`, comma separated list of strings
    :Example: :ref:`Example: Disable a multi-factor authentication provider <user-auth-mfa-disableproviders-example>`

    Disable multi-factor authentication providers for the current user or group.
    It overrules the configuration from the Backend usergroup "Access List". This
    means, if a provider is allowed in "Access List" but disallowed with TSconfig,
    it will be disallowed for the user or user group.

..  _user-auth-mfa-recommendedprovider:

auth.mfa.recommendedProvider
----------------------------

..  confval:: auth.mfa.recommendedProvider
    :name: auth.mfa.recommendedProvider
    :type: :ref:`string <data-type-string>`
    :Example: :ref:`Example: Set a recommended multi-factor authentication provider <user-auth-mfa-recommendedprovider-example>`

    Set a recommended multi-factor authentication provider on a per user or user group basis, which overrules
    the global configuration.

..  _user-auth-mfa-example:

Examples
========

..  _user-auth-mfa-disableproviders-example:

Example: Disable a multi-factor authentication provider
-------------------------------------------------------

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/user.tsconfig

    auth.mfa.disableProviders := addToList(totp)

..  _user-auth-mfa-recommendedprovider-example:

Example: Set a recommended multi-factor authentication provider
---------------------------------------------------------------

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/user.tsconfig

    auth.mfa.recommendedProvider = totp
