..  include:: /Includes.rst.txt
..  index::
    TCEFORM
    Records; editing options
..  _tceform:
..  _pagetceformconfobj:
..  _pagetceformflexformsheet:

=======
TCEFORM
=======

Allows configuration of how edit forms are rendered in page
tree branches in the backend. Can also configure individual tables (for example,
from extensions). You can enable and disable options, blind options in selector boxes, etc.

See the core API document section :ref:`FormEngine <t3coreapi:FormEngine>` for more
details on how records are rendered in the backend.

..  _tceform-apply-properties:

Applying properties
===================

The properties listed below apply in various contexts which are explained in each
property. A full property path depends on the property and where it is
applied. In general, a more specific property path overrides a less specific one:

Some properties apply to single fields and are usually set by table or
by table and record type. Property paths such as
`TCEFORM.[tableName].[fieldName].[propertyName]` configure fields for all types
and `TCEFORM.[tableName].[fieldName].types.[typeName].[propertyName]` configure fields
for specific types, see the
:ref:`TCA type section <t3tca:types>` for details on types.

Setting property paths should become
clearer after you have read through the properties below and looked at the examples.

..  youtube:: B3IQq7pIJ_o

..  _tceformapplypropertiesflexform:

Applying properties to FlexForm fields
--------------------------------------

..  versionchanged:: 15.0
    :changelog: breaking-109783-1776735296

    A comma-separated `[dataStructureKey]` in the former form
    `list_type,CType` is no longer resolved. Use the CType or the record type
    alone.

Other properties also apply to :ref:`FlexForm <t3coreapi:flexforms>` fields,
in this case the full property path including the data structure key has to
be set:

..  code-block:: typoscript

    # TCEFORM.[tableName].[fieldName].[dataStructureKey].[flexSheet].[flexFieldName with escaped dots].[propertyName]
    TCEFORM.tt_content.pi_flexform.sfregister_create.sDEF.settings\.fields\.selected.addItems.ZZZ = ZZZ

The path must always contain the name of the sheet. If the FlexForm has no
sheets, use `sDEF`.

The `[dataStructureKey]` is set to the CType for content elements and the type for all
other tables that have a type field defined.  See
`TCA reference: Using FlexForms <https://docs.typo3.org/permalink/t3tca:columns-flex-ds-pointer>`_
for details.

The flexFieldName is the name of the property in the FlexForm. If it contains
dots `.`, these must be escaped with backslash.

Some properties apply to whole FlexForm sheets, their property path is
`TCEFORM.[tableName].[fieldName].[dataStructureKey].[flexSheet].[propertyName]`.

..  _tceform-properties:

Properties
==========

..  contents::
    :depth: 2
    :local:

..  index::
    Records; select items added
..  _tceform-additems:

addItems
--------

..  confval:: addItems
    :name: tceform-addItems
    :type: plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_

    Change the list of items in :ref:`TCA type=select <t3tca:columns-select>` fields. Using this property,
    items can be added to the list. Note that the added elements might be removed if the selector represents
    records: If the select box is a relation to another table. In that case only existing records
    will be preserved.

    The subkey :typoscript:`icon` will allow to add your own icons to new values.

    The subkey :typoscript:`group` can be used to insert a new element into an
    existing select item group by settings the value to the group identifier.
    The grouping is usually displayed in select fields with groups available.

    This property is available for various levels:

    table level, example:
        `TCEFORM.tt_content.header_layout.addItems`

    table and record type level, example:
        `TCEFORM.tt_content.header_layout.types.textpic.addItems`

    Flex form field level, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.addItems`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

    ..  warning::
        Do not add page types this way (using `TCEFORM.pages.doktype.addItems`), instead the proper
        PHP API should be used to do this, see :ref:`Core APIs <t3coreapi:page-types>` for details.

..  _tceform-additems-example:

Example: Add header layout option
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_addItems.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

Instead of adding files by path, icon identifiers should be used.

..  index::
    Records; labels changed
..  _tceform-altlabels:

altLabels
---------

..  confval:: altLabels
    :name: tceform-altLabels
    :type: plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_

    This property applies to :ref:`TCA type=select <t3tca:columns-select>`,
    :ref:`TCA type=check <t3tca:columns-check>` and :ref:`TCA type=radio <t3tca:columns-radio>`.

    This property allows you to enter alternative labels for the items in the list. For a single checkbox or radio
    button, use `default`, for multiple checkboxes and radiobuttons, use an integer for their position starting at 0.

    This property is available for various levels:

    table level:
        `TCEFORM.[tableName].[fieldName].altLabels`

    table and record type level:
        `TCEFORM.[tableName].[fieldName].types.[typeName].altLabels`

    Flex form field level, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.altLabels`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  _tceform-altlabels-example:

