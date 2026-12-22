..  include:: /Includes.rst.txt
..  index::
    RTE
    Rich text editor
    see: Rich text editor; RTE
..  _pagetsrte:

===
RTE
===

The `RTE` prefix key is used for configuration of the Rich Text Editor.
Please refer to the :ref:`RTE chapter <t3coreapi:rte>` in Core API document
for more general information on RTE configuration and data processing.

The order in which the configuration for the RTE is loaded is (the first one which
is set will be used, see :ref:`example <pagetsrteoverridepreset>` below):

1.  preset defined for a specific field via page TSconfig
2.  :ref:`richtextConfiguration <t3tca:columns-text-properties-richtextConfiguration>`
    defined for a specific field via TCA
3.  general preset defined via page TSconfig (:typoscript:`RTE.default.preset`)
4.  default (the preset "default", e.g. as defined by EXT:rte_ckeditor or overridden
    in :file:`ext_localconf.php`)

The full property path building is a bit more complex than for other
property segments. The goal is that global options can be set that can
also be overridden in more specific situations:

Configure all RTE for all tables, fields and types:
    `RTE.default`

Configure RTE for a specific field in a table
    `RTE.config.[tableName].[fieldName]`

Configure RTE for a specific field in a table for a specific :ref:`record type <t3tca:types>`
    `RTE.config.[tableName].[fieldName].types.[type]`

Configuring RTE via page TSconfig is general and not specific to a
particular rich-text editor. However, TYPO3 comes with EXT:rte_ckeditor, so this one
will usually be used. This page covers only the general configuration, for
more information about configuring EXT:rte_ckeditor, see the
:ref:`rte_ckeditor configuration <ext_rte_ckeditor:configuration>`.

..  contents::
    :local:

..  _pagetsrte-examples:

Examples
========

..  _pagetsrte-example-disable:

Example: Disable RTE
--------------------

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    # Disable all RTEs
    RTE.default.disabled = 1

..  literalinclude:: _codesnippets/_disable2.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  literalinclude:: _codesnippets/_disable.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  _pagetsrteoverridepreset:

Example: Override preset
------------------------

Refer to the description of the order above for details of which setting has priority over which.

Summary:

*   Setting the preset via page TSconfig *for a specific field* overrides all,
    else
*   TCA richtextConfiguration (for a specific field) overrides the page TSconfig
    default preset (:typoscript:`RTE.default.preset`)

..  literalinclude:: _codesnippets/_pageTsRteOverridePreset.typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  _pagetsrte-properties:

Properties
==========

..  contents::
    :depth: 2
    :local:

..  versionchanged:: 12.0
    :changelog: breaking-96874-1664488429

    The page TSconfig option :typoscript:`RTE.config.contentsLanguageDirection`
    has no effect anymore. TYPO3 v12 ships CKEditor 5. CKEditor 5 has no
    `contentsLangDirection` option, and the last Core code setting it was
    removed with issue `#99916 <https://forge.typo3.org/issues/99916>`_. The
    text direction now follows the content language of the edited record and is
    determined automatically.

..  index:: RTE; disable

..  _page-ts-rte-properties-disabled:

disabled
--------

..  confval:: disabled
    :name: rte-disabled
    :type: :ref:`boolean <data-type-boolean>`

    If set, the editor is disabled. This option is evaluated in :php:`\TYPO3\CMS\Backend\Form\FormEngine`
    where it determines whether the RTE is rendered or not. Note that a backend user can also ultimately
    disable RTE's in his user settings.

..  index::
    RTE; Configuration
    RTE; config


..  _page-ts-rte-properties-buttons:

buttons
-------

..  _buttons-link-options-removeitems:

buttons.link.options.removeItems
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: buttons.link.options.removeItems
    :name: rte-buttons-link-options-removeItems
    :type: list of strings

    List of tab items to remove from the dialog of the link button.
    Possible tab items are: page, file, url, email, folder, telephone.

    Note: More tabs may be provided by extensions.

..  _buttons-link-targetselector-disabled:

buttons.link.targetSelector.disabled
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: buttons.link.targetSelector.disabled
    :name: rte-buttons-link-targetselector-disabled
    :type: :ref:`boolean <data-type-boolean>`
    :default: 0

    If set, the selection of link target is removed from the link
    insertion/update dialog.

