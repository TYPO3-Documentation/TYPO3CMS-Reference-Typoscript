..  include:: /Includes.rst.txt
..  index:: User TSconfig; Options
..  _useroptions:

=======
options
=======

Various options for the user affecting the Core at various points.

As an example, this enables the :guilabel:`Flush frontend caches` button in the
upper right toolbar cache menu for non-admin users:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/user.tsconfig

    options.clearCache.pages = 1

..  _useroptions-properties:

Properties
==========

..  confval-menu::
    :name: useroptions
    :display: table
    :type:
    :default:

    ..  _useroptions-additionalpreviewlanguages:

    ..  rubric:: additionalPreviewLanguages

    ..  confval:: additionalPreviewLanguages
        :name: useroptions-additionalPreviewLanguages
        :type: list of sys_language IDs

        ..  todo:: How does this work with site configurations?

        The user will see these additional languages when localizing stuff in
        TCEforms. The list are IDs of site languages, as defined in the
        :yaml:`languageId` property of the
        :ref:`site configuration <t3coreapi:sitehandling-addingLanguages>`.

    ..  _useroptions-alertpopups:

    ..  rubric:: alertPopups

    ..  confval:: alertPopups
        :name: useroptions-alertPopups
        :type: bitmask
        :default: 255 (show all warnings)

        Configure which Javascript popup alerts have to be displayed and which not:

        *   1 – onTypeChange
        *   2 – copy / move / paste
        *   4 – delete
        *   8 – FE editing
        *   128 – other (not used yet)

    ..  _useroptions-bookmarkgroups:

    ..  rubric:: bookmarkGroups

    ..  confval:: bookmarkGroups
        :name: useroptions-bookmarkGroups
        :type: Array of integers / strings

        ..  versionchanged:: 14.2
            :changelog: feature-108796-1738078800

            Before, the default groups were defined in PHP.

        Set the groups of bookmarks that can be accessed by the user. This
        affects the bookmarks toolbar item in the top right of the backend.

        Each group has a positive integer as its ID, and the value is its
        label: a static text or a reference to a translated label. Every
        group exists once for the bookmarks of the user and once as a global
        group, whose bookmarks are visible to all users but can only be set by
        administrators. The ID `100` is reserved.

        Five groups are defined by default, in the user TSconfig of
        EXT:backend:

        1.  Pages
        2.  Records
        3.  Files
        4.  Tools
        5.  Miscellaneous

        To remove a group, unset it with `>` or set it to an empty value.

        Configure the groups only globally, for example in the
        :file:`user.tsconfig` of an extension, and not per user or user
        group. Different groups for different users can lead to unexpected
        behavior.

        Example:

        ..  literalinclude:: _codesnippets/_properties5.typoscript
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

        Group 2 is labeled "My Group", groups 3 and 4 are removed, and group
        10 is added with a translated label. Groups 1 and 5 keep their default
        labels.

    ..  _useroptions-clearcache:

    ..  rubric:: clearCache

    ..  confval:: clearCache
        :name: useroptions-clearCache

        ..  _useroptions-clearcache-all:

        ..  rubric:: all

        ..  confval:: all
            :name: useroptions-clearCache-all
            :type: :ref:`boolean <data-type-boolean>`
            :default: 0
            :User TSconfig path: options.clearCache.all

            This will allow a non-admin user to clear frontend and page-related caches,
            plus some backend-related caches (that is everything including templates);
            if it is explicitly set to 0 for an admin user, it will remove the clear all
            option on toolbar for that user.

        ..  _useroptions-clearcache-pages:

        ..  rubric:: pages

        ..  confval:: pages
            :name: useroptions-clearCache-pages
            :type: :ref:`boolean <data-type-boolean>`
            :default: 0
            :User TSconfig path: options.clearCache.pages

            If set to 1, this will allow a non-admin user to clear frontend and
            page-related caches.

    ..  _useroptions-clipboardnumberpads:

    ..  rubric:: clipboardNumberPads

    ..  confval:: clipboardNumberPads
        :name: useroptions-clipboardNumberPads
        :type: :ref:`integer <data-type-integer>` (0-20)
        :default: 3

        This allows you to enter how many pads you want on the clipboard.

    ..  _useroptions-contextmenu-key-disableitems:

    ..  rubric:: contextMenu.table.[tableName][.context].disableItems

    ..  confval:: contextMenu.table.[tableName][.context].disableItems
        :name: useroptions-contextMenu-key-disableItems
        :type: list of items

        List of :ref:`context menu <t3coreapi:context-menu>` ("clickmenu") items to
        disable.

        ..  figure:: /Images/GeneratedScreenshots/List/PagesContextMenu.png
            :alt: Context menu of the page tree
            :class: with-shadow

            Context menu of the page tree

        The :typoscript:`[tableName]` refers to the type of the record (database
        table name) the context menu is shown for, for example, `pages`,
        `sys_file`, `tt_content`, etc.

        The optional key :typoscript:`[.context]` refers to the place from which the
        context menu is triggered. The Core uses just one context called `tree` for
        context menus triggered from page tree and folder tree. This way you can
        disable certain options for one context, but keep them for another.

        Items to disable for "page" type are:

        *   :typoscript:`view`
        *   :typoscript:`edit`
        *   :typoscript:`new`
        *   :typoscript:`info`
        *   :typoscript:`copy`
        *   :typoscript:`copyRelease`
        *   :typoscript:`cut`
        *   :typoscript:`cutRelease`
        *   :typoscript:`pasteAfter`
        *   :typoscript:`pasteInto`
        *   :typoscript:`newWizard`
        *   :typoscript:`pagesSort`
        *   :typoscript:`pagesNewMultiple`
        *   :typoscript:`openListModule`
        *   :typoscript:`mountAsTreeRoot`
        *   :typoscript:`hideInMenus`
        *   :typoscript:`showInMenus`
        *   :typoscript:`permissions`
        *   :typoscript:`enable`
        *   :typoscript:`disable`
        *   :typoscript:`delete`
        *   :typoscript:`history`
        *   :typoscript:`clearCache`

        Items to disable for "sys_file" type (that is files/folders) are:

        *   :typoscript:`edit`
        *   :typoscript:`rename`
        *   :typoscript:`upload`
        *   :typoscript:`new`
        *   :typoscript:`info`
        *   :typoscript:`copy`
        *   :typoscript:`copyRelease`
        *   :typoscript:`cut`
        *   :typoscript:`cutRelease`
        *   :typoscript:`pasteInto`
        *   :typoscript:`delete`

        When the system extension Import/Export (EXT:impexp) is installed then two
        more options become available:

        *   :typoscript:`exportT3d`
        *   :typoscript:`importT3d`

        Example:

        ..  literalinclude:: _codesnippets/_properties4.typoscript
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

    ..  _useroptions-dashboard:

    ..  rubric:: dashboard

    ..  confval:: dashboard
        :name: useroptions-dashboard

        ..  _useroptions-dashboard-dashboardpresetsfornewusers:

        ..  rubric:: dashboardPresetsForNewUsers

        ..  confval:: dashboardPresetsForNewUsers
            :name: useroptions-dashboard-dashboardPresetsForNewUsers
            :type: list of dashboard identifiers
            :default: default
            :User TSconfig path: options.dashboard.dashboardPresetsForNewUsers

            List of dashboard identifiers to be used on initial dashboard module access.

            Example:

            ..  code-block:: typoscript
                :caption: EXT:my_sitepackage/Configuration/user.tsconfig

                options.dashboard.dashboardPresetsForNewUsers := addToList(customDashboard)

    ..  _useroptions-defaultresourcesviewmode:

    ..  rubric:: defaultResourcesViewMode

    ..  confval:: defaultResourcesViewMode
        :name: useroptions-defaultResourcesViewMode
        :type: `list` or `tiles`
        :default: `tiles`

        Sets the view in which the :guilabel:`Media` module and the file
        browser show files and folders, until the user chooses a view in the
        :guilabel:`View` menu. The choice of the user stays.

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

            options.defaultResourcesViewMode = list

        ..  figure:: /Images/GeneratedScreenshots/List/FileListViewModeTiles.png
            :alt: The Media module with the folders and files of fileadmin as
                tiles, each with a preview and its name.

            The view `tiles`

        ..  figure:: /Images/GeneratedScreenshots/List/FileListViewModeList.png
            :alt: The Media module with the folders and files of fileadmin as a
                table, with the columns "Name", "Control", "Type", and "Size".

            The view `list`

    ..  _useroptions-defaultuploadfolder:

    ..  rubric:: defaultUploadFolder

    ..  confval:: defaultUploadFolder
        :name: useroptions-defaultUploadFolder
        :type: :ref:`string <data-type-string>`

        When a user uploads files they are stored in the default upload folder
        of the first file storage that user may access. The folder is used for
        uploads in the TCEforms fields. In general, this will be
        :file:`fileadmin/user_upload/`.

        With this property it is possible to set a specific upload folder.

        The syntax is "storage_uid:file_path".

        ..  note::
            It is also possible to set a default upload folder for a page via
            :ref:`page TSconfig <pagedefaultuploadfolder>`.

        Example:

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

            options.defaultUploadFolder = 2:user_folders/my_folder/

    ..  _useroptions-disabledelete:

    ..  rubric:: disableDelete

    ..  confval:: disableDelete
        :name: useroptions-disableDelete
        :type: :ref:`boolean <data-type-boolean>`

        Disables the :guilabel:`Delete` button in TCEFORMs.

        Note, it is possible to set this for single tables using
        :typoscript:`options.disableDelete.<tableName>`. Any value set for a single
        table will override the default value set for :typoscript:`disableDelete`.

        Example:

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

            options.disableDelete.tt_content = 1

    ..  _useroptions-dontmountadminmounts:

    ..  rubric:: dontMountAdminMounts

    ..  confval:: dontMountAdminMounts
        :name: useroptions-dontMountAdminMounts
        :type: :ref:`boolean <data-type-boolean>`

        This options prevents the root to be mounted for an admin user.

        ..  note::
            Only for admin users. For other users it has no effect.

    ..  _useroptions-enablebookmarks:

    ..  rubric:: enableBookmarks

    ..  confval:: enableBookmarks
        :name: useroptions-enableBookmarks
        :type: :ref:`boolean <data-type-boolean>`
        :default: 1

        Enables the usage of bookmarks in the backend.

    ..  _useroptions-file-list:

    ..  rubric:: file_list

    ..  confval:: file_list
        :name: useroptions-file_list

        ..  _useroptions-file-list-enableclipboard:

        ..  rubric:: enableClipBoard

        ..  confval:: enableClipBoard
            :name: useroptions-enableClipBoard
            :type: list of keywords
            :default: selectable
            :User TSconfig path: options.file_list.enableClipBoard

            Determines whether the checkbox :guilabel:`Show clipboard` in the file list
            module is shown or hidden. If it is hidden, you can predefine it to be
            always activated or always deactivated.

            The following values are possible:

            :typoscript:`activated`
                The option is activated and the checkbox is hidden.

            :typoscript:`deactivated`
                The option is deactivated and the checkbox is hidden.

            :typoscript:`selectable`
                The checkbox is shown so that the option can be selected by the user.

        ..  _useroptions-file-list-displaycolumnselector:

        ..  rubric:: displayColumnSelector

        ..  confval:: displayColumnSelector
            :name: useroptions-file_list-displayColumnSelector
            :type: :ref:`boolean <data-type-boolean>`
            :default: true
            :User TSconfig path: options.file_list.displayColumnSelector

            The column selector is enabled by default and can be disabled with this
            option. The column selector is displayed at the top of each file list.

            It can be used to manage the fields displayed for each file / folder,
            while containing convenience actions such as "filter", "check all / none"
            and "toggle selection".

            The fields to be selected are a combination of special fields, such as
            `references` or `read/write` permissions, the corresponding `sys_file`
            record fields, as well as all available `sys_file_metadata` fields.

            Example:

            ..  code-block:: typoscript
                :caption: EXT:my_sitepackage/Configuration/user.tsconfig

                # Disable the column selector
                file_list.displayColumnSelector = 0

        ..  _useroptions-file-list-enabledisplaythumbnails:

        ..  rubric:: file_list.enableDisplayThumbnails

        ..  confval:: file_list.enableDisplayThumbnails
            :name: useroptions-file_list-enableDisplayThumbnails
            :type: list of keywords
            :default: selectable

            Determines whether the :guilabel:`View` menu of the
            :guilabel:`Media` module shows the item
            :guilabel:`Show thumbnails`. Without the item, the thumbnails are
            always shown or never shown.

            The following values are possible:

            :typoscript:`activated`
                The thumbnails are shown and the item is hidden.

            :typoscript:`deactivated`
                The thumbnails are not shown and the item is hidden.

            :typoscript:`selectable`
                The item is shown, so the user can show or hide the thumbnails.

            ..  figure:: /Images/GeneratedScreenshots/List/FileListViewMenu.png
                :alt: The open View menu of the Media module with the items
                    "Tiles", "List", "Show thumbnails", "Show clipboard", and
                    "Select columns".

                The item :guilabel:`Show thumbnails` with the default value
                `selectable`

        ..  _useroptions-file-list-filesperpage:

        ..  rubric:: filesPerPage

        ..  confval:: filesPerPage
            :name: useroptions-file_list-filesPerPage
            :type: :ref:`integer <data-type-integer>`
            :default: 40
            :User TSconfig path: options.file_list.filesPerPage

            The maximum number of files shown per page in the :guilabel:`File > List`
            module.

        ..  _useroptions-file-list-primaryactions:

        ..  rubric:: primaryActions

        ..  confval:: primaryActions
            :name: useroptions-useroptions-file_list-primaryActions
            :type: :ref:`string <data-type-string>`
            :default: :typoscript:`view,metadata,translations,delete`
            :User TSconfig path: options.file_list.primaryActions

            Option to add more primary actions to the list view,
            which are otherwise only accessible through the "..." menu in the file list
            module.

            The list of actions to be displayed can be given in the TSConfig of
            the backend user. The actions that can be set are

            *   :typoscript:`copy`
            *   :typoscript:`cut`
            *   :typoscript:`delete`
            *   :typoscript:`download`
            *   :typoscript:`edit`
            *   :typoscript:`info`
            *   :typoscript:`metadata`
            *   :typoscript:`paste`
            *   :typoscript:`rename`
            *   :typoscript:`replace`
            *   :typoscript:`translations` (always active)
            *   :typoscript:`updateOnlineMedia`
            *   :typoscript:`upload`
            *   :typoscript:`view`

            Example:

            ..  literalinclude:: _codesnippets/_properties3.tsconfig
                :caption: EXT:my_sitepackage/Configuration/user.tsconfig

            ..  figure:: /Images/GeneratedScreenshots/List/FileListPrimaryActions.png
                :alt: Show primary action with additional copy, cut and replace buttons
                :class: with-shadow

                See option `primaryActions` with three default buttons and the three
                additional buttons "copy", "cut" and "replace". As there is no TYPO3
                site set up multilingual the button "translations" is not rendered in
                that TYPO3 environment.

        ..  _useroptions-file-list-thumbnail-height:

        ..  rubric:: thumbnail.height

        ..  confval:: thumbnail.height
            :name: useroptions-file_list-thumbnail-height
            :type: :ref:`integer <data-type-integer>`
            :default: 64
            :User TSconfig path: options.file_list.thumbnail.height

            All preview images in the file list will be rendered with the configured
            thumbnail height.

        ..  _useroptions-file-list-thumbnail-width:

        ..  rubric:: thumbnail.width

        ..  confval:: thumbnail.width
            :name: useroptions-file_list-thumbnail-width
            :type: :ref:`integer <data-type-integer>`
            :default: 64
            :User TSconfig path: options.file_list.thumbnail.width

            All preview images in the file list will be rendered with the configured
            thumbnail width.

        ..  _useroptions-file-list-uploader-defaultaction:

        ..  rubric:: uploader.defaultAction

        ..  confval:: uploader.defaultAction
            :name: useroptions-file_list-uploader-defaultaction
            :type: :ref:`string <data-type-string>`
            :default: :typoscript:`Cancel`
            :User TSconfig path: options.file_list.uploader.defaultAction

            Default action for the modal that appears when during file upload a name
            collision occurs. Possible values:

            :typoscript:`cancel`
                Abort the action.

            :typoscript:`rename`
                Append the file name with a numerical index.

            :typoscript:`replace`
                Override the file with the uploaded one.

    ..  rubric:: folderTree

    ..  confval:: folderTree
        :name: useroptions-folderTree

        ..  _useroptions-foldertree-altelementbrowsermountpoints:

        ..  rubric:: altElementBrowserMountPoints

        ..  confval:: altElementBrowserMountPoints
            :name: useroptions-folderTree-altElementBrowserMountPoints
            :type: list of "storageUid:folderName" items
            :User TSconfig path: options.folderTree.altElementBrowserMountPoints

            Sets alternative filemounts for use in any folder tree, including in the
            :guilabel:`File > List` module, in the element browser and in file
            selectors.

            Each item consists of storage UID followed by a colon
            and the folder name inside that storage. Separate multiple items by
            a comma.

            For backwards compatibility, defining only a folder name but no
            storage uid and colon prepended is still supported. Folders
            without a storage UID prepended are assumed to be located in the default
            storage, which by default is the :file:`fileadmin/` folder. If a folder
            you specify does not exist it will not get mounted.

            Settings this option is effective in
            :ref:`workspaces <t3coreapi:workspaces>` too.

            The alternative file mounts are added to the existing ones defined in
            the user or group configuration.

            Example:

            ..  code-block:: typoscript
                :caption: EXT:my_sitepackage/Configuration/user.tsconfig

                options.folderTree.altElementBrowserMountPoints = _temp_/, 2:/templates, 1:/files/images

        ..  _useroptions-foldertree-label:

        ..  rubric:: label.<combined-identifier>

        ..  confval:: label.<combined-identifier>
            :name: useroptions-folderTree-label
            :User TSconfig path: options.folderTree.label.<combined-identifier>
            :added: 14.0

            Labels offer customizable color markings for file storage tree
            nodes and require an associated label for accessibility.

            The node is addressed by the combined identifier of the storage
            or folder, which consists of the storage UID, a colon and the
            folder path. The identifier must end with a slash and must not
            be URL-encoded, so use :typoscript:`1:/campaigns/` instead of
            :typoscript:`1%3A%2Fcampaigns%2F`.

            The property :typoscript:`label` is required and is passed
            through the localization API, so an :typoscript:`LLL:` reference
            can be used as well. The optional property :typoscript:`color`
            takes a CSS color value and defaults to :typoscript:`#ff8722`.

            Example:

            ..  literalinclude:: _codesnippets/_folderTreeLabel.tsconfig
                :caption: EXT:my_sitepackage/Configuration/user.tsconfig

            ..  note::
                Only one label per folder can be set through this method.
                Use the PSR-14 event
                :ref:`AfterFileStorageTreeItemsPreparedEvent <t3coreapi:AfterFileStorageTreeItemsPreparedEvent>`
                to assign multiple labels to a folder.

            ..  seealso::
                :ref:`Feature: #107683 <ext_core:feature-107683-1234567890>`

        ..  _useroptions-foldertree-uploadfieldsinlinkbrowser:

        ..  rubric:: uploadFieldsInLinkBrowser

        ..  confval:: uploadFieldsInLinkBrowser
            :name: useroptions-folderTree-uploadFieldsInLinkBrowser
            :type: :ref:`boolean <data-type-boolean>`
            :default: 1
            :User TSconfig path: options.folderTree.uploadFieldsInLinkBrowser

            Set this option to `0` to prevent uploads in the file browser,
            which opens for example with :guilabel:`Add image` in a file field,
            and on the :guilabel:`File` tab of the link browser. Any other
            value allows uploads. Despite its name, the option no longer sets
            a number of upload fields.

    ..  _useroptions-hidemodules:

    ..  rubric:: hideModules

    ..  confval:: hideModules
        :name: useroptions-hideModules
        :type: list of module groups or modules

        Configure which module groups or modules should be hidden from the main menu.

        ..  attention::
            It is not an access restriction but makes defined modules invisible.
            This means that in principle these modules can still be accessed if the
            rights allow this.

        ..  hint::
            A list of all available module groups and modules can be found in in the
            backend module :guilabel:`System > Configuration > Backend Modules`. The
            system extension "lowlevel" has to be available for accessing this list.

        Example:

        ..  literalinclude:: _codesnippets/_properties2.typoscript
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

    ..  _useroptions-hiderecords:

    ..  rubric:: hideRecords

    ..  confval:: hideRecords

        ..  _useroptions-hiderecords-pages:

        ..  rubric:: pages

        ..  confval:: pages
            :name: useroptions-hideRecords-pages
            :type: list of page IDs
            :User TSconfig path: options.hideRecords.pages

            This setting hides records in the backend user interface. It is not an
            access restriction but makes defined records invisible. That means in
            principle those records can still be edited if the user rights allow.
            This makes sense if only a specialized module should be used to edit those
            otherwise hidden records.

            This option is currently implemented for the pages table only and has an
            effect in the following places:

            *   Page tree navigation frame
            *   :guilabel:`Content > Records` module
            *   New record wizard

            Example:

            ..  code-block:: typoscript
                :caption: EXT:my_sitepackage/Configuration/user.tsconfig

                options.hideRecords.pages = 12,45

    ..  _useroptions-impexp:

    ..  rubric:: impexp

    ..  confval:: impexp
        :name: useroptions-impexp

        ..  _useroptions-impexp-enableexportfornonadminuser:

        ..  rubric:: enableExportForNonAdminUser

        ..  confval:: enableExportForNonAdminUser
            :name: useroptions-impexp-enableExportForNonAdminUser
            :type: :ref:`boolean <data-type-boolean>`
            :default: 0
            :User TSconfig path: options.impexp.enableExportForNonAdminUser

            ..  note::
                This option was introduced to avoid `information disclosure
                <https://typo3.org/security/advisory/typo3-core-sa-2022-001>`__.

            The import/export module of `EXT:impexp` is disabled by default for
            non-admin users. Enable this option, if non-admin users need to use the
            module and export data. This should only be enabled for trustworthy
            backend users, as it might impose a security risk.

        ..  _useroptions-impexp-enableimportfornonadminuser:

    ..  rubric:: liveSearch

    ..  confval:: liveSearch
        :name: useroptions-liveSearch

        ..  rubric:: actions

        ..  confval:: actions
            :name: useroptions-liveSearch-actions

            ..  rubric:: default

            ..  confval:: default
                :name: useroptions-liveSearch-actions-default
                :type: :ref:`string <data-type-string>`
                :User TSconfig path: options.liveSearch.actions.default
                :added: 14.2

                This option allow integrators to set default behaviour for
                search results. Behavior can be set globally or for a particular table.

                Available actions:

                *   edit – Opens the editing form for the record (default for all tables except `pages`)
                *   layout – Opens the page in :guilabel:`Content > Layout` (default for table `pages`)
                *   list – Opens the storage page of the record in :guilabel:`Content > Records`
                *   preview – Opens the record in the frontend

                ..  important::

                    Action `layout` can only be used for table `pages` and `tt_content`


                Examples:

                Set default behavior for all tables (in this case to "edit" mode):

                ..  code-block:: typoscript
                    :caption: EXT:my_sitepackage/Configuration/user.tsconfig

                    options.liveSearch.actions.default = edit

                Set default behavior for table `tt_content` only by inserting the
                table name in the setting:

                ..  code-block:: typoscript
                    :caption: EXT:my_sitepackage/Configuration/user.tsconfig

                    options.liveSearch.actions.tt_content.default = layout

                Set default behavior for a custom table:

                ..  code-block:: typoscript
                    :caption: EXT:my_sitepackage/Configuration/user.tsconfig

                    options.liveSearch.actions.my_table.default = preview

                ..  note::

                    To use `preview` for a custom record, a valid preview configuration
                    (`TCEMAIN.preview`) must exist for the table.

        ..  rubric:: enableImportForNonAdminUser

        ..  confval:: enableImportForNonAdminUser
            :name: useroptions-impexp-enableImportForNonAdminUser
            :type: :ref:`boolean <data-type-boolean>`
            :default: 0
            :User TSconfig path: options.impexp.enableImportForNonAdminUser

            ..  note::
                This option was introduced to avoid `information disclosure <https://typo3.org/security/advisory/typo3-core-sa-2016-015>`__.

            The import/export module of `EXT:impexp` is disabled by default for
            non-admin users. Enable this option, if non-admin users need to use the
            module and import data. This should only be enabled for trustworthy
            backend users, as it might impose a security risk.

    ..  _useroptions-maynotcreateeditbookmarks:

    ..  rubric:: mayNotCreateEditBookmarks

    ..  confval:: mayNotCreateEditBookmarks
        :name: useroptions-mayNotCreateEditBookmarks
        :type: :ref:`boolean <data-type-boolean>`

        If set, the user can not create or edit bookmarks.

    ..  _useroptions-nothumbsineb:

    ..  rubric:: noThumbsInEB

    ..  confval:: noThumbsInEB
        :name: useroptions-noThumbsInEB
        :type: :ref:`boolean <data-type-boolean>`

        If set, then image thumbnails are not shown in the element browser.

    ..  _useroptions-overridepagemodule:

    ..  _useroptions-pagetree:

    ..  rubric:: pageTree

    ..  confval:: pageTree
        :name: useroptions-pageTree

        ..  _useroptions-pagetree-altelementbrowsermountpoints:

        ..  rubric:: altElementBrowserMountPoints

        ..  confval:: altElementBrowserMountPoints
            :name: useroptions-pageTree-altElementBrowserMountPoints
            :type: list of integers
            :User TSconfig path: options.pageTree.altElementBrowserMountPoints

            Sets alternative webmounts for use in the element browser. You
            separate page IDs by a comma. Non-existing page IDs are ignored. If
            you insert a non-integer it will evaluate to "0" (zero) and the root
            of the page tree is mounted. Effective in
            :ref:`workspaces <t3coreapi:workspaces>` too.

            These alternative webmounts **replace** configured DB mount points
            unless you use the
            :ref:`altElementBrowserMountPoints.append <useroptions-pagetree-altelementbrowsermountpoints-append>`
            option.

            Example:

            ..  code-block:: typoscript
                :caption: EXT:my_sitepackage/Configuration/user.tsconfig

                options.pageTree.altElementBrowserMountPoints = 34,123

        ..  _useroptions-pagetree-altelementbrowsermountpoints-append:

        ..  rubric:: altElementBrowserMountPoints.append

        ..  confval:: altElementBrowserMountPoints.append
            :name: useroptions-pageTree-altElementBrowserMountPoints-append
            :type: :ref:`boolean <data-type-boolean>`
            :User TSconfig path: options.pageTree.altElementBrowserMountPoints.append

            This option allows administrators to add additional mount points
            in the RTE and the wizard element browser instead of replacing
            the configured database mount points of the user when using the
            existing user TSconfig option.

            Example:

            ..  code-block:: typoscript
                :caption: EXT:my_sitepackage/Configuration/user.tsconfig

                options.pageTree.altElementBrowserMountPoints = 34,123
                options.pageTree.altElementBrowserMountPoints.append = 1

        ..  _useroptions-pagetree-doktypestoshowinnewpagedragarea:

        ..  rubric:: doktypesToShowInNewPageDragArea

        ..  confval:: doktypesToShowInNewPageDragArea
            :name: useroptions-pageTree-doktypesToShowInNewPageDragArea
            :type: string
            :default: 1,6,4,7,3,254,255,199
            :User TSconfig path: options.pageTree.doktypesToShowInNewPageDragArea

            If set, the node top panel feature can be configured by a comma-separated
            list. Each number stands for a :ref:`doktype ID <t3coreapi:list-of-page-types>`
            that should be added to the node top panel.

            ..  deprecated:: 14.2
                :changelog: deprecation-109196-1742122800

                Remove this option from your configuration; the page tree now
                automatically determines available doktypes based on the user's
                group permissions.

        ..  _useroptions-pagetree-excludedoktypes:

        ..  rubric:: excludeDoktypes

        ..  confval:: excludeDoktypes
            :name: useroptions-pageTree-excludeDoktypes
            :type: list of integers
            :User TSconfig path: options.pageTree.excludeDoktypes

            Excludes nodes (pages) with one of the defined
            :ref:`doktypes <t3coreapi:list-of-page-types>` from the page tree.
            Can be used, for example, for hiding
            :ref:`custom doktypes <t3coreapi:page-types-example>`.

            Example:

            ..  code-block:: typoscript
                :caption: EXT:my_sitepackage/Configuration/user.tsconfig

                options.pageTree.excludeDoktypes = 254,1

        ..  _useroptions-pagetree-label:

        ..  rubric:: label.<page-id>

        ..  confval:: label.<page-id>
            :name: useroptions-pageTree-label
            :type: list of page IDs
            :User TSconfig path: options.pageTree.label.<page-id>

            Labels offer customizable color markings for tree nodes and require an
            associated label for accessibility.

            Example:

            ..  literalinclude:: _codesnippets/_properties.typoscript
                :caption: EXT:my_extension/Configuration/user.tsconfig

            Display:

            ..  figure:: /Images/GeneratedScreenshots/List/optionsPageTreeLabel.png
                :alt: Page with configured color and label
                :class: with-shadow

                Page with configured color and label

            ..  note::
                Only one label per page can be set through this method. Use the
                PSR-14 event :ref:`AfterPageTreeItemsPreparedEvent <t3coreapi:AfterPageTreeItemsPreparedEvent>` to assign
                multiple labels to a page.

        ..  todo:: does this still work with site configuration?

        ..  _useroptions-pagetree-showdomainnamewithtitle:

        ..  rubric:: showDomainNameWithTitle

        ..  confval:: showDomainNameWithTitle
            :name: useroptions-pageTree-showDomainNameWithTitle
            :type: :ref:`boolean <data-type-boolean>`
            :User TSconfig path: options.pageTree.showDomainNameWithTitle

            If set, the page tree shows the base of the site in square
            brackets after the title of each page that is the root of a site.
            This helps to tell the sites apart if one page tree holds several
            sites.

            ..  literalinclude:: _codesnippets/_showDomainNameWithTitle.tsconfig
                :caption: EXT:my_sitepackage/Configuration/user.tsconfig

            ..  figure:: /Images/GeneratedScreenshots/List/optionsPageTreeShowDomainNameWithTitle.png
                :alt: The page tree with the pages "Company website
                    [https://www.example.org/]", "Online shop
                    [https://shop.example.org/]", and "Intranet
                    [https://intranet.example.org/]".

                The site roots with the base of their site

        ..  _useroptions-pagetree-searchbyfrontenduri:

        ..  rubric:: searchByFrontendUri

        ..  confval:: searchByFrontendUri
            :name: useroptions-pageTree-searchByFrontendUri
            :type: :ref:`boolean <data-type-boolean>`
            :User TSconfig path: options.pageTree.searchByFrontendUri
            :default: `true`
            :added: 14.2

            Set by default. The page tree filter supports searching for pages
            by frontend URI. Editors can now locate a backend page
            by its frontend URI. Permissions to edit/see
            the page are evaluated. Invalid or non-matching URIs are ignored.

            It is also possible for backend users to toggle this setting using
            the page tree toolbar menu. The preference is stored in the backend
            user configuration, allowing each user to customize their search behavior.

        ..  _useroptions-pagetree-searchintranslatedpages:

        ..  rubric:: searchInTranslatedPages

        ..  confval:: searchInTranslatedPages
            :name: useroptions-pageTree-searchInTranslatedPages
            :type: :ref:`boolean <data-type-boolean>`
            :User TSconfig path: options.pageTree.searchInTranslatedPages
            :default: `true`
            :added: 14.1

            Set by default. The page tree filter supports searching for pages
            through their translated content, which helps editors find pages in
            multilingual installations. User permissions (language restrictions) and
            workspace context are respected.

        ..  _useroptions-pagetree-shownavtitle:

        ..  rubric:: showNavTitle

        ..  confval:: showNavTitle
            :name: useroptions-pageTree-showNavTitle
            :type: :ref:`boolean <data-type-boolean>`
            :User TSconfig path: options.pageTree.showNavTitle

            If set, the navigation title is displayed in the page navigation tree
            instead of the normal page title. The page title is shown in a
            tooltip if the mouse hovers the navigation title.

        ..  _useroptions-pagetree-showpageidwithtitle:

        ..  rubric:: showPageIdWithTitle

        ..  confval:: showPageIdWithTitle
            :name: useroptions-pageTree-showPageIdWithTitle
            :type: :ref:`boolean <data-type-boolean>`
            :User TSconfig path: options.pageTree.showPageIdWithTitle

            If set, the titles in the page tree will have their ID numbers printed
            before the title.

        ..  _useroptions-pagetree-showpathabovemounts:

        ..  rubric:: showPathAboveMounts

        ..  confval:: showPathAboveMounts
            :name: useroptions-pageTree-showPathAboveMounts
            :type: :ref:`boolean <data-type-boolean>`
            :User TSconfig path: options.pageTree.showPathAboveMounts

            If set, the user db mount path above the mount itself is shown.
            This is useful if you work a lot with user db mounts.

            ..  figure:: /Images/ManualScreenshots/List/PanelUserDB.png
                :alt: Active user db mount
                :class: with-shadow

                Active user db mount

    ..  _useroptions-passwordreset:

    ..  rubric:: passwordReset

    ..  confval:: passwordReset
        :name: useroptions-passwordReset
        :type: :ref:`boolean <data-type-boolean>`
        :default: 1

        If set to `0` the initiating of the password reset in the backend
        will be disabled. This does not affect the password reset by
        CLI command.

        To completely disable the password reset in the backend for all users, you
        can set the user TSconfig globally in your :file:`Configuration/user.tsconfig`:

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

            options.passwordReset = 0

        If required, this setting can be overridden on a per user basis
        in the corresponding :guilabel:`TSconfig` field of the backend
        usergroup or user.

        The password reset functionality can also be disabled globally by setting:

        ..  code-block:: php
            :caption: config/system/settings.php | typo3conf/system/settings.php

            $GLOBALS['TYPO3_CONF_VARS']['BE']['passwordReset'] = false

    ..  _useroptions-saveclipboard:

    ..  rubric:: saveClipboard

    ..  confval:: saveClipboard
        :name: useroptions-saveClipboard
        :type: :ref:`boolean <data-type-boolean>`

        If set, the clipboard content will be preserved for the next login.
        Normally the clipboard content lasts only during the session.

    ..  _useroptions-savedocnew:

    ..  rubric:: saveDocNew

    ..  confval:: saveDocNew
        :name: useroptions-saveDocNew
        :type: :ref:`boolean <data-type-boolean>` / "top"
        :default: 1

        If set, the edit form shows the button :guilabel:`New`. It saves the
        record and opens a form for a new record of the same table, which is
        inserted after the current one. With the value `top`, the new record
        is inserted at the top of the page instead. TYPO3 sets the option to
        `0` for pages, files, and file metadata.

        Note, it is possible to set this for single tables using
        :typoscript:`options.saveDocNew.[tableName]`.
        Any value set for a single table will override the default value set for
        :typoscript:`saveDocNew`.

        Example:

        In this example the button is disabled for all tables, except
        `tt_content` where it will appear, and in addition create the records
        in the top of the page (default is after instead of top).

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

            options.saveDocNew = 0
            options.saveDocNew.tt_content = top

        ..  figure:: /Images/GeneratedScreenshots/List/EditFormButtons.png
            :alt: The buttons of the edit form: "Close", "Save", "View", "New",
                "Duplicate", and "Delete". The buttons "View", "New", and
                "Duplicate" are marked.

            The buttons :guilabel:`View`, :guilabel:`New`, and
            :guilabel:`Duplicate` of the edit form

    ..  _useroptions-savedocview:

    ..  rubric:: saveDocView

    ..  confval:: saveDocView
        :name: useroptions-saveDocView
        :type: :ref:`boolean <data-type-boolean>`
        :default: 1

        If set, the edit form shows the button :guilabel:`View`. It saves the
        record and shows it in the frontend. If the form has unsaved changes,
        TYPO3 asks first whether to save them.

        Note, it is possible to set this for single tables using
        :typoscript:`options.saveDocView.[tableName]`.
        Any value set for a single table will override the default value set for
        :typoscript:`saveDocView`.

        ..  figure:: /Images/GeneratedScreenshots/List/EditFormButtons.png
            :alt: The buttons of the edit form: "Close", "Save", "View", "New",
                "Duplicate", and "Delete". The buttons "View", "New", and
                "Duplicate" are marked.

            The buttons :guilabel:`View`, :guilabel:`New`, and
            :guilabel:`Duplicate` of the edit form

    ..  _useroptions-showduplicate:

    ..  rubric:: showDuplicate

    ..  confval:: showDuplicate
        :name: useroptions-showDuplicate
        :type: :ref:`boolean <data-type-boolean>`
        :default: 0

        If set, the edit form shows the button :guilabel:`Duplicate`. It saves
        the record, copies it after itself, and opens the copy.

        Note, that it is possible to set this for single tables using
        :typoscript:`options.showDuplicate.[tableName]`.
        Any value set for a single table will override the default value set for
        :typoscript:`showDuplicate`.

        Example:

        ..  literalinclude:: _codesnippets/_showDuplicate.tsconfig
            :caption: EXT:my_sitepackage/Configuration/user.tsconfig

        ..  figure:: /Images/GeneratedScreenshots/List/EditFormButtons.png
            :alt: The buttons of the edit form: "Close", "Save", "View", "New",
                "Duplicate", and "Delete". The buttons "View", "New", and
                "Duplicate" are marked.

            The buttons :guilabel:`View`, :guilabel:`New`, and
            :guilabel:`Duplicate` of the edit form

    ..  _useroptions-showhistory:

    ..  rubric:: showHistory

    ..  confval:: showHistory
        :name: useroptions-showHistory
        :type: :ref:`boolean <data-type-boolean>`

        Shows link to the history for the record in TCEFORMs.

        Note, it is possible to set this for single tables using
        :typoscript:`options.showHistory.[tableName]`.
        Any value set for a single table will override the default value set for
        :typoscript:`showHistory`.

    ..  rubric:: hideSets

    ..  confval:: hideSets
        :name: useroptions-hideSets
        :type: comma separated list

        Hides existing :ref:`Site sets <t3coreapi:site-sets>` from the list of available
        sets for backend users, in case only a curated list of sets
        shall be selectable:

        ..  code-block:: typoscript
            :caption: EXT:my_extension/Configuration/user.tsconfig

            options.sites.hideSets := addToList(typo3/fluid-styled-content)

        The :guilabel:`Sites > Setup` GUI will not show hidden sets,
        but makes one exception if a hidden set has already been applied to a site

        In this case a set
        marked as hidden will be shown in the list of currently activated sets (that means
        it can be introspected and removed via backend UI).