Example: Override labels for document types
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_altLabels.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  figure:: /Images/GeneratedScreenshots/List/PagesDoktypeDifferentLabels.png
    :alt: The Page types with modified labels

    The Page types with modified labels

..  note::

    If the item has an **empty** value, the syntax is slightly different and an additional dot must be provided,
    like on this example:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.tt_content.space_before_class.altLabels.. = foo

Note the *double dot* after `altLabels`.

..  _tceform-page-tsconfig-id:

PAGE_TSCONFIG_ID
----------------

..  confval:: PAGE_TSCONFIG_ID
    :name: tceform-PAGE_TSCONFIG_ID
    :type: :ref:`integer <data-type-integer>`

    This option allows to provide a value for dynamic SQL-WHERE parameters. The
    value is defined for a specific field of a table. For usage with flexform
    fields, the entire path to a sub-field must be provided.

..  note::

    This value can be used for the TCA property :ref:`foreign_table_where <t3tca:columns-select-properties-foreign-table-where>`,
    for the `addWhere` part of the :ref:`suggest wizard <pagetceformsuggest>`,
    and for the :ref:`startingPoints <tceform-tree-startingpoints-markers>`
    of a tree.

..  _tceform-page-tsconfig-id-example:

Example: Substitute a marker in a plugin FlexForm
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.myField.PAGE_TSCONFIG_ID = 22

In this example, the value will substitute the marker in a plugin FlexForm.

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.tx_myextension_table.myfield.PAGE_TSCONFIG_ID = 22

This example might be used for a record in an extension. It refers to a
table called `tx_myextension_table` and the field `myfield`. Here the marker will
be substituted by the value `22`.

..  _tceform-page-tsconfig-idlist:

PAGE_TSCONFIG_IDLIST
--------------------

..  confval:: PAGE_TSCONFIG_IDLIST
    :name: tceform-PAGE_TSCONFIG_IDLIST
    :type: list of integers

    See above.

..  _tceform-page-tsconfig-idlist-example:

Example: Substitute a list of IDs in a plugin FlexForm
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.myField.PAGE_TSCONFIG_IDLIST = 20,21,22

In this example, the value will substitute the marker in a plugin FlexForm.

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.tx_myextension_table.myfield.PAGE_TSCONFIG_IDLIST = 20,21,22

This example might be used for a record in an extension. It refers to a
table called `tx_myextension_table` and the field `myfield`. Here the marker will
be substituted by the list of integers.


..  _tceform-page-tsconfig-str:

PAGE_TSCONFIG_STR
-----------------

..  confval:: PAGE_TSCONFIG_STR
    :name: tceform-PAGE_TSCONFIG_STR
    :type: :ref:`string <data-type-string>`

    See above.

..  _tceform-page-tsconfig-str-example:

Example: Substitute a string in a plugin FlexForm
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.myField.PAGE_TSCONFIG_STR = %hello%

In this example, the value will substitute the marker in a plugin FlexForm.

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.tx_myextension_table.myfield.PAGE_TSCONFIG_STR = %hello%

This example might be used for a record in an extension. It refers to a
table called `tx_myextension_table` and the field `myfield`. Here the marker will
be substituted by the given value.


..  index::
    Records; field configuration
..  _pagetsconfigtceformcolorpalette:

colorPalette
------------

..  confval:: colorPalette
    :name: tceform-colorPalette
    :type: :ref:`string <data-type-string>`

     Assign a :ref:`color palette <pagecolorpalettes>` to a specific field of a
     table, for all fields within a table or a global configuration affecting all
     color pickers within :ref:`FormEngine <t3coreapi:FormEngine>`. If no palette
     is defined, FormEngine falls back to all configured colors.