..  _buttons-link-pageidselector-enabled:

buttons.link.pageIdSelector.enabled
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: buttons.link.pageIdSelector.enabled
    :name: rte-buttons-link-pageidselector-enabled
    :type: :ref:`boolean <data-type-boolean>`
    :default: 0

    If set, the specification of a page id, without using the page tree,
    is enabled in the link insertion/update dialog.

    Note: This feature is intended for authors who have to deal with a
    very large page tree. Note that the feature is disabled by default.

..  _buttons-link-queryparametersselector-enabled:

buttons.link.queryParametersSelector.enabled
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: buttons.link.queryParametersSelector.enabled
    :name: rte-buttons-link-queryparametersselector-enabled
    :type: :ref:`boolean <data-type-boolean>`
    :default: 0

    If set, an additional field is enabbled in the link insertion/update
    dialogue allowing authors to specify query parameters to be added on
    the link

..  _buttons-link-relattribute-enabled:

buttons.link.relAttribute.enabled
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: buttons.link.relAttribute.enabled
    :name: rte-buttons-link-relattribute-enabled
    :type: :ref:`boolean <data-type-boolean>`
    :default: 0

    If set, an additional field is enabled in the link insertion/update
    dialogue allowing authors to specify a rel attribute to be added to
    the link.

..  _buttons-link-properties-class-allowedclasses:

buttons.link.properties.class.allowedClasses
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: buttons.link.properties.class.allowedClasses
    :name: rte-buttons-link-properties-class-allowedclasses
    :type: list of id-strings

    Classes available in the Insert/Modify link dialogue.

..  _buttons-link-properties-class-required:

buttons.link.properties.class.required
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: buttons.link.properties.class.required
    :name: rte-buttons-link-properties-class-required
    :type: :ref:`boolean <data-type-boolean>`

    If set, a class must be selected for any link. Therefore, the empty
    option is removed from the class selector.

..  _buttons-link-type-properties-class-required:

buttons.link.[ *type* ].properties.class.required
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: buttons.link.[type].properties.class.required
    :name: rte-buttons-link-type-properties-class-required
    :type: :ref:`boolean <data-type-boolean>`

    If set, a class must be selected for any link of the given type.
    Therefore, the empty option is removed from the class selector.
    Possible types are: page, file, url, email, folder, telephone.

..  _buttons-link-properties-target-default:

buttons.link.properties.target.default
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: buttons.link.properties.target.default
    :name: rte-buttons-link-properties-target-default
    :type: :ref:`string <data-type-string>`

    This sets the default target for new links in the RTE.


..  _buttons-link-type-properties-target-default:

buttons.link.[ *type* ].properties.target.default
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: buttons.link.[type].properties.target.default
    :name: rte-buttons-link-type-properties-target-default
    :type: :ref:`string <data-type-string>`

    Specifies a default target for links of the given type.
    Possible types are: page, file, url, mail, spec. More types may be
    provided by extensions.

..  index::
    RTE; Editor configuration
..  _page-ts-rte-properties-editor:

editor
------

..  confval:: editor
    :name: rte-editor
    :type: array

    Changes or adds values of the `editor` section of the
    `preset <https://docs.typo3.org/permalink/t3tsref:pagetsrteoverridepreset>`_
    in use. TYPO3 hands `editor.config` to CKEditor as it is. The options
    there belong to CKEditor: look them up in the
    `CKEditor configuration reference <https://docs.typo3.org/permalink/typo3/cms-rte-ckeditor:config-ref-yaml>`_
    and in the documentation of CKEditor.

    Keep the configuration of the editor in a preset where you can. Use page
    TSconfig to select another preset, and to change single values only.

    TYPO3 merges page TSconfig into the preset key by key:

    *   A value replaces the value with the same key in the preset.
    *   A key that the preset does not have is added.
    *   In a list of the preset, a key replaces the entry at the same position.
        Use a higher key to add an entry.

    Page TSconfig cannot remove a value of the preset. Every value arrives
    in CKEditor as a string, so a boolean cannot be switched off: `0` arrives
    as the string `"0"`, which is not `false`. For both, use a preset of your
    own.

    `RTE.config.[tableName].[fieldName]` replaces the values of
    `RTE.default`, and `RTE.config.[tableName].[fieldName].types.[type]`
    replaces both.

    The default preset loads one stylesheet into the editor, as the first
    entry of `editor.config.contentsCss`. The key `10` adds a second one:

    ..  literalinclude:: _codesnippets/_rteEditorContentsCss.tsconfig
        :caption: EXT:my_sitepackage/Configuration/page.tsconfig

