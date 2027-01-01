..  include:: /Includes.rst.txt
..  index:: TCEMAIN
..  _pagetcemain:
..  _pagetcemain-properties:

=======
TCEMAIN
=======

Configuration for the TYPO3 Core Engine (DataHandler). For general information, see
the :ref:`according section of TYPO3 Explained <t3coreapi:tce>`.

..  _pagetcemain-properties-2:

Properties
==========

..  contents::
    :depth: 2
    :local:

..  index:: Clear cache; On saving record
..  _pagetcemain-clearcachecmd:

clearCacheCmd
-------------

..  confval:: clearCacheCmd
    :name: tcemain-clearCacheCmd
    :type: List of integers, `all`, `pages` or tags

    This allows you to have the frontend cache for additional pages cleared when saving
    to some page or branch of the page tree.

    It it possible to trigger clearing of all caches or just the pages cache. It is also
    possible to target precise pages either by referring to their ID numbers or to tags
    that are attached to them.

    Attaching tags to page cache is described in the :ref:`TypoScript Reference <t3tsref:stdwrap-addpagecachetags>`.

..  _pagetcemain-clearcachecmd-example:

Example: Clear the cache for certain pages when a record is changed
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_clearcachecmd.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  note::

    In order for the :typoscript:`pages` and :typoscript:`all` commands to work for non-admin users,
    make sure to set :typoscript:`options.clearCache.pages = 1` or :typoscript:`options.clearCache.all = 1` accordingly
    in the user TSconfig.

..  index:: Clear cache; Disable
..  _pagetcemain-clearcache-disable:

clearCache_disable
------------------

..  confval:: clearCache_disable
    :name: tcemain-clearCache_disable
    :type: :ref:`boolean <data-type-boolean>`

    If set, then the automatic clearing of page cache when records are edited etc. is disabled.
    This also disables the significance of the two options
    :ref:`clearCache_pageSiblingChildren <pagetcemain-clearcache-pagesiblingchildren>`
    and :ref:`clearCache_pageGrandParent <pagetcemain-clearcache-pagegrandparent>`

..  index:: Clear cache; On saving child page
..  _pagetcemain-clearcache-pagegrandparent:

clearCache_pageGrandParent
--------------------------

..  confval:: clearCache_pageGrandParent
    :name: tcemain-clearCache_pageGrandParent
    :type: :ref:`boolean <data-type-boolean>`

    If set, then the grand parent of a page being edited will have the page cache cleared.

..  index:: Clear cache; On saving sibling page
..  _pagetcemain-clearcache-pagesiblingchildren:

clearCache_pageSiblingChildren
------------------------------

..  confval:: clearCache_pageSiblingChildren
    :name: tcemain-clearCache_pageSiblingChildren
    :type: :ref:`boolean <data-type-boolean>`

    If set, then children of all siblings of a page being edited will have the page cache cleared.

    Default is that when a page record is edited, the cache for itself, the parent, and siblings (same level) is cleared.

..  index:: Copy record; Disable hide
..  _pagetcemaintables-disablehideatcopy:

disableHideAtCopy
-----------------

..  confval:: disableHideAtCopy
    :name: tcemain-disableHideAtCopy
    :type: :ref:`boolean <data-type-boolean>`

    Disables the :ref:`hideAtCopy TCA feature <t3tca:ctrl-reference-hideatcopy>` if
    configured for the table.

..  _pagetcemaintables-disablehideatcopy-example:

Example: Do not hide pages when they are copy-pasted
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_disablehideatcopy.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

These settings adjust that a page which is copied will neither have "(copy X)" appended nor be hidden.

The last page in this tree, labeled "Test", is used as original to be copied. The first sub page was
copied using the settings from the above example: It is labeled "Test" and is visible exactly like
the original page. The page "Test (copy 1)" in the middle was in contrast copied in default mode:
The page is hidden and the "(copy X)" suffix is added, if another page with the same named existed already.

..  figure:: /Images/GeneratedScreenshots/List/PageCopyWithSuffix.png
    :alt: Hidden page with added suffix after copying its original page

    Hidden page with added suffix after copying its original page

..  _pagetcemaintables-disablehideatcopy-example-apply-disablehideatcopy:

Example: Apply disableHideAtCopy as default to all tables
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEMAIN.default {
      disableHideAtCopy = 1
    }


..  index:: Copy record; Disable prepend string (copy)
..  _pagetcemaintables-disableprependatcopy:

disablePrependAtCopy
--------------------

