..  include:: /Includes.rst.txt
..  index:: Wizards

..  _page-mod-wizard:

=======
wizards
=======

The `wizards` section allows to customize the *New record wizard* and the
*New content element wizard*.

..  contents::
    :local:

..  index:: Wizards; new content element
..  _pagenewcontentelementwizard:

newContentElement.wizardItems
=============================

New content elements added via TCA to the
:ref:`items <t3tca:columns-select-properties-items>` of field `CType`
of table `tt_content` are automatically added to the New Content Element
Wizard. The following page TSconfig can be used to override values set via
TCA.

..  confval-menu::
    :display: tree

    ..  rubric:: newContentElement.wizardItems

    ..  confval:: newContentElement.wizardItems
        :name: mod-wizards-newContentElement-wizardItems
        :type: array
        :Page TSconfig path: mod.wizards.newContentElement.wizardItems

        In the New Content Element Wizard, content element types are grouped
        together by type. Each such group can be configured independently. The
        four default groups are: `default`, `special`, `forms` and `plugins`.

        ..  rubric:: removeItems

        ..  confval:: removeItems
            :name: mod-wizards-newContentElement-wizardItems-removeItems
            :type: comma separated list of groups
            :Page TSconfig path: mod.wizards.newContentElement.wizardItems.removeItems

            With this setting one or several groups with all their content
            elements can be hidden in the New Content Element Wizard.

            ..  code-block:: typoscript

                # This will remove the "menu" group
                mod.wizards.newContentElement.wizardItems.removeItems := addToList(menu)

        ..  rubric:: [group].before

        ..  confval:: [group].before
            :name: mod-wizards-newContentElement-wizardItems-group-before
            :type: :ref:`string <data-type-string>`
            :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].before

            Sorts [group] in front of the group given.

        ..  rubric:: [group].after

        ..  confval:: [group].after
            :name: mod-wizards-newContentElement-wizardItems-group-after
            :type: :ref:`string <data-type-string>`
            :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].after

            Sorts [group] after the group given.

        ..  rubric:: [group].header

        ..  confval:: [group].header
            :name: mod-wizards-newContentElement-wizardItems-group-header
            :type: plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_
            :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].header

            Name of the group.

        ..  rubric:: [group].elements

        ..  confval:: [group].elements
            :name: mod-wizards-newContentElement-wizardItems-group-elements
            :type: array
            :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].elements

            List of items in the group.

            ..  rubric:: [name]

            ..  confval:: [name]
                :name: mod-wizards-newContentElement-wizardItems-group-elements-name
                :type: array
                :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].elements.[name]

                Configuration for a single item.

                ..  rubric:: iconIdentifier

                ..  confval:: iconIdentifier
                    :name: mod-wizards-newContentElement-wizardItems-group-elements-name-iconIdentifier
                    :type: :ref:`string <data-type-string>`
                    :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].elements.[name].iconIdentifier

                    The icon identifier of the icon you want to display.

                ..  rubric:: iconOverlay

                ..  confval:: iconOverlay
                    :name: mod-wizards-newContentElement-wizardItems-group-elements-name-iconOverlay
                    :type: :ref:`string <data-type-string>`
                    :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].elements.[name].iconOverlay

                    The icon identifier of the overlay icon you want to use.

                ..  rubric:: title

                ..  confval:: title
                    :name: mod-wizards-newContentElement-wizardItems-group-elements-name-title
                    :type: plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_
                    :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].elements.[name].title

                    Name of the item.

                ..  rubric:: description

                ..  confval:: description
                    :name: mod-wizards-newContentElement-wizardItems-group-elements-name-description
                    :type: plain text label or `label reference <https://docs.typo3.org/permalink/t3coreapi:label-reference>`_
                    :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].elements.[name].description

                    Description text for the item.

                ..  rubric:: tt_content_defValues

                ..  confval:: tt_content_defValues
                    :name: mod-wizards-newContentElement-wizardItems-group-elements-name-tt_content_defValues
                    :type: array
                    :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].elements.[name].tt_content_defValues

                    Default values for tt_content fields.

                ..  rubric:: saveAndClose

                ..  confval:: saveAndClose
                    :name: mod-wizards-newContentElement-wizardItems-group-elements-name-saveAndClose
                    :type: bool
                    :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].elements.[name].saveAndClose
                    :default: `false`

                    If `true`, directs the user back to the :guilabel:`Page` module
                    directly instead of showing the FormEngine.

                ..  rubric:: before

                ..  confval:: before
                    :name: mod-wizards-newContentElement-wizardItems-group-elements-name-before
                    :type: :ref:`string <data-type-string>` (comma separated list)
                    :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].elements.[name].before
                    :default: [empty string]
                    :added: 14.2

                    Influences the order of content elements within wizard tabs
                    in the new content element wizard by setting `before` and `after` values in Page TSconfig.

                ..  rubric:: after

                ..  confval:: after
                    :name: mod-wizards-newContentElement-wizardItems-group-elements-name-after
                    :type: :ref:`string <data-type-string>` (comma separated list)
                    :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].elements.[name].after
                    :default: [empty string]
                    :added: 14.2

                    Same as described in `before` section.

                    If no before or after configuration is specified for elements,
                    they will retain their default order (typically the order defined in TCA).

        ..  rubric:: [group].removeItems

        ..  confval:: [group].removeItems
            :name: mod-wizards-newContentElement-wizardItems-group-removeItems
            :type: Comma separated list
            :Page TSconfig path: mod.wizards.newContentElement.wizardItems.[group].removeItems

            Comma separated list of content elements that should be hidden in
            [group].

            ..  code-block:: typoscript
                :caption: EXT:my_sitepackage/Configuration/page.tsconfig

                mod.wizards.newContentElement.wizardItems {
                    special.removeItems := addToList(html)
                }

..  _pageexample1:

Example: Add a new element to the "common" group
------------------------------------------------

..  literalinclude:: _newContentElementWizard.tsconfig
    :language: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  _pageexample2:

Example: Create a new group and add an element to it
----------------------------------------------------

..  literalinclude:: _newContentElementWizardGroup.tsconfig
    :language: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

With the second example, the bottom of the new content element wizard shows:

..  figure:: /Images/GeneratedScreenshots/List/PageTsModWizardsNewContentElementExample2.png
    :alt: Added entry in the new content element wizard

    Added entry in the new content element wizard

..  index::
    Wizards; record
    New Record wizard; order
..  _mod-wizards-newrecord-order:

newRecord.order
===============

..  confval:: newRecord.order
    :name: mod-wizards-newRecord-order
    :type: list of values

    Define an alternate order for the groups of records in the new records
    wizard. Pages and content elements will always be on top, but the
    order of other record groups can be changed.

    Records are grouped by extension keys, plus the special key "system"
    for records provided by the TYPO3 Core.

..  _mod-wizards-newrecord-order-example:

Example: Place the tt_news group at the top of the new record dialog
--------------------------------------------------------------------

Place the tt_news group at the top (after pages and content
elements), other groups follow unchanged:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    mod.wizards.newRecord.order = tt_news

..  index::
    Wizards; record
    New Record wizard; After page button
    New Record wizard; Inside page button
..  _mod-wizards-newrecord-pages:

newRecord.pages
===============

..  confval:: newRecord.pages
    :name: mod-wizards-newRecord-pages
    :type: :ref:`boolean <data-type-boolean>`

    Use the following sub-properties to show or hide the specified links.
    Setting any of these properties to 0 will hide the corresponding link,
    but setting to 1 will leave it visible.

    show.pageAfter
        Show or hide the link to create new pages after the selected page.

    show.pageInside
        Show or hide the link to create new pages inside the selected page.

    show.pageSelectPosition
        Show or hide the link to create new pages at a selected position.

..  _mod-wizards-newrecord-pages-example:

Example: Hide the "Page (inside)" link in the "New Record" dialog
-----------------------------------------------------------------

..  literalinclude:: _newRecordPages.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  figure:: /Images/GeneratedScreenshots/List/PageTsModWizardsNewRecordHideInside.png
    :alt: The modified New record screen without Page (inside)

    The modified new record screen without page (inside)
