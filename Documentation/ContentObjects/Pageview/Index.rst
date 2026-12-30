..  include:: /Includes.rst.txt
..  index:: Content objects; PAGEVIEW
..  _cobj-pageview:

========
PAGEVIEW
========

..  confval:: PAGEVIEW
    :name: cobj-pageview
    :type: :ref:`cObject <data-type-cobject>`

    Renders a page with a Fluid template, which it finds by naming
    conventions from the backend layout of the page.

This content object has very specific conventions and
defaults, that requires (and allows) less configuration as compared to using
`FLUIDTEMPLATE <https://docs.typo3.org/permalink/t3tsref:cobj-template>`_.

The benefit is that following these conventions means less boilerplate code
to maintain.

If you follow these conventions, a few directories and files must follow the
structure outlined below.

..  tip::
    Chapters `The TYPO3 Fluid version <https://docs.typo3.org/permalink/t3sitepackage:minimal-extension-fluid>`_
    and `Display the content elements on your page <https://docs.typo3.org/permalink/t3sitepackage:content-mapping>`_
    of the Site Package Tutorial give practical examples on how to use
    the `PAGEVIEW` object.

..  contents:: Table of contents
    :local:
    :depth: 2

..  _cobj-pageview-properties-example:

Example: Display a page with Fluid templates
============================================

..  literalinclude:: _includes/_pageWithFluid.typoscript
    :language: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

..  _cobj-pageview-template-naming:

Template naming and locations
=============================

To ensure proper rendering, the following requirements and
fallback mechanisms apply:

..  _cobj-pageview-template-naming-path:

Target path structure
---------------------

*   The target directory **must contain a folder named :directory:`Pages/`**.
*   This folder must contain Fluid templates in :file`*.html` format.

..  _cobj-pageview-template-naming-conventions:

Template naming convention
--------------------------

*   The Fluid template file **must** match the name of the selected backend layout
    of your current page.
*   The first letter of the Fluid template file must be **uppercase**.

..  _cobj-pageview-template-naming-fallback:

Fallback behavior when no backend layout is defined
----------------------------------------------------

*   If the page record does not specify a backend layout, TYPO3 tries to detect
    next-level backend layouts by traversing up the page rootline.
*   If still no backend layout could be found, TYPO3 falls back to `Default.html`.
*   If you explicitly set the backend layout to `none`, a Fluid template
    with name :file:`None.html` will be used.

..  _cobj-pageview-data:

Default variables in Fluid templates
====================================

The following variables are available by default in the Fluid template.

Additional variables can be defined with property
:confval:`variables <pageview-variables>`.

..  confval-menu::
    :name: pageview-default-variable
    :caption: Default variables
    :display: table
    :type:

    ..  rubric:: content

    ..  confval:: content
        :name: pageview-data-content
        :type: :php:`\TYPO3\CMS\Core\Page\ContentAreaCollection`
        :Example: :ref:`Example: Render the content elements of a column <cobj-pageview-data-content-example>`

        ..  versionadded:: 14.2
            :changelog: feature-104974-1726401724

        The content areas of the current
        :ref:`backend layout <t3coreapi:be-layout>`, each with its content
        elements. The variable name can be changed with
        :confval:`contentAs <pageview-contentAs>`.

        A content area is addressed by the
        :confval:`identifier <mod-web-layout-BackendLayouts-backendLayout-title-config-backend_layout-rows-row-columns-col-identifier>`
        of its column, for example :fluid:`{content.main}`, and provides:

        *   `identifier`, `name`, `colPos`, and `slideMode` as defined in the
            backend layout
        *   `allowedContentTypes` and `disallowedContentTypes`
        *   `configuration`, the complete configuration of the column
        *   `records`, the content elements as
            :ref:`Record objects <t3coreapi:record_objects>`

        The content elements of an area are only loaded when the area is
        accessed.

    ..  rubric:: language

    ..  confval:: language
        :name: pageview-data-language
        :type: :php:`\TYPO3\CMS\Core\Site\Entity\SiteLanguage`
        :Example: :ref:`Example: Display the site title in the current language <cobj-pageview-data-language-example>`

        The current :php-short:`\TYPO3\CMS\Core\Site\Entity\SiteLanguage`
        object, see also
        :ref:`the SiteLanguage object <t3coreapi:sitehandling-sitelanguage-object>`.

    ..  rubric:: page

    ..  confval:: page
        :name: pageview-data-page
        :type: :php:`TYPO3\CMS\Frontend\Page\PageInformation`
        :changed: 15.0 feature-108866-1793383685
        :Example: :ref:`Example: Display the title and abstract of the current page <cobj-pageview-data-page-example>`

        The current `PageInformation` as object. See also
        :ref:`Frontend page information <t3coreapi:typo3-request-attribute-frontend-page-information>`.

        :fluid:`{page.pageRecord}` holds the page row as array.
        :fluid:`{page.record}` holds the page as record object, with
        relations such as :sql:`media` resolved to file references. System
        fields such as :sql:`crdate` are in
        :fluid:`{page.record.systemProperties}`, for example
        :fluid:`{page.record.systemProperties.createdAt}`.

    ..  rubric:: settings

    ..  confval:: settings
        :name: pageview-data-settings
        :type: array
        :Example: :ref:`Example: Use TypoScript constant in a Fluid template <cobj-pageview-data-settings-example>`

        The variable :fluid:`{settings}` contains all TypoScript
        :ref:`constants <typoscript-syntax-constants>` that are set on the current
        page. Settings from the site can be accessed via the :confval:`pageview-data-site` with
        :fluid:`{site.settings}`

    ..  rubric:: site

    ..  confval:: site
        :name: pageview-data-site
        :type: :php:`\TYPO3\CMS\Core\Site\Entity\Site`
        :Example: :ref:`Example: Link to the root page of the current site <cobj-pageview-data-site-example>`

        The current :php-short:`\TYPO3\CMS\Core\Site\Entity\Site` object. See
        also :ref:`the Site object <t3coreapi:sitehandling-site-object>`.