..  _pagetsconfigtceformcolorpalette-example:

Example: Assign a palette to a field
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_pageTsConfigTceFormColorPalette.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig


..  index::
    Records; field configuration
..  _pagetsconfigtceformconfig:

config
------

..  confval:: config
    :name: tceform-config

     ..  deprecated:: 15.0
         :changelog: deprecation-110865-1790803661

         For a field of TCA type `uuid`, the option
         :typoscript:`config.enableCopyToClipboard` has moved to
         :typoscript:`config.appearance.copyToClipboard`. The old option still
         works until TYPO3 v16.0, but logs a deprecation. Before, the value
         `0` did not hide the copy to clipboard button.

         ..  code-block:: tsconfig
             :caption: EXT:my_extension/Configuration/page.tsconfig

             # Before
             TCEFORM.tx_myextension_domain_model_item.identifier.config.enableCopyToClipboard = 0

             # After
             TCEFORM.tx_myextension_domain_model_item.identifier.config.appearance.copyToClipboard = 0

     This setting allows to override TCA field configuration. This will influence configuration settings in
     :php:`$GLOBALS['TCA'][<tableName>]['columns'][<fieldName>]['config'][<key>]`, see
     :ref:`TCA reference <t3tca:columns-properties-config>` for details.

     Not all configuration options can be overridden, the properties are restricted and depend on the
     :ref:`field type <t3tca:columns-types>`. The array
     `typo3/sysext/backend/Classes/Form/Utility/FormEngineUtility.php->$allowOverrideMatrix`
     within :ref:`FormEngine code <t3coreapi:FormEngine>` defines details:

     ..  literalinclude:: _codesnippets/_FormEngineUtility.php
         :caption: typo3/sysext/backend/Classes/Form/Utility/FormEngineUtility.php

     The reason that not all properties can be changed is that
     internally, the :ref:`DataHandler <t3coreapi:datahandler-basics>` performs database
     operations which require finalized :ref:`TCA <t3tca:start>` definitions
     that are accessed without this TSconfig getting interpreted. This mismatch
     would then lead to inconsistencies.

     An `input` or `text` TCA field can *not* enable the
     :ref:`RTE <typo3/cms-rte-ckeditor:introduction>` via the
     :typoscript:`config.enableRichtext` option due to similar reasons in respect
     to the DataHandler.

     Also, if for example the :typoscript:`max` definition of a field is made
     larger than the TCA definition of that field, you may need to to change
     the file :file:`ext_tables.sql` (see :ref:`ext_tables.sql <t3coreapi:ext_tables-sql>`)
     to adjust column definitions, especially when using the
     :ref:`Auto-generated structure <t3coreapi:auto-generated-db-structure>`.

     The property :typoscript:`config` is available for these levels:

     table level, example:
         :typoscript:`TCEFORM.tt_content.header.config.max`

     table and record type level, example:
         :typoscript:`TCEFORM.tt_content.header.types.textpic.config.max`

     Flex form field level, example:
         No current TYPO3 version allows to override the configuration of
         Flex form fields, even though this was previously documented here.
         This may change in future versions.

     ..  todo: Removed, because this is broken in every known TYPO3 version.
     ..  todo: Maybe re-enable this, if it gets fixed in a future release
         :typoscript:`TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.myInputField.config.max`

         Where :typoscript:`sDEF` is the sheet name and :typoscript:`myext_pi1` the name
         of the plugin.

..  index::
    Records; tree configuration
..  _pagetsconfigtceformconfigtreeconfig:

config.treeConfig
-----------------

