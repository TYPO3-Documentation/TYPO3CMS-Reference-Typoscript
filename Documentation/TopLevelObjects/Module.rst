..  include:: /Includes.rst.txt
..  index:: Top-level objects; module

..  _tlo-module:

======
module
======

..  confval:: module
    :name: module
    :type: :ref:`toplevel <top-level-objects>`

    Holds the configuration of the backend modules, for example in
    :typoscript:`module.tx_myextension`.

The backend module of an extension can be configured via TypoScript.
The configuration is done in
:typoscript:`module.tx_<lowercaseextensionname>_<lowercasepluginname>`.
:typoscript:`_<lowercasepluginname>` can be omitted then the setting is used
for all backend modules of that extension.

Even though we are in the backend context here we use TypoScript setup. The
settings should be done globally and not changed on a per-page basis.
Therefore they are usually done in the file
:ref:`EXT:my_extension/ext_typoscript_setup.typoscript <t3coreapi:ext_typoscript_setup_typoscript>`.

..  note::
    All Core extensions, and in general all extensions
    that switched to the :ref:`simplified backend templating <changelog:feature-96812>`
    no longer use the frontend TypoScript based override approach. This has been
    superseded by a general override strategy based on TSconfig:
    :ref:`templates <pagetemplates>`.

..  _module-options:

Options for simple backend modules
==================================

..  warning::
    It is strongly recommended not to use TypoScript in custom **backend modules**, for example
    :typoscript:`module.tx_myextension`. Use custom
    :ref:`Page TSconfig in namespace tx_* <page-tsconfig-extension-namespace>`
    instead.

The configuring backend modules via frontend TypoScript
is flawed by design: It on one hand forces backend modules to parse the full frontend
TypoScript, which is a general performance penalty in the backend - the backend then
scales with the amount of frontend TypoScript. Also, the implementation is based on
the Extbase ConfigurationManager, which leads to the situation that casual non-Extbase
backend modules have an indirect dependency to lots of Extbase code.

In simple backend modules extension authors can decide how to use this
namespace. By convention settings should go in the subsection
:typoscript:`settings`.

..  literalinclude:: _codesnippets/_options.typoscript
    :caption: EXT:my_extension/ext_typoscript_setup.typoscript

..  _tlo-module-options-extbase:

Options for Extbase backend modules
===================================

Most configuration options that can be done for :ref:`Extbase <t3coreapi:extbase>` frontend plugins
can also be done for Extbase backend modules:

..  contents::
    :local:

..  index:: module; view.templateRootPaths
..  _tlo-module-properties-templaterootpaths:

view.templateRootPaths
----------------------

..  confval:: view.templateRootPaths.[array]
    :name: module-view-templateRootPaths
    :type: :ref:`file path <data-type-path>` with :ref:`stdWrap <stdwrap>`

    ..  note::
        All Core extensions, and in general all extensions
        that switch to the :ref:`simplified backend templating <changelog:feature-96812>`
        no longer use the frontend TypoScript based override approach. This has been
        superseded by a general override strategy based on TSconfig:
        :ref:`templates <pagetemplates>`.

    Used to define several paths for templates, which are executed in reverse
    order (the paths are searched from bottom to top). The first folder where
    the desired layout is found is immediately used. If the array keys are numeric, they
    are first sorted and then executed in reverse order.

..  _tlo-module-properties-templaterootpaths-example:

Example: Set the template root paths
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_templaterootpaths.typoscript
    :caption: EXT:my_extension/ext_typoscript_setup.typoscript

..  index:: module; view.partialRootPaths
..  _tlo-module-properties-partialrootpaths:

view.partialRootPaths
----------------------

..  confval:: view.partialRootPaths.[array]
    :name: module-view-partialRootPaths
    :type: :ref:`file path <data-type-path>` with :ref:`stdWrap <stdwrap>`

    ..  note::
        All Core extensions, and in general all extensions
        that switch to the :ref:`simplified backend templating <changelog:feature-96812>`
        no longer use the frontend TypoScript based override approach. This has been
        superseded by a general override strategy based on TSconfig:
        :ref:`templates <pagetemplates>`.

    Used to define several paths for partials, which will be executed in reverse
    order. The first folder where the desired partial is found, is used. The
    keys of the array define the order.


..  _tlo-module-properties-partial-root-paths-example-set:

Example: Set the partial root paths
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  literalinclude:: _codesnippets/_set.typoscript
    :caption: EXT:my_extension/ext_typoscript_setup.typoscript


..  index:: module; settings
..  _tlo-module-properties-settings:

settings
--------

..  confval:: settings
    :name: module-settings
    :type: array<string, mixed>

Here resides all of the settings. These settings are
available in the controller of the backend module as the array variable
:php:`$this->settings`.

..  _tlo-module-properties-settings-example-limit-pagination:

Example: Limit pagination in the backend
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Show 25 news records in the backend module of the news extension:

..  code-block:: typoscript
    :caption: EXT:my_extension/ext_typoscript_setup.typoscript

    module.tx_news {
       settings.list.paginate.itemsPerPage = 25
    }

..  _tlo-module-properties-settings-example-register-yaml:

Example: Register YAML file
~~~~~~~~~~~~~~~~~~~~~~~~~~~

Register your :doc:`Form Framework <typo3/cms-form:Index>` configuration for
the backend via TypoScript.

..  literalinclude:: _codesnippets/_yaml.typoscript
    :caption: EXT:my_extension/ext_typoscript_setup.typoscript