..  _cobj-pageview-data-example:

Examples for using default variables
------------------------------------

..  _cobj-pageview-data-language-example:

Example: Display the site title in the current language
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _includes/_DisplaySiteTitle.fluid.html
    :language: html
    :caption: EXT:my_sitepackage/Resources/Private/PageView/Pages/Default.fluid.html

..  _cobj-pageview-data-page-example:

Example: Display the title and abstract of the current page
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _includes/_DisplayPageInfo.fluid.html
    :language: html
    :caption: EXT:my_sitepackage/Resources/Private/PageView/Pages/Default.fluid.html

..  _cobj-pageview-data-page-record-example:

Example: Display the images of the current page
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _includes/_DisplayPageRecord.fluid.html
    :language: html
    :caption: EXT:my_sitepackage/Resources/Private/PageView/Pages/Default.fluid.html

..  _cobj-pageview-data-settings-example:

Example: Use TypoScript constant in a Fluid template
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Let us assume, the current page loads the following TypoScript constants:

..  literalinclude:: _includes/_constants.typoscript
    :language: html
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/constants.typoscript

..  literalinclude:: _includes/_PageWithConstant.fluid.html
    :language: html
    :caption: EXT:my_sitepackage/Resources/Private/PageView/Pages/Default.fluid.html

..  _cobj-pageview-data-site-example:

Example: Link to the root page of the current site
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _includes/_LinkToRootPage.fluid.html
    :language: html
    :caption: EXT:my_sitepackage/Resources/Private/PageView/Pages/Default.fluid.html

..  _cobj-pageview-data-content-example:

Example: Render the content elements of a column
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The backend layout of the page has a column with the identifier `main`. The
`f:render.contentArea <https://docs.typo3.org/permalink/t3viewhelper:typo3-fluid-render-contentarea>`_
ViewHelper renders all its content elements:

..  literalinclude:: _includes/_RenderContentArea.fluid.html
    :caption: EXT:my_sitepackage/Resources/Private/PageView/Pages/Default.fluid.html

..  _cobj-pageview-properties:

Properties
==========

..  confval-menu::
    :name: pageview-properties
    :caption: PAGEVIEW properties
    :display: table
    :type:

    ..  rubric:: cache

    ..  confval:: cache
        :name: pageview-cache
        :type: :ref:`cache <cache>`

        See :ref:`cache function description <cache>` for details.

    ..  rubric:: contentAs

    ..  confval:: contentAs
        :name: pageview-contentAs
        :type: :ref:`string <data-type-string>`
        :default: content

        ..  versionadded:: 14.2
            :changelog: feature-104974-1726401724

        Name of the variable that holds the
        :confval:`content areas <pageview-data-content>` of the page.

        If :confval:`variables <pageview-variables>` defines a variable
        `content`, set :typoscript:`contentAs` to another name, otherwise the
        rendering fails with an exception. A variable with the name set here is
        replaced by the content areas.

        Data processors run after the content areas have been added. A
        processor that writes to the same variable name replaces them, for
        example the :ref:`page-content data processor <pagecontentfetchingprocessor>`
        with its default :confval:`as <PageContentFetchingProcessor-as>`.

    ..  rubric:: dataProcessing.[key]

    ..  confval:: dataProcessing.[key]
        :name: pageview-dataProcessing
        :type: :ref:`Data processor <dataprocessing>`
        :Example: :ref:`Example: Display a main menu and a breadcrumb on the page <cobj-pageview-dataprocessing-example>`

        Add one or multiple :ref:`data processors <dataprocessing>`. Set the
        options of a data processor directly below its key, for example
        :typoscript:`dataProcessing.10.as = mainMenu`.

        The content elements of the page need no data processor: they are
        available in the variable :confval:`content <pageview-data-content>`.

    ..  rubric:: paths.[priority]

    ..  confval:: paths.[priority]
        :name: pageview-paths
        :type: :ref:`path <data-type-path>` with :ref:`stdWrap <stdwrap>`
        :Example: :ref:`Example: Define a path that contains all templates <cobj-pageview-paths-example>`, :ref:`Example: Define fallbacks for a template paths <cobj-pageview-paths-example-extended>`

        Sets an array of paths for the Fluid templates, usually
        :file:`EXT:my_extension/Resources/Private/PageView/` or a
        path like :file:`EXT:my_extension/Resources/Private/PageView/MyPage`.

        The templates are expected in a subfolder :path:`Pages`.

        Fluid partials are looked up in a sub-directory called :path:`Partials`,
        layouts in :path:`Layouts`.

        The name of the used page layout (:ref:`Backend layout <t3coreapi:be-layout>`)
        is resolved automatically.

        The paths are evaluated from highest to lowest priority.

    ..  rubric:: variables.[variable_name]

    ..  confval:: variables.[variable_name]
        :name: pageview-variables
        :type: :ref:`Content Object <cobject>`
        :Example: :ref:`Example: Make additional variables available in the Fluid template <cobj-pageview-variables-example>`

        Sets variables that should be available in Fluid.