..  confval:: config.treeConfig
    :name: tceform-config-treeConfig
    :type: array

    The `treeConfig` sub properties of :ref:`TCEFORM.config <pagetsconfigtceformconfig>` are dedicated to the TCA config type
    `select` with :ref:`renderType=selectTree <t3tca:columns-select-rendertype-selectTree>`
    and to the TCA config type :ref:`category <t3tca:columns-category>`. A couple of
    :ref:`treeConfig <t3tca:columns-select-properties-treeconfig>` properties can be overridden on page TSconfig level, see their detailed description
    in the :ref:`TCA reference <t3tca:columns-select-properties-treeconfig>`:

    ..  literalinclude:: _codesnippets/_pageTsConfigTceFormConfigTreeConfig.typoscript
        :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    ..  _tceform-tree-startingpoints-markers:

    ..  versionadded:: 15.0
        :changelog: feature-75037-1758268800

    `startingPoints` accepts the same markers as in TCA, see
    :confval:`startingPoints <t3tca:select-treeconfig-startingpoints>`. They
    are resolved after the override, so `###PAGE_TSCONFIG_ID###` and
    `###PAGE_TSCONFIG_IDLIST###` take their values from
    :confval:`PAGE_TSCONFIG_ID <tceform-PAGE_TSCONFIG_ID>` and
    :confval:`PAGE_TSCONFIG_IDLIST <tceform-PAGE_TSCONFIG_IDLIST>` of the same
    field. A marker that cannot be resolved is removed from the list.

    This tree starts at the records with the uids 12 and 34:

    ..  code-block:: typoscript
        :caption: EXT:my_extension/Configuration/page.tsconfig

        TCEFORM.tx_myextension_table.categories {
          PAGE_TSCONFIG_IDLIST = 12,34
          config.treeConfig.startingPoints = ###PAGE_TSCONFIG_IDLIST###
        }

    This property is available for various levels:

    table level, example:
        `TCEFORM.tt_content.myField.config.treeConfig.startingPoints`

    table and record type level, example:
        `TCEFORM.tt_content.header.types.config.treeConfig.startingPoints`

    Flex form field level, example:
        No current TYPO3 version allows to override the configuration of
        Flex form fields, even though this was previously documented here.
        This may change in future versions.

    ..  todo: Removed, because this is broken in every known TYPO3 version.
    ..  todo: Maybe re-enable this, if it gets fixed in a future release
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.config.treeConfig.startingPoints`

        Where `sDEF` is the sheet name and :typoscript:`myext_pi1` the name
        of the plugin. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.


..  index::
    Records; field description
..  _tceform-description:

description
-----------

..  figure:: /Images/GeneratedScreenshots/Input1.png
    :zoom: lightbox
    :alt: A common input field in the TYPO3 backend

..  confval:: description
    :name: tceform-description
    :type: :ref:`string <data-type-string>`

    This property sets or overrides the TCA property
    :ref:`TCA description <t3tca:columns-properties-description>`, which allows to
    define a description for a TCA field, next to its label.

    ..  literalinclude:: _codesnippets/_description.typoscript
        :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    As already known from other properties, this can also be configured for a
    specific language.

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/page.tsconfig

        TCEFORM.tt_content.header.description.de = override description for DE

    The option can be used on a per record type basis, too.

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/page.tsconfig

        TCEFORM.tt_content.header.types.textpic.description = override description for textpic

    Also referencing language labels is supported.

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/page.tsconfig

        TCEFORM.tt_content.header.description = LLL:my_extension.messages:override_description

..  index::
    Records; field disabled
..  _tceform-disabled:

disabled
--------

..  confval:: disabled
    :name: tceform-disabled
    :type: :ref:`boolean <data-type-boolean>`

    If set, the field is not displayed in the backend form of the record.
    However, the field can still be set by other means. For example if
    this property is set:
    :typoscript:`TCEFORM.tt_content.colPos.disabled = 1` the :guilabel:`Column` field
    will not be displayed in the content elements form. The
    content element can still be moved to another column which internally also
    sets the field `colPos`. Fields with the TSconfig property
    :tsconfig:`TCEFORM.<table>.<field>.disabled` therefore show the same
    behaviour as fields of the TCA type :ref:`passthrough <t3tca:columns-passthrough>`.

    table level, example:
        `TCEFORM.tt_content.header.disabled`

    table and record type level, example:
        `TCEFORM.tt_content.header.types.textpic.disabled`

    Flex form sheet level. If set, the entire tab is not rendered, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.disabled`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

    Flex form field level, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.disabled`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  _tceform-disabled-example:

Example: Disable editing of the page title
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_disabled.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  index::
    Records; select items  disable "INVALID VALUE"
..  _pageformenginedisablenomatchingelement:

disableNoMatchingValueElement
-----------------------------

..  confval:: disableNoMatchingValueElement
    :name: tceform-disableNoMatchingValueElement
    :type: :ref:`boolean <data-type-boolean>`

    This property applies only to items in :ref:`TCA type=select <t3tca:columns-select>` fields.
    If a selector box value is not available among the options in the box, the default behavior
    of TYPO3 is to preserve the value and to show a label which warns about this special state:

    ..  figure:: /Images/GeneratedScreenshots/List/SelectInvalidValue.png
        :alt: A missing selector box value is indicated by a warning message

        A missing selector box value is indicated by a warning message

    If disableNoMatchingValueElement is set, the element "INVALID VALUE" will not be added to the list.

    This property is available for various levels:

    table level, example:
        `TCEFORM.tt_content.header_layout.disableNoMatchingValueElement`

    table and record type level, example:
        `TCEFORM.tt_content.header_layout.types.textpic.disableNoMatchingValueElement`

    Flex form field level, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.disableNoMatchingValueElement`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  _pageformenginedisablenomatchingelement-example:

