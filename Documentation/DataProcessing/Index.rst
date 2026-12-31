..  include:: /Includes.rst.txt

..  _cobj-fluidtemplate-properties-dataprocessing:
..  _dataprocessing:

===============
Data processors
===============

:ref:`dataProcessing <fluidtemplate-dataprocessing>` is a property of
:ref:`FLUIDTEMPLATE <cobj-fluidtemplate>` and :ref:`PAGEVIEW <cobj-pageview>`.

The property adds one or multiple processors to manipulate the :php:`$data`
variable of the currently rendered content object, like tt_content or page.
Each data processor is set by its identifier, for example `menu`, or by its
full class name. Set its options directly below its key, for example
:typoscript:`dataProcessing.10.as = mainMenu`.

There are several data processors available to allow flexible processing,
for example for comma-separated values, related files or related records.

..  toctree::
    :titlesonly:

    CommaSeparatedValueProcessor
    DatabaseQueryProcessor
    FilesProcessor
    FlexFormProcessor
    GalleryProcessor
    LanguageMenuProcessor
    MenuProcessor/Index
    PageContentFetchingProcessor
    RecordTransformationProcessor
    SiteProcessor
    SiteLanguageProcessor
    SplitProcessor
    CustomDataProcessors

..  _dataprocessing-about-examples:

About the examples
==================

All examples listed here can be found in the TYPO3 Documentation Team
extension `examples <https://extensions.typo3.org/extension/examples/>`__.

Once the extension t3docs/examples is installed the examples are available
as content elements:

..  figure:: /Images/ManualScreenshots/DataProcessors.png
    :class: with-shadow

All examples listing here depend on
:ref:`Create a custom content element type <t3coreapi:adding-your-own-content-elements>`.  Data processors can
also be used in rendering page templates. In this case TypoScript context
would be the page record and all fields of the :typoscript:`pages` table
are available.

All examples base on :typoscript:`lib.contentElement`, which is provided by
the system extension :doc:`fluid_styled_content <typo3/cms-fluid-styled-content:Index>`.

In this system extension it is defined as follows:

..  literalinclude:: _about.typoscript
    :caption: EXT:my_sitepackage/Configuration/TypoScript/setup.typoscript

The extension `examples` also sets the paths to the additional templates:

..  literalinclude:: /CodeSnippets/DataProcessing/DataProcessingTemplates.typoscript
    :caption: EXT:examples/Configuration/TypoScript/DataProcessors/General.typoscript
