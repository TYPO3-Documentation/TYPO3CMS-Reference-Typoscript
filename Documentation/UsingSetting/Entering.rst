:navigation-title: Backend Module

..  include:: /Includes.rst.txt
..  index:: TypoScript; TypoScript backend module
..  _typoscript-module:
..  _typoscript-syntax-typoscript-templates-structure:

=========================
TypoScript backend module
=========================

..  warning::
    TypoScript on a per-site basis can now be entered via
    :ref:`sites and sets <typoscript-site-sets>`. It is still possible but not
    recommended to keep TypoScript in the backend in TYPO3.

TypoScript can be stored in a database record or in a file. Storing it in a file
is recommended as you can keep it under version control, deploy it, etc.

To store your TypoScript in a file, use your site set as a
:ref:`TypoScript provider <t3coreapi:site-sets-typoscript>` or store the
TypoScript in a :ref:`custom site package <t3sitepackage:start>`. Use
the :ref:`Submodule "Active TypoScript" <submodule-active-typoscript>` to analyze how the TypoScript is
interpreted after parsing and combining.

When kept in the database, TypoScript is entered manually in both the
:guilabel:`Constants` and :guilabel:`Setup` fields of template records (which are
stored in the database in table `sys_template`).

..  contents:: The following submodules are available:
    :depth: 1

..  _typoscript-module-overview:

Submodule "TypoScript records overview"
=======================================

This submodule shows all pages that contain TypoScript, either by having
a TypoScript record or by having a
:ref:`Site Set TypoScript provider <t3coreapi:site-sets-typoscript>`.

..  figure:: /Images/GeneratedScreenshots/TypoScriptModule/TypoScriptRecordsOverview.png
    :alt: Module "TypoScript Overview" with a table of the pages that have
        TypoScript and the columns "Page title", "TypoScript definitions",
        "Site set", and "Marked as root"

If TypoScript is added by a record, the link is clickable.

..  _typoscript-syntax-constant-editor:
..  _constant-editor:

Submodule "Constant Editor"
===========================

..  note::
    The constant editor is only available in sites that are based on
    TypoScript records.

..  versionchanged:: 13.3
    With the introduction of the site
    `Site settings editor <https://docs.typo3.org/permalink/t3coreapi:site-settings-editor>`_
    settings can be edited in a comfortable and type safe way on site level.

    The constant editor is kept for backward compatibility.

The backend module :guilabel:`Sites > TypoScript > Constant Editor`
used a special format of
`Comments <https://docs.typo3.org/permalink/t3tsref:typoscript-syntax-syntax-comment-blocks>`_
to display a form for editing the constants.

..  figure:: /Images/GeneratedScreenshots/TypoScriptModule/ConstantEditor.png
    :alt: Screenshot of the TYPO3 Backend showing the constant editor

It is not recommended to introduce new constants in the constant editor.
The documentation of the constant editors comment format can still be found
at `Comment Syntax <https://docs.typo3.org/permalink/t3tsref:typoscript-syntax-constant-editor-comments@12.4>`_


..  _typoscript-module-edit:

Submodule "Edit TypoScript Record"
==================================

..  note::
    The constant editor is only available in sites that are based on
    TypoScript records.

This can be done in the :guilabel:`Sites > TypoScript` module in
the submodule :guilabel:`Edit TypoScript Record`.

..  figure:: /Images/GeneratedScreenshots/TypoScriptModule/EditTypoScriptRecord.png
    :alt: The submodule "Edit TypoScript Record" in the TYPO3 Backend.

When you click on :guilabel:`Edit the whole TypoScript record` you can edit
the record:

..  figure:: /Images/GeneratedScreenshots/TypoScriptModule/ConstantAndSetupRecord.png
    :alt: The submodule whole TypoScript record in edit mode

As the TypoScript record is just a normal record it can also be seen and
edited in the :guilabel:`Content > Records` module.

..  index:: TypoScript; Include as file
..  _typoscript-syntax-typoscript-templates-structure-includes:

Include TypoScript files
------------------------

..  note::
    Only the import of files ending in '.typoscript' or '.tsconfig' is
    supported. Importing legacy files with the legacy endings '.txt' or '.ts'
    **does not work**, even if their names are explicitly used in the import.

In both the "Constants" and "Setup" fields, the
:ref:`@import <typoscript-syntax-includes>` syntax can be
used to include TypoScript contained inside files:

..  literalinclude:: _includes.typoscript
    :caption: EXT:my_sitepackage/Configuration/TypoScript/setup.typoscript

..  index:: TypoScript; Include from extensions
..  _static-includes:

Include TypoScript from extensions
----------------------------------

It is also possible to "Include TypoScript sets" from extensions in a
TypoScript record.

..  rst-class:: bignums-xxl

#.  In the :guilabel:`Sites > TypoScript` module, select
    :guilabel:`Edit TypoScript Record`.

#.  Click :guilabel:`Edit the whole TypoScript record`

#.  Choose the tab :guilabel:`Advanced Options`

#.  Click the templates to include in :guilabel:`Available Items`.

    ..  figure:: /Images/GeneratedScreenshots/TypoScriptModule/IncludeTypoScriptSet.png
        :alt: "Include TypoScript sets" by choosing from the "Available items"

..  versionchanged:: 15.0
    :changelog: important-110641

    If the field :guilabel:`Include TypoScript sets` contains the same
    TypoScript set more than once, TYPO3 now includes only the first one.
    Before v15, a set that was repeated at the end of the field could override the
    sets above it. If you used this, write the overriding values into the
    :guilabel:`Constants` or :guilabel:`Setup` field of the record instead.

TYPO3 includes each TypoScript set only once in a TypoScript record, at the
position of its first occurrence. For example, TYPO3 processes the list `A,B,A`
as `A,B`. This only applies to individual records. If the same TypoScript set
is included in two separate records, the set would be included twice.

..  tip::
    The section :ref:`Provide frontend TypoScript in a TYPO3 extension <extdev-add-typoscript>` explains how extension
    developers can make TypoScript available for inclusion in their
    extensions.


..  index:: TypoScript; Include other TypoScript templates
..  _basedon:

Include other TypoScript records
--------------------------------

It is also possible to include other TypoScript template
records (in the :guilabel:`Include TypoScript records` field).

..  figure:: /Images/GeneratedScreenshots/TypoScriptModule/IncludeTypoScriptRecords.png
    :alt: The field "Include TypoScript records" with one included record

TYPO3 loads the TypoScript sets and the included TypoScript records before the
:guilabel:`Constants` and :guilabel:`Setup` fields of the record that includes
them. The record can therefore override their values. This also applies to an
included record that has TypoScript sets or included records of its own.

..  versionchanged:: 14.3.15
    :changelog: important-107378-1797459600

    Before, the order was reversed for an included record if its
    :guilabel:`Constants` or :guilabel:`Setup` field contained a condition or
    an :typoscript:`@import`. Values in such a record that had no effect before
    are now applied. Check the result in the submodule
    `Active TypoScript <https://docs.typo3.org/permalink/t3tsref:submodule-active-typoscript>`_
    and remove the values that you do not want.

..  index:: TypoScript; Included TypoScript
..  _typoscript-syntax-typoscript-templates-structure-analyzer:

Submodule "Included TypoScript"
===============================

With all those inclusions, it is difficult to have an overview of the
template structure. The submodule :guilabel:`Included TypoScript` provides
an overview of this structure. It shows all the TypoScript files that apply to
the currently selected page, taking into account inclusions and inheritance
along the page tree.

..  figure:: /Images/GeneratedScreenshots/TypoScriptModule/IncludedTypoScript.png
    :alt: A visual representation of how TypoScript is included.

TypoScript definitions are taken into consideration from top to bottom, which means
that properties defined in one TypoScript location may be overridden in another
location, considered at a later point by the TypoScript parser.

You can click on the :guilabel:`{+}` button to see details about the TypoScript
definition and its includes.

..  index:: TypoScript; Active TypoScript
..  _submodule-active-typoscript:

Submodule "Active TypoScript"
=============================

You can use the submodule :guilabel:`Active TypoScript` to debug the
configuration array build after all TypoScript configurations are parsed and
combined. TypoScript Constants and Setup are listed separately here and
Constant usage is shown. However there is no information what location the
setting came from. Use the
:ref:`Submodule "Included TypoScript" <typoscript-syntax-typoscript-templates-structure-analyzer>` to analyze where
TypoScript was set and this module to look at the result.

..  figure:: /Images/GeneratedScreenshots/TypoScriptModule/ActiveTypoScript.png
    :alt: Screenshot of the Active TypoScript submodule in the TYPO3 Backend

    Debug the parsed and combined TypoScript