Example: Disable "INVALID VALUE ..." label
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_pageFormEngineDisableNoMatchingElement.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

Now the selector box will default to the first element in the selector box:

..  figure:: /Images/GeneratedScreenshots/List/SelectNoInvalidValue.png
    :alt: Instead of show a warning message the system choose the first element in the selector box

    Instead of show a warning message the system choose the first element in the selector box


..  index::
    Records; fileFolderConfig
..  _filefolderconfig:

fileFolderConfig
----------------

..  confval:: fileFolderConfig
    :name: tceform-fileFolderConfig
    :type: array

    The special :ref:`fileFolder configuration options
    <t3tca:columns-select-properties-fileFolderConfig>`
    for TCA columns of type :ref:`TCA type=select <t3tca:columns-select>` can
    be used to fill a select field with files (images / icons) from a defined
    folder.

    The `fileFolderConfig` TCA configuration can be overridden with page
    TSconfig, allowing administrators to use different folders or different file
    extensions, per site.

    The same sub properties as in the `fileFolderConfig` TCA configuration are
    available:

    ..  literalinclude:: _codesnippets/_fileFolderConfig.typoscript
        :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    This property is available for various levels:

    table level:
        `TCEFORM.[tableName].[fieldName].fileFolderConfig.folder`

    table and record type level:
        `TCEFORM.[tableName].[fieldName].types.[typeName].fileFolderConfig.folder`

    Flex form field level, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.fileFolderConfig.folder`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  index::
    Records; select items user function
..  _itemsprocfunc:

itemsProcFunc
-------------

..  confval:: itemsProcFunc
    :name: tceform-itemsProcFunc
    :type: custom

    This property applies only to items in :ref:`TCA type=select <t3tca:columns-select>` fields. The properties of
    this key is passed on to the :ref:`itemsProcFunc <t3tca:columns-select-properties-itemsprocfunc>` in the
    parameter array by the key "TSconfig".

    This property is available for various levels:

    table level:
        `TCEFORM.[tableName].[fieldName].itemsProcFunc`

    table and record type level:
        `TCEFORM.[tableName].[fieldName].types.[typeName].itemsProcFunc`

    Flex form field level, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.itemsProcFunc`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  index::
    Records; select items remove
..  _tceform-keepitems:

keepItems
---------

..  confval:: keepItems
    :name: tceform-keepItems
    :type: list of values

    Change the list of items in :ref:`TCA type=select <t3tca:columns-select>` fields. Using this property,
    all items except those defined here are removed.

    This property is available for various levels:

    table level, example:
        `TCEFORM.tt_content.header_layout.keepItems`

    table and record type level, example:
        `TCEFORM.tt_content.header_layout.types.textpic.keepItems`

    Flex form field level, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.keepItems`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  _tceform-keepitems-example:

Example: Show only standard and spacer pages
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_keepItems.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  index::
    Records; Field label

..  _tceform-label:

label
-----

..  confval:: label
    :name: tceform-label
    :type: plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_

    This allows you to enter alternative labels for any field. The value can be
    a plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_
    to a localization file, the system will then look up the selected backend user language and tries
    to fetch the localized string if available. However, it is also possible to override these by
    appending the language key and hard setting a value, for example `label.de = Neuer Feldname`.

    This property is available for various levels:

    table level, example:
        `TCEFORM.[tableName].[fieldName].label`

    table and record type level, example:
        `TCEFORM.[tableName].[fieldName].types.[typeName].label`

    Flex form field level, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.label`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  _tceform-label-example:

Example: Override the label of a field
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_tceformLabel.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig


..  index::
    Records; label for no matching value
..  _tceform-nomatchingvalue-label:

noMatchingValue_label
---------------------

..  confval:: noMatchingValue_label
    :name: tceform-noMatchingValue_label
    :type: plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_

    This property applies only to items in :ref:`TCA type=select <t3tca:columns-select>` fields, it allows defining
    a different label of the :ref:`noMatchingValue <pageformenginedisablenomatchingelement>` element.

    It is possible to use the placeholder `%s` to insert the value. If the property is set to empty,
    the label will be blank.

    This property is available for various levels:

    table level, example:
        `TCEFORM.tt_content.header_layout.noMatchingValue_label`

    table and record type level, example:
        `TCEFORM.tt_content.header_layout.types.textpic.noMatchingValue_label`

    Flex form field level, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.noMatchingValue_label`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  _tceform-nomatchingvalue-label-example:

Example: Replace "INVALID VALUE ..." label with another string
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_noMatchingValueLabel.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  figure:: /Images/GeneratedScreenshots/List/SelectInvalidValueDifferentLabel.png
    :alt:  An invalid selector box value is indicated by a warning message

    An invalid selector box value is indicated by a warning message


..  index::
    Records; select items remove
..  _tceform-removeitems:

removeItems
-----------

..  confval:: removeItems
    :name: tceform-removeItems
    :type: list of values

    Change the list of items in :ref:`TCA type=select <t3tca:columns-select>` fields. Using this property,
    single items can be removed, leaving all others.

    This property is available for various levels:

    table level, example:
        `TCEFORM.tt_content.header_layout.removeItems`

    table and record type level, example:
        `TCEFORM.tt_content.header_layout.types.textpic.removeItems`

    Flex form field level, example:
        `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.settings\.myfield.removeItems`

        Where `sDEF` is the sheet name. For a description
        see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  _tceform-removeitems-example:

Example: Remove "Recycler" and "Spacer" page types
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_removeItems.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  index::
    FlexForm; Sheet description
..  _tceform-sheetdescription:

sheetDescription
----------------

..  confval:: sheetDescription
    :name: tceform-sheetDescription
    :type: plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_

    Specifies a description for the sheet shown in the FlexForm.

    This property is only available on flex form sheet level, for example
    `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.sheetDescription`.

    Where `sDEF` is the sheet name. For a description
    see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.


..  index::
    FlexForm; Sheet short description
..  _tceform-sheetshortdescr:

sheetShortDescr
---------------

..  confval:: sheetShortDescr
    :name: tceform-sheetShortDescr
    :type: plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_

    Specifies a short description of the sheet used as link title in the tab-menu.

    This property is only available on flex form sheet level, example:
    `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.sheetShortDescription`.

    Where `sDEF` is the sheet name. For a description
    see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  index::
    FlexForm; Sheet title
..  _tceform-sheettitle:

sheetTitle
----------

..  confval:: sheetTitle
    :name: tceform-sheetTitle
    :type: plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_

    Set the title of the sheet / tab in a FlexForm configuration.

    This property is only available on flex form sheet level, example:
    `TCEFORM.tt_content.pi_flexform.myext_pi1.sDEF.sheetTitle`.

    Where `sDEF` is the sheet name. For a description
    see the section :ref:`Applying properties to FlexForm fields <tceformapplypropertiesflexform>` on this page.

..  _tceform-sheettitle-example:

Example: Rename the first tab of the FlexForm plugin
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_sheetTitle.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  index::
    Records; Suggest wizard
    Suggest wizard
..  _pagetceformsuggest:

suggest
-------

Configuration of the suggest wizard that is available and often enabled
for :ref:`TCA type=group <t3tca:columns-group>` fields.

..  figure:: /Images/GeneratedScreenshots/List/TcaTypeGroupSuggest.png
    :alt: A configured suggest wizard

    A configured suggest wizard

The properties listed below are available on various levels. A more specific setting overrides
a less specific one:

Configuration of all suggest wizards in all tables for all target query tables:
    `TCEFORM.suggest.default`

Configuration of all suggest wizards in all tables looking up records from a specific target table:
    `TCEFORM.suggest.[queryTable]`

Configuration of one suggest wizard field in one table for all target query tables:
    `TCEFORM.[tableName].[fieldName].suggest.default`

Configuration of one suggest wizard field in one table for a specific target query table:
    `TCEFORM.[tableName].[fieldName].suggest.[queryTable]`

Configuration of one suggest wizard field in a flex form field of one table for all target query tables:
    `TCEFORM.[tableName].[fieldName].[dataStructureKey].[sheetName].[flexFieldName].suggest.default`

Configuration of one suggest wizard field in a flex form field of one table for a specific target query table:
    `TCEFORM.[tableName].[fieldName].[dataStructureKey].[sheetName].[flexFieldName].suggest.[queryTable]`

..  index::
    Suggest wizard; Search fields additional
..  _tceform-suggest-additionalsearchfields:

suggest.additionalSearchFields
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: suggest.additionalSearchFields
    :name: tceform-suggest-additionalSearchFields
    :type: :ref:`string <data-type-string>`

    Comma-separated list of fields the suggest wizard should also search in. By default the wizard looks only in the
    fields listed in the :ref:`label <t3tca:ctrl-reference-label>` and :ref:`label_alt <t3tca:ctrl-reference-label-alt>`
    of TCA :ref:`ctrl properties <t3tca:ctrl-reference>`.


..  index::
    Suggest wizard;  Where statement
..  _tceform-suggest-addwhere:

suggest.addWhere
~~~~~~~~~~~~~~~~

..  confval:: suggest.addWhere
    :name: tceform-suggest-addWhere
    :type: :ref:`string <data-type-string>`

    Additional WHERE clause (with AND at the beginning).

    Markers possible for replacement:

    *   ###THIS_UID###
    *   ###CURRENT_PID###
    *   :ref:`###PAGE_TSCONFIG_ID### <page_tsconfig_id>`
    *   :ref:`###PAGE_TSCONFIG_IDLIST### <page_tsconfig_idlist>`
    *   :ref:`###PAGE_TSCONFIG_STR### <page_tsconfig_str>`