..  index::
    RTE; Server processing
    RTE; proc
..  _rte-config-proc:

proc
----

The `proc` section allows customization of the server processing of the content, see
the :ref:`transformation section <t3coreapi:transformations-tsconfig>` of the RTE chapter in
the core API document for more general information on server processing.

The `proc` properties are in :php:`\TYPO3\CMS\Core\Html\RteHtmlParser` and
are universal for all RTEs. The main objective of these options is to allow for minor
configuration of the transformations. For instance you may disable the mapping between
`<b>-<strong>` and `<i>-<em>` tags which is done by the `ts_transform` transformation.

Notice how many properties relate to specific transformations only! Also notice that the meta-transformations
`ts_css` imply other transformations.

This means that options limited to `ts_transform` will also work for `ts_css`.


..  index::
    RTE; Attributes of p tags
..  _rte-proc-allowattributes:

allowAttributes
~~~~~~~~~~~~~~~

..  confval:: proc.allowAttributes
    :name: rte-proc-allowAttributes
    :type: :ref:`string <data-type-string>` with comma separated values, or array
    :default: `class, id, title, dir, lang, xml:lang, itemscope, itemtype, itemprop`

    Applies for `css_transform` only.

    Direction: From RTE to database, saving a record.

    Attributes that a `<p>` tag keeps when the content is stored in the
    database. TYPO3 removes all other attributes of `<p>` tags. The CKEditor
    preset sets the default as a list in
    :file:`EXT:rte_ckeditor/Configuration/RTE/Processing.yaml`.

    To replace the default, set the option as a string with comma-separated
    values in the `processing` section of your own
    `RTE preset <https://docs.typo3.org/permalink/typo3/cms-rte-ckeditor:config-concepts-configuration-overview>`_.
    A list in your preset does not replace the default. TYPO3 adds it to the
    list of the imported preset.

    ..  literalinclude:: _codesnippets/_rteProcAllowAttributes.yaml
        :caption: EXT:my_sitepackage/Configuration/RTE/MyPreset.yaml

    Page TSconfig cannot replace the default of the CKEditor preset. A
    comma-separated list in page TSconfig has no effect. An array replaces
    only the entries at the same positions, and the other entries in the
    default stay. To restrict the attributes of `<p>` tags in page TSconfig,
    set `allowedAttribs <https://docs.typo3.org/permalink/t3tsref:confval-htmlparser-tags-allowedattribs>`_
    for the tag `p` in `proc.HTMLparser_db`:

    ..  literalinclude:: _codesnippets/_rteProcHtmlParserDbAllowedAttribs.tsconfig
        :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    An attribute of a `<p>` tag is only kept if both options allow it.

    The classes of an allowed `class` attribute are filtered further by
    `proc.allowedClasses <https://docs.typo3.org/permalink/t3tsref:confval-rte-proc-allowedclasses>`_.

    ..  versionchanged:: 14.3.8
        A string with comma-separated values takes effect as well. Before,
        only a list took effect.

..  index::
    RTE; Classes allowed
..  _rte-proc-allowedclasses:

allowedClasses
~~~~~~~~~~~~~~

..  confval:: proc.allowedClasses
    :name: rte-proc-allowedClasses
    :type: :ref:`string <data-type-string>` with comma separated values

    Applies for `ts_transform` and `css_transform` only.

    Direction: From RTE to database, saving a record.

    Allowed general class names when content is stored in database. Could be a list matching the
    number of defined classes you have. Class names are case insensitive.

    This might be a really good idea to do, because when pasting in content from MS word for
    instance there are a lot of `<SPAN>` and `<P>` tags which may have class names in. So by
    setting a list of allowed classes, such foreign class names are removed.

    If a class name is not found in this list, the default is to remove the class.