..  confval:: disablePrependAtCopy
    :name: tcemain-disablePrependAtCopy
    :type: :ref:`boolean <data-type-boolean>`

    Disable the :ref:`prependAtCopy TCA feature <t3tca:ctrl-reference-prependatcopy>` if
    configured for the table.

    The word "prepend" is misleading. The "(copy)" label is actually *appended* to the record title.

..  _pagetcemaintables-disableprependatcopy-example:

Example: Do not append the "(copy)" label to newly copied pages
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_disableprependatcopy.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

These settings adjust that a page which is copied will neither have "(copy X)" appended nor be hidden.

The last page in this tree, labeled "Test", is used as original to be copied. The first sub page was
copied using the settings from the above example: It is labeled "Test" and is visible exactly like
the original page. The page "Test (copy 1)" in the middle was in contrast copied in default mode:
The page is hidden and the "(copy X)" suffix is added, if another page with the same named existed already.

..  figure:: /Images/GeneratedScreenshots/List/PageCopyWithSuffix.png
    :alt: Hidden page with added suffix after copying its original page

    Hidden page with added suffix after copying its original page

..  _pagetcemaintables-disableprependatcopy-example-apply-disableprependatcopy:

Example: Apply disablePrependAtCopy as default to all tables
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEMAIN.default {
      disablePrependAtCopy = 1
    }


..  index:: Link handler
..  _pagetcemaintables-linkhandler:

linkHandler
-----------

..  confval:: linkHandler
    :name: tcemain-linkHandler
    :type: array of link handler configurations

    Contains an array of link handler configurations.

    ..  versionadded:: 14.0
        Preconfiguring default link target and class attributes via keys
        `target` and `cssClass` has been introduced.

    The `linkHandler` array can be used to predefine link targets and class
    attributes for link types.

    :typoscript:`target.default`
        Default link target, can be overridden in the link wizard.

    :typoscript:`cssClass.default`
        Default css class for a link of this type, can be overridden in the
        link wizard.

    :typoscript:`cssClass.items`
        ..  versionadded:: 15.0
            :changelog: feature-98074-1791406656

        CSS classes that the :guilabel:`CSS-Class` field of the link browser
        suggests for a link of this type. Each entry has a `value`, the CSS
        class or several classes separated by spaces, and an optional
        `label`. The label is a plain text or a localization reference. Without
        a label, the field shows the value. Editors can still enter any other
        class. A list for a link type replaces the global list.

        This applies to the link browser of TCA fields of type
        `link <https://docs.typo3.org/permalink/t3tca:columns-link>`_. The
        classes of the link browser of the rich text editor are configured in
        the CKEditor configuration.

    Global configuration (applies to all link types):

    ..  code-block:: typoscript
        :caption: EXT:my_extension/Configuration/page.tsconfig

        TCEMAIN.linkHandler.properties.target.default = _self
        TCEMAIN.linkHandler.properties.cssClass.default = my-link-class

    You can define default values for specific link types:

    ..  code-block:: typoscript
        :caption: EXT:my_extension/Configuration/page.tsconfig

        TCEMAIN.linkHandler.url.target.default = _blank
        TCEMAIN.linkHandler.page.target.default = _self
        TCEMAIN.linkHandler.file.cssClass.default = file-link

    Suggest CSS classes for all link types:

    ..  literalinclude:: _codesnippets/_linkHandlerCssClassItems.tsconfig
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/page.tsconfig

    ..  figure:: /Images/GeneratedScreenshots/TceMain/LinkBrowserCssClassItems.png
        :alt: The link browser with the field "CSS-Class" open. It suggests
            "Primary button (btn btn-primary)" and "Arrow link (link-arrow)".

        The link browser suggests the CSS classes of the example

    Suggest other CSS classes for file links only:

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/page.tsconfig

        TCEMAIN.linkHandler.file.cssClass.items {
          10 {
            value = link-download
            label = Download
          }
        }

    ..  hint::

        The default `target` attributes of links added via the RTE are configured
        in `buttons.link.properties.target.default  <https://docs.typo3.org/permalink/t3tsref:confval-rte-buttons-link-properties-target-default>`_.

    The following link handlers are defined by default:

    -   page (for page links)
    -   file (for file links)
    -   folder (for folder links)
    -   url (for external URL links)
    -   telephone (for telephone number css classes)
    -   email (for email css classes)
    -   content (for links to content elements)

    ..  versionchanged:: 15.0
        :changelog: breaking-111379-1794219680

        Before, TYPO3 did not define the link handler `content`. If your own
        link handler with this identifier links to another table, rename it
        and migrate its links before you run the upgrade wizard "Migrate links
        to content elements to record links".

    Do not remove the link handler `content` to hide content elements in the
    link browser, because TYPO3 also needs it to render the links. Use the
    option
    `allowedTypes <https://docs.typo3.org/permalink/t3tca:columns-link-properties-allowedtypes>`_
    of the link field or the RTE configuration instead.

    You add additional link handlers for custom purposes:

    ..  attention::
        The keys in this array uniquely identify the type of link and are used
        in the TYPO3 link format,
        for example `t3://record?identifier=my_content&uid=123`. The keys
        must never be changed because links containing the key in the content will stop
        working.

    :typoscript:`handler`
        Fully qualified name of the class containing the backend link handler.

    :typoscript:`configuration`
        Configuration for the link handler, depends on the :typoscript:`handler`.
        For :php:`TYPO3\CMS\Backend\LinkHandler\RecordLinkHandler`
        :typoscript:`configuration.table` must be defined.

    :typoscript:`scanBefore` / :typoscript:`scanAfter`
        Define the order in which handlers are queried when determining
        the responsible tab for editing an existing link.

    :typoscript:`displayBefore` / :typoscript:`displayAfter`
        Define the order of how the various tabs are displayed in the
        link browser.

    :typoscript:`displayIn`
        ..  versionadded:: 15.0
            :changelog: feature-111379-1794219681

        Set this to `page` to list the records in the :guilabel:`Page` tab of
        the link browser instead of in a tab of their own. The tab lists the
        records that are stored on the selected page. TYPO3 uses this for the
        link handler `content`.

        This works for the handler
        :php:`TYPO3\CMS\Backend\LinkHandler\RecordLinkHandler` with a
        :typoscript:`configuration.table`. The options
        :typoscript:`configuration.storagePid` and
        :typoscript:`configuration.pageTreeMountPoints` have no effect then.
        If the :guilabel:`Page` tab is not allowed, the records are listed in
        a tab of their own.

        ..  literalinclude:: _codesnippets/_linkHandlerDisplayIn.tsconfig
            :caption: EXT:my_extension/Configuration/page.tsconfig