..  _tceform-suggest-addwhere-example:

Example: limit storage_pid to the children of a certain page
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.pages.storage_pid.suggest.default {
        addWhere = AND pages.pid=###PAGE_TSCONFIG_ID###
    }

..  index::
    Suggest wizard; CSS class
..  _tceform-suggest-cssclass:

suggest.cssClass
~~~~~~~~~~~~~~~~

..  confval:: suggest.cssClass
    :name: tceform-suggest-cssClass
    :type: :ref:`string <data-type-string>`

    Add a CSS class to every list item of the result list.

    ..  literalinclude:: _codesnippets/_cssClass.typoscript
        :caption: EXT:my_sitepackage/Configuration/page.tsconfig


..  index::
    Suggest wizard; hide
..  _tceform-suggest-hide:

suggest.hide
~~~~~~~~~~~~

..  confval:: suggest.hide
    :name: tceform-suggest-hide
    :type: :ref:`boolean <data-type-boolean>`

    Hide the suggest field. Works only for single fields.

..  _tceform-suggest-hide-example:

Example: Hide the suggest field for the storage_pid
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.pages.storage_pid.suggest.default {
        hide = 1
    }


..  index::
    Suggest wizard; Characters max
..  _tceform-suggest-maxpathtitlelength:

suggest.maxPathTitleLength
~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: suggest.maxPathTitleLength
    :name: tceform-suggest-maxPathTitleLength
    :type: :ref:`positive integer <data-type-positive-integer>`

    Maximum number of characters to display when a path element is too long.