..  index::
    RTE; HTML tags allowed
    RTE; Tags allowed
..  _rte-proc-allowtags:

allowTags
~~~~~~~~~

..  confval:: proc.allowTags
    :name: rte-proc-allowTags
    :type: :ref:`string <data-type-string>` with comma separated values

    Applies for `ts_transform` and `css_transform` only.

    Tags to allow. Notice, this list is  *added* to the default list,
    which you see here:

    b,i,u,a,img,br,div,center,pre,figure,figcaption,font,hr,sub,sup,p,strong,em,li,ul,ol,blockquote,strike,span,abbr,acronym,dfn

..  index::
    RTE; Tags outside paragraphs
..  _rte-proc-allowtagsoutside:

allowTagsOutside
~~~~~~~~~~~~~~~~

..  confval:: proc.allowTagsOutside
    :name: rte-proc-allowTagsOutside
    :type: :ref:`string <data-type-string>` with comma separated values
    :default: `address, article, aside, blockquote, footer, header, hr, nav, section, div`

    Applies for `ts_transform` and `css_transform` only.

    Enter tags which are allowed outside of `<P>` and `<DIV>` sections when converted back to database.


..  _rte-proc-allow-tags-outside-example-allow-hr:

Example: Allow only hr tags outside of p and div
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/page.tsconfig

    # Allow only hr tags outside of p and div
    RTE.default.proc.allowTagsOutside = hr

..  index::
    RTE; block elements
..  _rte-proc-blockelementlist:

blockElementList
~~~~~~~~~~~~~~~~

..  confval:: proc.blockElementList
    :name: rte-proc-blockElementList
    :type: :ref:`string <data-type-string>` with comma separated values

    Comma-separated list of uppercase tags (e.g. `P,HR`) that overrides the list of HTML
    elements that will be treated as block elements by the RTE transformations.

..  index::
    RTE; tags denyed
..  _rte-proc-denytags:

denyTags
~~~~~~~~

..  confval:: proc.denyTags
    :name: rte-proc-denyTags
    :type: :ref:`string <data-type-string>` with comma separated values

    Applies for `ts_transform` and `css_transform` only.

    Tags from above list to disallow.

..  index::
    RTE; HTMLparser DB entry
..  _rte-proc-entryhtmlparser-db:

entryHTMLparser_db
~~~~~~~~~~~~~~~~~~

..  confval:: proc.entryHTMLparser_db
    :name: rte-proc-entryHTMLparser_db
    :type: :ref:`boolean <data-type-boolean>` / :ref:`HTMLparser <t3tsref:htmlparser>`

    Applies to all kinds of processing.

    Allows to enable / disable the :ref:`HTMLparser <t3tsref:htmlparser>` *before* the
    content is processed with the predefined processors (e.g. ts_images or ts_transform).

..  index::
    RTE; HTMLparser RTE entry
..  _rte-proc-entryhtmlparser-rte:

entryHTMLparser_rte
~~~~~~~~~~~~~~~~~~~

..  confval:: proc.entryHTMLparser_rte
    :name: rte-proc-entryHTMLparser_rte
    :type: :ref:`boolean <data-type-boolean>` / :ref:`HTMLparser <t3tsref:htmlparser>`

    Applies to all kinds of processing.

    Allows to enable / disable the :ref:`HTMLparser <t3tsref:htmlparser>` *before* the
    content is processed with the predefined processors (e.g. ts_images or ts_transform).

..  index::
    RTE; HTMLparser DB exit
..  _rte-proc-exithtmlparser-db:

exitHTMLparser_db
~~~~~~~~~~~~~~~~~

..  confval:: proc.exitHTMLparser_db
    :name: rte-proc-exitHTMLparser_db
    :type: :ref:`boolean <data-type-boolean>` / :ref:`HTMLparser <t3tsref:htmlparser>`

    Applies to all kinds of processing.

    Allows to enable / disable the :ref:`HTMLparser <t3tsref:htmlparser>` *after* the
    content is processed with the predefined processors (e.g. ts_images or ts_transform).