..  _pagetcemaintables-linkhandler-example:

Example: Display an additional tab in the linkbrowser
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The following page TSconfig display an additional tab with the `label` as
title in the linkbrowser. It then saves the link in the format
`t3://record?identifier=my_content&uid=123`. To render the link in the
frontend you need to define the same key in the TypoScript setup
:ref:`config.recordLinks <confval-config-recordlinks>`.

..  seealso::
    For a complete example see also the :ref:`Record link tutorial
    in TYPO3 Explained <t3coreapi:TableRecordLinkBrowserTutorials>`.

..  literalinclude:: _codesnippets/_linkhandler.typoscript
    :caption: Page TSconfig definition for identifier `my_content`

..  index:: Page permissions
..  _pagetcemain-permissions-user-group:

permissions
-----------

..  index:: Page permissions; copyFromParent
..  _pagetcemain-permissions-copyfromparent:

Value copyFromParent
~~~~~~~~~~~~~~~~~~~~

The value :typoscript:`copyFromParent` can be set for each of the
page TSconfig :typoscript:`TCEMAIN.permissions.*` sub keys. If this value is
set, the page access permissions are copied from the parent page.

..  _pagetcemain-permissions-copy-from-parent-example-inherit:

Example: Inherit the group id of the parent page
""""""""""""""""""""""""""""""""""""""""""""""""

..  literalinclude:: _codesnippets/_inherit.typoscript
    :caption: EXT:my_extension/Configuration/page.tsconfig

By default all new pages created by users will inherit the group of the parent
page. Members of this group get all permissions. Users not in the group get no
permissions.

When an administrator creates a new page she can use the module
:guilabel:`Administration > Permissions` to set a different owner group for this new page.

All subpages created to this new page will now automatically have the new pages
group. The administrator does not have to set custom TSconfig to achieve this.

This behaviour is similar to the "group sticky bit" in Unix for directories.

..  index:: Page permissions; everybody

..  _pagetcemain-permissions-everybody:

everybody
~~~~~~~~~

..  confval:: permissions.everybody
    :name: tcemain-permissions-everybody
    :type: list of strings or integer 0-31
    :default: 0

    Default permissions for everybody who is not the owner user or member of
    the owning group, key list: `show`, `edit`, `delete`, `new`, `editcontent`.

    Alternatively, it is allowed to set an integer between 0 and 31, indicating
    which bits corresponding to the key list should be set: `show = 1`,
    `edit = 2`, `delete = 4`, `new = 8`, `editcontent = 16`.

    It also possible to set the value
    :ref:`copyFromParent <pagetcemain-permissions-copyfromparent>` to inherit
    the value from the parent page.