..  _tceform-suggest-maxpathtitlelength-example:

Example: Limit the suggest field to 30 characters
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.suggest.default {
        maxPathTitleLength = 30
    }

..  index::
    Suggest wizard; Characters min
..  _tceform-suggest-minimumcharacters:

suggest.minimumCharacters
~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: suggest.minimumCharacters
    :name: tceform-suggest-minimumCharacters
    :type: :ref:`positive integer <data-type-positive-integer>`
    :default: 2

    Minimum number of characters needed to start the search. Works only for single fields.

..  _tceform-suggest-minimumcharacters-example:

Example: Start the suggest search after 3 characters
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCEFORM.pages.storage_pid.suggest.default {
        minimumCharacters = 3
    }


..  index::
    Suggest wizard; pid levels
..  _tceform-suggest-piddepth:

suggest.pidDepth
~~~~~~~~~~~~~~~~

..  confval:: suggest.pidDepth
    :name: tceform-suggest-pidDepth
    :type: :ref:`positive integer <data-type-positive-integer>`

    Expand pidList by this number of levels. Only has an effect, if pidList has a value.

..  _tceform-suggest-piddepth-example:

Example: Set search depth for suggest field
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  literalinclude:: _codesnippets/_pidDepth.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  index::
    Suggest wizard; pid list
..  _tceform-suggest-pidlist:

suggest.pidList
~~~~~~~~~~~~~~~

..  confval:: suggest.pidList
    :name: tceform-suggest-pidList
    :type: list of values

    Limit the search to certain pages (and their subpages). When pidList is empty all pages will be included
    in the search as long as the backend user is allowed to see them.

..  _tceform-suggest-pidlist-example:

Example: Limit suggest search to records on certain pages
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  literalinclude:: _codesnippets/_pidList.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig


..  index::
    Suggest wizard; receiver php class
..  _tceform-suggest-receiverclass:

suggest.receiverClass
~~~~~~~~~~~~~~~~~~~~~

..  confval:: suggest.receiverClass
    :name: tceform-suggest-receiverClass
    :type: Fully Qualified PHP class name
    :default: :php:`\TYPO3\CMS\Backend\Form\Element\SuggestDefaultReceiver`

    PHP class alternative receiver class - the file that holds the class should be derived
    from :php:`\TYPO3\CMS\Backend\Form\Element\SuggestDefaultReceiver`.

..  index::
    Suggest wizard; rendering user function
..  _tceform-suggest-renderfunc:

suggest.renderFunc
~~~~~~~~~~~~~~~~~~

..  confval:: suggest.renderFunc
    :name: tceform-suggest-renderFunc
    :type: :ref:`string <data-type-string>`

    ..  important::

        ..  versionchanged:: 14.0

            PHP functions called via TypoScript **must** now use the PHP
            attribute :php:`#[AsAllowedCallable]`
            (:php:`TYPO3\CMS\Core\Attribute\AsAllowedCallable`).

    User function to manipulate the displayed records in the result.

..  index::
    Suggest wizard; Where statement
..  _tceform-suggest-searchcondition:

suggest.searchCondition
~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: suggest.searchCondition
    :name: tceform-suggest-searchCondition
    :type: :ref:`string <data-type-string>`

    Additional WHERE clause (no AND needed to prepend).

..  _tceform-suggest-searchcondition-example:

Example: Only search on pages with doktype=1
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  literalinclude:: _codesnippets/_searchCondition.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  index::
    Suggest wizard; Search whole phrase
..  _tceform-suggest-searchwholephrase:

suggest.searchWholePhrase
~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: suggest.searchWholePhrase
    :name: tceform-suggest-searchWholePhrase
    :type: :ref:`boolean <data-type-boolean>`
    :default: 0

    Whether to do a `LIKE=%mystring%` (searchWholePhrase = 1) or a
    `LIKE=mystring%` (to do a real find as you type).

..  _tceform-suggest-searchwholephrase-example:

Example: Search only for whole phrases
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  literalinclude:: _codesnippets/_searchWholePhrase.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig
