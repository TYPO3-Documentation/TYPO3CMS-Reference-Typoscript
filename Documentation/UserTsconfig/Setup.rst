..  include:: /Includes.rst.txt
..  index::
    User settings; override
    User settings; default
..  _usersetup:
..  _user-setup:

=====
setup
=====

Default values and override values for the :guilabel:`User Settings` module.

The :guilabel:`User > User settings` module may only represent a subset of the options from the table below.

..  figure:: /Images/GeneratedScreenshots/UserSettings/UserSettings.png
    :alt: Default values and overriding values in the "User > User settings" module

    Default values and overriding values in the :guilabel:`User > User settings` module

The following properties are available:

..  _user-setup-properties:

Properties
==========

..  confval-menu::
    :name: user-setup
    :display: table
    :type:
    :default:

    ..  _user-setup-default:

    ..  rubric:: setup.default.[someProperty]

    ..  confval:: setup.default.[someProperty]
        :name: user-setup-default
        :type: any

        With this property you can set *default* values. In case a backend user may override these settings
        using its :guilabel:`User Settings` module the default settings will be overridden
        for this specific backend user. To change the defaults for users with this
        property only affects *new* users who did not login yet. It is usually not
        possible to set new defaults for users who already logged in, at least once.
        The only way to apply new defaults to existing users is by
        :guilabel:`Reset Backend User Preferences`
        in the :guilabel:`System > Maintenance` section of the install tool.

        ..  literalinclude:: _Setup/_user-setup-default.tsconfig
            :language: typoscript
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

    ..  _user-setup-override:

    ..  rubric:: setup.override.[someProperty]

    ..  confval:: setup.override.[someProperty]
        :name: user-setup-override
        :type: mixed

        This forces values for the properties of the list below, a user can not override these
        setting in its :guilabel:`User settings` module. So, overriding values will be impossible for the
        user to change himself and no matter what the current value is, the overriding
        value will overrule it.

        ..  attention::
            There is a tricky aspect to these `setup.override`: If first you have set a
            value by `setup.override` and then remove it again, you will experience
            that the value persists to exist. This is because it is saved in the
            backend user's profile. Therefore, if you have once set a value, do
            *not* remove it again but rather set it blank if you want to disable
            the effect again!

    ..  _user-setup-fields-fieldname-disabled:

    ..  rubric:: setup.fields.[fieldName].disabled

    ..  confval:: setup.fields.[fieldName].disabled
        :name: user-setup-fields-fieldName-disabled
        :type: :ref:`boolean <data-type-boolean>`

        On top of being able to set default values or override them, it is also possible to
        hide fields in the :guilabel:`User Settings` module, using `setup.fields.[fieldName].disabled = 1`.

        You can find the names of the fields in the :guilabel:`Configuration`
        module, in the
        :guilabel:`$GLOBALS['TCA'] (Table configuration array)` tree under
        `be_users` > `columns` > `user_settings` > `columns`.
        Fields that extensions add using the deprecated
        `$GLOBALS['TYPO3_USER_SETTINGS']` array are in the
        :guilabel:`$GLOBALS['TYPO3_USER_SETTINGS'] (User Settings Configuration)`
        tree.

        ..  versionchanged:: 14.2
            :changelog: feature-108843-1738600001

            The fields of the :guilabel:`User Settings` module are defined in
            the TCA of the `be_users` table.

        Example:

        ..  literalinclude:: _properties.typoscript
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

    ..  index::  User settings; Format of window title in backend

    ..  _user-setup-backendtitleformat:

    ..  rubric:: backendTitleFormat

    ..  confval:: backendTitleFormat
        :name: user-setup-backendTitleFormat
        :type: :ref:`string <data-type-string>`

        Format of window title in backend. Possible values:

        `titleFirst`
            [title] · [sitename]
        `sitenameFirst`
            [sitename] · [title]

    ..  index:: User settings; Copy levels

    ..  _user-setup-copylevels:

    ..  rubric:: copyLevels

    ..  confval:: copyLevels
        :name: user-setup-copyLevels
        :type: positive integer

        Recursive Copy: Enter the number of page sub-levels to include, when a page is copied

    ..  index:: File upload; In doc module

    ..  _user-setup-edit-docmoduleupload:

    ..  rubric:: edit_docModuleUpload

    ..  confval:: edit_docModuleUpload
        :name: user-setup-edit-docModuleUpload
        :type: :ref:`boolean <data-type-boolean>`

        Allow file upload directly from file reference fields within backend forms.

        ..  note::
            The uploaded file will be stored in the default upload folder,
            see :ref:`user TSconfig <useroptions-defaultuploadfolder>` and :ref:`page TSconfig <pagedefaultuploadfolder>`

    ..  _user-setup-emailmeatlogin:

    ..  rubric:: emailMeAtLogin

    ..  confval:: emailMeAtLogin
        :name: user-setup-emailMeAtLogin
        :type:  boolean

        Notify me by email, when somebody logs into my account

    ..  _user-setup-lang:

    ..  rubric:: lang

    ..  confval:: lang
        :name: user-setup-lang
        :type: language-key

        One of the language keys. For current options see
        :ref:`Supported languages <t3coreapi:i18n_languages>`, for example `dk`, `de`, `es` etc.

    ..  _user-setup-neverhideatcopy:

    ..  rubric:: neverHideAtCopy

    ..  confval:: neverHideAtCopy
        :name: user-setup-neverHideAtCopy
        :type: :ref:`boolean <data-type-boolean>`

        If set, then the hideAtCopy feature for records in TCE will not be used.

    ..  _user-setup-showhiddenfilesandfolders:

    ..  rubric:: showHiddenFilesAndFolders

    ..  confval:: showHiddenFilesAndFolders
        :name: user-setup-showHiddenFilesAndFolders
        :type: :ref:`boolean <data-type-boolean>`

        If set, hidden files and folders will be shown in the
        :guilabel:`Media`.

    ..  _user-setup-startmodule:

    ..  rubric:: startModule

    ..  confval:: startModule
        :name: user-setup-startModule
        :type: :ref:`string <data-type-string>`

        Name of the module that is called when the user logs into the backend, for
        example `web_layout`, `web_list`, `web_view`, `web_info`, `web_ts` etc.

    ..  _user-setup-titlelen:

    ..  rubric:: titleLen

    ..  confval:: titleLen
        :name: user-setup-titleLen
        :type: positive integer

        Maximum length of rendered record titles in the backend interface.
        It is used in several places: page tree, edit masks, workspace module, etc.

        ..  tip::
            To find out where this setting is applied, set it to a low number.