..  _pagetcemain-permissions-everybody-example:

Example: Set permissions defaults so that everybody can see the page
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  literalinclude:: _codesnippets/_everybody.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

The page "Community" was created with the settings from the example
above. Compared to the two other pages created with default
permissions you can see the effect: "Everybody" has read access:

..  figure:: /Images/GeneratedScreenshots/Access/PermissionsEverybody.png
    :alt: The permissions of three pages, where only "Community" grants everybody the permission to show the page

    The page "Community" with read access for everybody

..  index:: Page permissions; Group

..  _pagetcemain-permissions-group:

group
~~~~~

..  confval:: permissions.group
     :name: tcemain-permissions-group
     :type: list of strings or integer 0-31
     :default: show,edit,new,editcontent

     Default permissions for group members, key list: `show`, `edit`, `new`,
     `editcontent`.

    Alternatively, it is allowed to set an integer between 0 and 31, indicating
    which bits corresponding to the key list should be set: `show = 1`,
    `edit = 2`, `delete = 4`, `new = 8`, `editcontent = 16`.

    It also possible to set the value
    :ref:`copyFromParent <pagetcemain-permissions-copyfromparent>` to inherit
    the value from the parent page.


..  _pagetcemain-permissions-group-example:

Example: Set permission defaults so that the group can do anything with the new page
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  literalinclude:: _codesnippets/_group.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

The page "Community" was created with the settings from the example
above. Compared to the two other pages created with default
permissions you can see the effect: The Backend Group can now also
delete the page by default:

..  figure:: /Images/GeneratedScreenshots/Access/PermissionsGroup.png
    :alt: The permissions of three pages, where only "Community" grants the group the permission to delete the page

    The page "Community" with all permissions for the group

..  index:: Page permissions; Group id
..  _pagetcemain-permissions-groupid:

groupid
~~~~~~~

..  confval:: permissions.groupid
    :name: tcemain-permissions-groupid
    :type: :ref:`positive integer <data-type-positive-integer>` or string

    By default the owner group of a newly created page is set to the main group
    of the backend user creating the page.

    By setting the value of this property to
    :ref:`copyFromParent <pagetcemain-permissions-copyfromparent>` the owner
    group is copied from the newly created pages parent page.

    The owner group of a newly created page can be hardcoded by setting this
    property to a positive integer greater then zero.

..  _pagetcemain-permissions-groupid-example:

Example: Set default user group for permissions on new pages
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  literalinclude:: _codesnippets/_groupid.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

In this instance, backend group with UID 3 is "test_group". With the configuration
above a new page would be created with this group setting instead of the default,
even if a user who is not member of that group creates the page:

..  figure:: /Images/GeneratedScreenshots/Access/PermissionsGroupid.png
    :alt: The permissions of three pages, where only "Community" belongs to the group "test_group"

    The page "Community" with the group "test_group"

..  index:: Page permissions; User
..  _pagetcemain-permissions-actions:

user
~~~~

..  confval:: permissions.user
    :name: tcemain-permissions-user
    :type: list of strings or integer 0-31
    :default: show,edit,delete,new,editcontent

    Default permissions for owner user, key list: `show`, `edit`, `delete`,
    `new`, `editcontent`.

    Alternatively, it is allowed to set an integer between 0 and 31, indicating
    which bits corresponding to the key list should be set: `show = 1`,
    `edit = 2`, `delete = 4`, `new = 8`, `editcontent = 16`.

    It also possible to set the value
    :ref:`copyFromParent <pagetcemain-permissions-copyfromparent>` to inherit
    the value from the parent page.

..  _pagetcemain-permissions-actions-example:

Example: Set permission defaults so that the pages owner can do anything
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  literalinclude:: _codesnippets/_actions.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  index:: Page permissions; User id
..  _pagetcemain-permissions-userid:

userid
~~~~~~

..  confval:: permissions.userid
     :name: tcemain-permissions-userid
     :type: :ref:`positive integer <data-type-positive-integer>` or string

    By default the owner of a newly created page is the user that created or
    copied the page.

    By setting the value of this property to
    :ref:`copyFromParent <pagetcemain-permissions-copyfromparent>` the owner
    group is copied from the newly created pages parent page.

    When this property is set to a positive integer the owner of new pages is
    hardcoded to the user of that uid.

..  _pagetcemain-permissions-userid-example:

Example: Set default user for permissions on new pages
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  literalinclude:: _codesnippets/_userid.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