..  _cobj-pageview-examples:

Examples
========

..  _cobj-pageview-dataprocessing-example:

Example: Display a main menu and a breadcrumb on the page
---------------------------------------------------------

..  literalinclude:: _includes/_pageWithBreadcrumb.typoscript
    :language: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

The page template could look like this:

..  literalinclude:: _includes/_PageWithBreadcrumb.fluid.html
    :language: html
    :caption: EXT:my_sitepackage/Resources/Private/PageView/Pages/Default.fluid.html


With the following partials:

..  literalinclude:: _includes/_PartialBreadCrumb.fluid.html
    :language: html
    :caption: EXT:my_sitepackage/Resources/Private/PageView/Partials/Navigation/Breadcrumb.fluid.html

And

..  literalinclude:: _includes/_PartialMainNavigation.fluid.html
    :language: html
    :caption: EXT:my_sitepackage/Resources/Private/PageView/Partials/Navigation/MainNavigation.fluid.html

..  _cobj-pageview-paths-example:

Example: Define a path that contains all templates
--------------------------------------------------

This is a basic definition of a :fluid:`PAGEVIEW` object with only one path to the
templates:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    page = PAGE
    page.10 = PAGEVIEW
    page.10.paths.100 = EXT:my_sitepackage/Resources/Private/PageView/

The content of the folder could look like this:

..  directory-tree::
    :level: 2

    *   EXT:my_sitepackage/Resources/Private/PageView/

        *   Layouts

            *   Default.html
            *   WithoutHeader.html

        *   Pages

            *   Default.html
            *   StartPage.html
            *   TwoColumns.html
            *   With_sidebar.html

        *   Partials

            *   Footer.html
            *   Sidebar.html
            *   Menu.html

..  note::
    If the name of the backend layout starts with a lowercase letter,
    the first letter of the template name is transformed into upper case.

    However the template name is not necessarily transferred into CamelCase.

So for backend layout named "with_sidebar", the template file is
then resolved to
:file:`EXT:my_sitepackage/Resources/Private/PageView/Pages/With_sidebar.fluid.html`.

If the backend layout is named "TwoColumns" it is resovled to
:file:`EXT:my_sitepackage/Resources/Private/PageView/Pages/TwoColumns.fluid.html`.

For all these templates
:doc:`partial  <t3viewhelper:Global/Render#viewhelper-argument-typo3-cms-fluid-viewhelpers-renderviewhelper-partial>`
are expected in folder
:path:`EXT:my_sitepackage/Resources/Private/PageView/Partials` and
:ref:`layouts <t3viewhelper:typo3fluid-fluid-layout>` in
:path:`EXT:my_sitepackage/Resources/Private/PageView/Layouts`.

..  _cobj-pageview-paths-example-extended:

Example: Define fallbacks for a template paths
----------------------------------------------

You can use the directories defined in :confval:`pageview-paths` to
define fallback directories for the templates:

..  literalinclude:: _extended.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

The template for a page with a certain backend layout is first searched in
:path:`EXT:my_special_sitepackage/Resources/Private/PageView/Pages/` then in
:path:`EXT:my_general_sitepackage/Resources/Private/PageView/Pages/` and last
in :path:`EXT:my_basic_sitepackage/Resources/Private/PageView/Pages/`.

..  _cobj-pageview-variables-example:

Example: Make additional variables available in the Fluid template
------------------------------------------------------------------

..  literalinclude:: _includes/_pageWithVariables.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

The following variables are now available in the Fluid template:

..  literalinclude:: _includes/_PageWithVariables.fluid.html
    :caption: EXT:my_sitepackage/Resources/Private/PageView/Pages/Default.fluid.html
