..  include:: /Includes.rst.txt
..  index::
    TCAdefaults
    Records; Default values
..  _pagetstcadefaults:

===========
TCAdefaults
===========

..  versionadded:: 14.0
    The :typoscript:`TCAdefaults` configuration has been extended to support
    type-specific syntax similar to `TCEFORM <https://docs.typo3.org/permalink/t3tsref:tceform>`_,
    enabling different default values based on the record type.

This allows the `default` values of `TCA` fields available
for various TCA column types to be set or overridden, for instance for
:ref:`type=input <t3tca:columns-input-properties-default>`.

Default values can be set at the type level: `TCAdefaults.[table name].[field].types.[type]`
or field level: `TCAdefaults.[table name].[field]`

This key is also available at the :ref:`User TSconfig level <usertstcadefaults>`.
The order of setting default values when creating new records in the backend is
this:

#.  Database field default value
#.  Value from `$GLOBALS['TCA']`
#.  Field-level `user TSconfig <https://docs.typo3.org/permalink/t3tsref:usertstcadefaults>`_
#.  Type-level `user TSconfig <https://docs.typo3.org/permalink/t3tsref:usertstcadefaults>`_
#.  Field-level `page TSconfig <https://docs.typo3.org/permalink/t3tsref:pagetstcadefaults>`_
#.  Type-level `page TSconfig <https://docs.typo3.org/permalink/t3tsref:pagetstcadefaults>`_
#.  Value from "defVals" GET variables
#.  Value from previous record based on
    :ref:`useColumnsForDefaultValues <t3tca:ctrl-reference-usecolumnsfordefaultvalues>`

..  versionchanged:: 15.0
    :changelog: important-107327-1770297680

The :php:`\TYPO3\CMS\Core\DataHandling\DataHandler` uses the same order for
the values from TCA, user TSconfig and page TSconfig when it creates a record
without the backend form, see
`TCAdefaults in the DataHandler <https://docs.typo3.org/permalink/t3tsref:usertstcadefaults-datahandler>`_.

..  _pagetstcadefaults-flexform:

Set default values of FlexForm fields
=====================================

..  versionadded:: 15.0
    :changelog: feature-102239-1794220811

`TCAdefaults` can set the default values of the fields in a
`FlexForm <https://docs.typo3.org/permalink/t3coreapi:flexforms>`_. The path has
the same syntax as the path
`for FlexForm fields in TCEFORM <https://docs.typo3.org/permalink/t3tsref:tceformapplypropertiesflexform>`_:

`TCAdefaults.[table name].[field].[data structure key].[sheet].[FlexForm field]`

The data structure key of a content element is its CType. If the FlexForm has
no sheets, use `sDEF` as the name of the sheet. Escape each dot in the name of
the FlexForm field with a backslash:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCAdefaults.tt_content.pi_flexform.myextension_list.sDEF {
      settings\.orderBy = title
      settings\.limit = 5
    }

The value takes precedence over the
`default value in the data structure <https://docs.typo3.org/permalink/t3coreapi:default-flexforms-attribute>`_.
A value in page TSconfig takes precedence over a value in
`user TSconfig <https://docs.typo3.org/permalink/t3tsref:usertstcadefaults-flexform>`_.

TYPO3 uses these values only when an editor creates a record in a backend form.
They do not apply to:

*   existing records, even if the FlexForm field has no value yet
*   fields in FlexForm section containers
*   records that are created with the
    :php:`\TYPO3\CMS\Core\DataHandling\DataHandler`

..  _pagetstcadefaults-example:

Example: Do not hide newly created pages by default
===================================================

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    TCAdefaults.pages.hidden = 0

..  _pagetstcadefaults-example-type:

Example: Set type specific default values
=========================================

..  literalinclude:: _type.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig
