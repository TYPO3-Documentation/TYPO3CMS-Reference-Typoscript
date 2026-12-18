..  include:: /Includes.rst.txt

..  _backend-layouts:

===============
Backend layouts
===============

Backend layouts were initially introduced to display editable versions of the
webpages in the backend (in the :guilabel:`Page` module). However, they have now
increased their functionality and can be used for frontend rendering as well. Using
TypoScript, the Fluid template for a webpage is chosen depending on which backend
layout a page has. (The TypoScript :confval:`data:pagelayout <t3tsref:data-pagelayout>`
function retrieves the backend layout).

..  figure:: /Images/GeneratedScreenshots/BackendLayouts/PageModule.png

    The :guilabel:`Content > Layout` module with a backend layout that has 3 content areas.

Backend layouts contain content areas that are organized in rows and columns. Content
areas can span multiple rows and columns, but they cannot be nested. For nested layouts in the
backend, use an extension like :composer:`b13/container`.

The page TSconfig for the backend layout above can be found in the site package
tutorial: :ref:`Create backend page layouts <t3sitepackage:backend-page-layouts>`.

..  confval-menu::

..  _backend-layouts-backendlayout:

BackendLayouts.[backendLayout]
------------------------------

..  confval:: BackendLayouts.[backendLayout]
    :name: mod-web-layout-BackendLayouts
    :type: array
    :Page TSconfig path: mod.web_layout.BackendLayouts

    ..  rubric:: title

    ..  confval:: title
        :name: mod-web-layout-BackendLayouts-backendLayout-title
        :type: :ref:`string <data-type-string>` or language identifier

        The title of a backend layout. It will be displayed in the page
        properties in the backend.

        ..  figure:: /Images/GeneratedScreenshots/BackendLayouts/PageProperties.png
            :caption: Choose the backend layout in the page properties

    ..  rubric:: icon

    ..  confval:: icon
        :name: mod-web-layout-BackendLayouts-backendLayout-icon
        :type: :ref:`string <data-type-string>`, extension path to an image file

        The icon in the page properties.

        ..  code-block:: tsconfig
            :caption: EXT:bootstrap_package/Configuration/TsConfig/Page/Mod/WebLayout/BackendLayouts/subnavigation_right_2_columns.tsconfig

            mod.web_layout.BackendLayouts.subnavigation_right_2_columns {
                icon = EXT:bootstrap_package/Resources/Public/Icons/BackendLayouts/subnavigation_right_2_columns.svg
            }

    ..  rubric:: config.backend_layout

    ..  confval:: config.backend_layout

        ..  rubric:: colCount

        ..  confval:: colCount
            :name: mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout.colCount
            :type: :ref:`integer <data-type-integer>`

            The total number of columns in the backend layout.

        ..  rubric:: rowCount

        ..  confval:: rowCount
            :name: mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout.rowCount
            :type: :ref:`integer <data-type-integer>`

            The total number of rows in the backend layout.

        ..  rubric:: rows.[row].columns.[col]

        ..  confval:: rows.[row].columns.[col]

            ..  rubric:: name

            ..  confval:: name
                :name: mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout-rows-row-columns-col-name
                :type: :ref:`string <data-type-string>` or language identifier

                The name of the input area where content elements can be added. Will be
                displayed in the :guilabel:`Page` module.

            ..  rubric:: colPos

            ..  confval:: colPos
                :name: mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout-rows-row-columns-col-colPos
                :type: :ref:`integer <data-type-integer>`, 0 - maxInt

                If content elements have been  added to this area, the value of `colPos`

            ..  rubric:: identifier

            ..  confval:: identifier
                :name: mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout-rows-row-columns-col-identifier
                :type: :ref:`string <data-type-string>`
                :required: true

                ..  versionchanged:: 15.0
                    :changelog: breaking-109783-1776735296

                    Before, a column without an identifier got a generated
                    one.

                Every column needs an identifier. If a column has none, the
                frontend throws an exception when it renders a page with
                this backend layout.

                The name of this content area in the frontend.
                :ref:`PAGEVIEW <cobj-pageview>` provides the area under this
                name, for example :fluid:`{content.main}`, see
                :confval:`content <pageview-data-content>`. The
                :ref:`page-content data processor <pagecontentfetchingprocessor>`
                uses it as the key for the content elements of the area.

                It is a more meaningful representation than just :confval:`colPos <mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout-rows-row-columns-col-colPos>`,
                such as "main", "sidebar" and "footerArea".

            ..  rubric:: slideMode

            ..  confval:: slideMode
                :name: mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout-rows-row-columns-col-slideMode
                :type: :ref:`string <data-type-string>`, "" (empty string), "slide", "collect", "collectReverse"

                Whether the content elements of this area are also taken
                from the parent pages.

                `""` (empty string, default)
                    Use only the content of the current page
                `slide`
                    If no content is found, check the parent pages for more content
                `collect`
                    Use all content from this page and the parent pages as one collection
                `collectReverse`
                    The same as "collect", but in the opposite order

            ..  rubric:: colspan

            ..  confval:: colspan
                :name: mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout-rows-row-columns-col-colspan
                :type: :ref:`integer <data-type-integer>`, 1 - :confval:`mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout.colCount`

                Can be used if the content element area should span multiple
                columns as in the "Jumbotron" example above.

            ..  rubric:: rowspan

            ..  confval:: rowspan
                :name: mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout-rows-row-columns-col-rowspan
                :type: :ref:`integer <data-type-integer>`, 1 - :confval:`mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout.rowCount`

                Can be used if the content element area spans multiple
                rows.

            ..  rubric:: allowedContentTypes

            ..  confval:: allowedContentTypes
                :name: mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout-rows-row-columns-col-allowedContentTypes
                :type: comma separated strings
                :added: 14.1 feature-108623-1768315053

                Allow only configured types of content elements (referencing
                `tt_content.CType` with names like "text", "textmedia",
                "felogin_pi1" and so on).

            ..  rubric:: disallowedContentTypes

            ..  confval:: disallowedContentTypes
                :name: mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout-rows-row-columns-col-disallowedContentTypes
                :type: comma separated strings
                :added: 14.1 feature-108623-1768315053

                Disallow configured types of content elements (referencing
                `tt_content.CType` with names like "text", "textmedia",
                "felogin_pi1" and so on).

..  _backend-layouts-data-processor:

Example: Use a backend layout in the page content data processor
================================================================

Define the backend layout via page TSconfig, like in the site below:

..  literalinclude:: _BackendLayout.tsconfig
    :caption: config/sites/my-site/page.tsconfig

Configure the output with TypoScript, using the :ref:`PAGEVIEW <t3tsref:cobj-pageview>`
content object and the `page-content data processor <https://docs.typo3.org/permalink/t3tsref:pagecontentfetchingprocessor>`_.

..  literalinclude:: _BackendLayout.typoscript
    :caption: config/sites/my-site/setup.typoscript

Use the column identifiers in a Fluid template:

..  literalinclude:: _Default.fluid.html
    :caption: EXT:my_sitepackage/Resources/Private/Templates/Pages/Default.fluid.html