..  index::
    RTE; HTMLparser RTE exit
..  _rte-proc-exithtmlparser-rte:

exitHTMLparser_rte
~~~~~~~~~~~~~~~~~~

..  confval:: proc.exitHTMLparser_rte
    :name: rte-proc-exitHTMLparser_rte
    :type: :ref:`boolean <data-type-boolean>` / :ref:`HTMLparser <t3tsref:htmlparser>`

    Applies to all kinds of processing.

    Allows to enable / disable the :ref:`HTMLparser <t3tsref:htmlparser>` *after* the
    content is processed with the predefined processors (e.g. ts_images or ts_transform).


..  index::
    RTE; HTMLparser DB
..  _pagetsrteprochtmlparserdb:

HTMLparser_db
~~~~~~~~~~~~~

..  confval:: proc.HTMLparser_db
    :name: rte-proc-HTMLparser_db
    :type: :ref:`HTMLparser <t3tsref:htmlparser>`

    Applies for `ts_transform` and `css_transform` only.

    These are additional options to the HTML parser calls which strips of tags when the content is prepared
    *from the RTE to the database*, saving a record. It is possible to configure additional rules like which other
    tags to preserve, which attributes to preserve, which values are allowed as attributes of a certain tag etc.

    For the detailed list of properties, see the :ref:`section of the TypoScript reference <t3tsref:htmlparser>`.

    ..  note::

        This configuration is similar in frontend TypoScript and Page TSconfig.
        This is why single properties can be looked up in the TypoScript reference.

        Also note the :ref:`HTMLparser <t3tsref:htmlparser>` options `keepNonMatchedTags`
        and `htmlSpecialChars` are *not* observed. They are preset internally.

..  _pagetsrteprochtmlparserdb-sanitization:

Sanitization
^^^^^^^^^^^^

An HTML sanitizer is available to sanitize and remove XSS from markup. It
strips tags, attributes and values that are not explicitly allowed.

Sanitization for persisting data is disabled by default and can be enabled
globally by using the corresponding feature flag in the :ref:`configuration
files <t3coreapi:configuration-files>`
:file:`config/system/settings.php` or
:file:`config/system/additional.php`:

..  code-block:: php

    $GLOBALS['TYPO3_CONF_VARS']['SYS']['features']['security.backend.htmlSanitizeRte'] = true;

It can then be disabled per use case with a custom processing instruction:

..  literalinclude:: _rteProcessingHtmlSanitizeDisable.yaml
    :caption: EXT:my_sitepackage/Configuration/Processing.yaml

With the feature flag enabled and nothing overridden, this is the
configuration that applies:

..  literalinclude:: _rteProcessingHtmlSanitizeDefault.yaml
    :caption: EXT:my_sitepackage/Configuration/Processing.yaml


..  index::
    RTE; HTMLparser RTE
..  _rte-proc-htmlparser-rte:

HTMLparser_rte
~~~~~~~~~~~~~~

..  confval:: proc.HTMLparser_rte
    :name: rte-proc-HTMLparser_rte
    :type: :ref:`HTMLparser <t3tsref:htmlparser>`

    Applies for `ts_transform` and `css_transform` only.

    These are additional options to the HTML parser calls which strips of tags when the content is prepared
    *from the database to the RTE* rendering. It is possible to configure additional rules like which other
    tags to preserve, which attributes to preserve, which values are allowed as attributes of a certain tag etc.

    For the detailed list of properties, see the :ref:`section of the TypoScript reference <t3tsref:htmlparser>`.

    ..  note::

        This configuration is similar in frontend TypoScript and Page TSconfig.
        This is why single properties can be looked up in the TypoScript reference.

        Also note the :ref:`HTMLparser <t3tsref:htmlparser>` options `keepNonMatchedTags`
        and `htmlSpecialChars` are *not* observed. They are preset internally.

..  index::
    RTE; Transformations overruled
..  _rte-proc:

overruleMode
~~~~~~~~~~~~

..  confval:: proc.overruleMode
    :name: rte-proc-overruleMode
    :type: Comma list of RTE transformations

    This can overrule the RTE transformation set from TCA. Notice, this is a  *comma list* of transformation keys.