In this instance, backend user with UID 2 is "test". With the configuration
above a new page would be created with this owner setting instead of the default,
even if another user creates the page:

..  figure:: /Images/GeneratedScreenshots/Access/PermissionsUserid.png
    :alt: The permissions of three pages, where only "Community" is owned by the user "test"

    The page "Community" with the owner "test"

..  index:: Page preview
..  _pagetcemain-preview:

preview
-------

..  confval:: preview
    :name: tcemain-preview
    :type: array

    Configure preview link generated for the view button and other frontend view related buttons
    in the backend. This allows different preview URLs depending on the record type. A common
    use case is to have previews for blog and news records, and this feature allows you to define a different
    preview page for content elements as well, which might be handy if they are stored in a folder.

    ..  versionchanged:: 14.2
        :changelog: feature-108831-1738522284

        Before, the workspaces module created shareable preview links only
        for pages.

    The workspaces module uses this configuration for the shareable preview
    link of a record. The link uses :typoscript:`previewPageId`,
    :typoscript:`fieldToParameterMap`, and :typoscript:`additionalGetParameters`.
    If `options.workspaces.previewPageId <https://docs.typo3.org/permalink/typo3/cms-workspaces:pagetsconfig-options-workspaces-previewpageid>`_
    is set, it takes precedence over :typoscript:`previewPageId`.

    ..  literalinclude:: _codesnippets/_preview.typoscript
        :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    The :typoscript:`previewPageId` is the uid of the page to use for preview. If this setting is omitted the
    current page will be used. If the current page is not a normal page, the root page will be chosen.

    The :typoscript:`disableButtonForDokType` setting allows you to disable the preview button for a given list
    of :ref:`doktypes <t3coreapi:list-of-page-types>`. If none are configured, this defaults to: 199, 254 (spacer
    and folder).

    The :typoscript:`useDefaultLanguageRecord` defaults to `1` and ensures that translated records will use the
    uid of the default record for the preview link. You may disable this, if your extension can deal
    with the uid of translated records.

    The :typoscript:`fieldToParameterMap` is a mapping which allows you to select fields of the record to be
    included as GET parameters in the preview link. The key specifies the field name and the value specifies
    the GET parameter name.

    Finally :typoscript:`additionalGetParameters` allow you to add arbitrary GET-parameters and even override others.
    If the plugin on your target page shows a list of records by default you will also need something like
    :typoscript:`tx_myextension_pi1.action = show` to ensure the record details are displayed.

    The core automatically sets the "no_cache" and the "L" parameter. The language matches the language of
    the current record. You may override each parameter by using the :typoscript:`additionalGetParameters` configuration
    option.

    ..  note::

        Make sure not to set :typoscript:`options.saveDocView.<table name> = 0`, otherwise the view button
        will not be displayed when editing records of your table.

    ..  attention::

        The configuration has to be defined for the page containing the records and :typoscript:`previewPageId`
        (for example sysfolder holding the records is located outside of your root)

..  index:: Copy record; Table based configuration
..  _pagetcemaintables:
..  _pagetcemain-table-table-name:

table
-----

Processing options for tables. The table name is added, for instance `TCEMAIN.table.pages.disablePrependAtCopy = 1`
or `TCEMAIN.table.tt_content.disablePrependAtCopy = 1`.

It is also possible to set a default value for all tables, for example
`TCEMAIN.default.disablePrependAtCopy = 1`.

..  index:: Localization; Translate to message
..  _pagetcemain-translatetomessage:

translateToMessage
------------------

..  confval:: translateToMessage
    :name: tcemain-translateToMessage
    :type: :ref:`string <data-type-string>`
    :default: `Translate to %s:`

    Defines the string that will be prepended to some field values if you copy an element to another
    language version. This applies to all fields where the TCA columns property
    :ref:`l10n_mode <t3tca:columns-properties-l10n-mode>` is set to `prefixLangTitle`.

    The special string "%s" will be replaced with the language title.

    You can globally disable the prepending of the string by setting `translateToMessage` to
    an empty string. You can disable the message to a certain field by setting the `l10n_mode`
    to an empty string.

..  _pagetcemain-translatetomessage-example:

Example: Set a German prefix for newly translated records
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  code-block:: typoscript
    :caption: PageTSconfig

    TCEMAIN {
        translateToMessage = Bitte in "%s" übersetzen:
    }


..  _pagetcemain-translatetomessage-example-disable:

Example: Disable the "[Translate to ...]" prefix
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  code-block:: typoscript
    :caption: PageTSconfig

    TCEMAIN {
        translateToMessage =
    }
