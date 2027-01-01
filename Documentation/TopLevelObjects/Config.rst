:navigation-title: Config

..  include:: /Includes.rst.txt
..  index::
    config
    Top-level objects; config
..  _config:
..  _config-object-type:
..  _config-datatype:
..  _top-level-objects-config:

==================================
`config`: TypoScript configuration
==================================

..  confval:: config
    :name: config
    :type: :ref:`toplevel <top-level-objects>`

    Sets options for the rendering and output of the frontend page.

The `config` top-level object does not have to be initialized. Configuration
can be set like this:

..  literalinclude:: _codesnippets/_headerComment.typoscript
    :caption: config/sites/my_site/setup.typoscript

..  contents:: Table of content
    :depth: 1

..  _setup-config-xmlprologue:
..  _confval-config-typolinklinkaccessrestrictedpages-xmlprologue:
..  _setup-config-typolinklinkaccessrestrictedpages-atagparams:
..  _setup-config-typolinklinkaccessrestrictedpages-addparams:
..  _setup-config-sendcacheheaders:
..  _setup-config-showwebsitetitle:
..  _setup-config-spamprotectemailaddresses:
..  _setup-config-spamprotectemailaddresses-atsubst:
..  _setup-config-recordlinks:
..  _setup-config-removedefaultcss:
..  _setup-config-pagetitle:
..  _setup-config-pagetitlefirst:
..  _setup-config-no-cache:
..  _setup-config-nopagetitle:
..  _setup-config-mp-disabletypolinkclosestmpvalue:
..  _setup-config-mp-maprootpoints:
..  _setup-config-movejsfromheadertofooter:
..  _setup-config-message-preview:
..  _setup-config-inttarget:
..  _setup-config-index-externals:
..  _setup-config-index-metatags:
..  _setup-config-htmltag-stdwrap:
..  _setup-config-index-descrlgd:
..  _setup-config-index-enable:
..  _setup-config-forceabsoluteurls:
..  _setup-config-forcetypevalue:
..  _setup-config-headercomment:
..  _setup-config-enablecontentlengthheader:
..  _setup-config-exttarget:
..  _setup-config-filetarget:
..  _setup-config-disablecanonical:
..  _setup-config-disablehreflang:
..  _setup-config-disableprefixcomment:
..  _setup-config-disablepreviewnotification:
..  _disablelanguageheader:
..  _setup-config-doctype:
..  _setup-config-disablebodytag:
..  _setup-config-debug:
..  _setup-config-cache-clearatmidnight:
..  _setup-config-cache-period:
..  _setup-config-atagparams:
..  _setup-config-admpanel:
..  _top-level-objects-config-properties:

Properties of 'config'
======================

..  confval-menu::
    :name: config-properties
    :caption: Properties of the CONFIG object
    :display: table
    :type:

    ..  rubric:: absRefPrefix

    ..  confval:: absRefPrefix
        :name: config-absrefprefix
        :type: :ref:`string <data-type-string>`
        :default: `auto`
        :Example: `Prefix the URLs of files and resources <https://docs.typo3.org/permalink/t3tsref:setup-config-absrefprefix>`_

        This string is added in front of the relative URLs of files and
        resources that TYPO3 generates in the frontend, for example the public
        URLs of files in a local storage, the :html:`src` attribute of images and
        the URLs of extension resources.

        :typoscript:`config.absRefPrefix = auto` adds the web path of the
        TYPO3 installation, for example `/`. If TYPO3 runs in a sub-folder,
        the path includes the sub-folder. `auto` is also used if the property
        is not set.

        If `config.forceAbsoluteUrls <https://docs.typo3.org/permalink/t3tsref:confval-config-forceabsoluteurls>`_
        is enabled, the site URL is added instead and
        :typoscript:`absRefPrefix` has no effect.

        ..  versionchanged:: 14.0
            :changelog: breaking-108114-1763085569

            TYPO3 no longer searches the finished page content for links to
            resources in order to add the prefix to them. If your own code
            builds a link to a resource, it must create the final URL, for
            example using the URI and asset related Fluid ViewHelpers.

    ..  rubric:: additionalHeaders

    ..  confval:: additionalHeaders
        :name: config-additionalheaders
        :type: numerically indexed array of "HTTP header entries".
        :Example: `Send additional HTTP headers <https://docs.typo3.org/permalink/t3tsref:setup-config-additionalheaders>`_

        :typoscript:`config.additionalHeaders` allows additional HTTP headers
        to be configured. An entry has the following structure:

        :typoscript:`10.header = the header string`
            This value is required.

        :typoscript:`10.replace = 0 | 1`
            Optional, boolean. Default value is `1`.
            If `1` the header will replace an existing header with the same name.

        :typoscript:`10.httpResponseCode = 201`
            Optional, integer. The http status code that the page should return.

        By default, TYPO3 sends a "Content-Type" header with the defined
        encoding. It then sends cache headers if configured via
        :ref:`Properties of 'config' <setup-config-sendcacheheaders>` and then any additional headers.
        Finally, a "Content-Length" header is sent, if enabled via
        :ref:`Properties of 'config' <setup-config-enablecontentlengthheader>`.

    ..  rubric:: admPanel

    ..  confval:: admPanel
        :name: config-admPanel
        :type: :ref:`boolean <data-type-boolean>`

        :typoscript:`config.admPanel = 1` enables the admin panel. See
        :ref:`Configuration in the Admin Panel manual <ext_adminpanel:typoscript-config-admpanel>`.

    ..  rubric:: ATagParams

    ..  confval:: ATagParams
        :name: config-ATagParams
        :type: *<A>-params*

        Additional parameters for all links in TYPO3 (excluding menu-links).

    ..  rubric:: cache

    ..  confval:: cache
        :name: config-cache
        :type: array
        :Example: :ref:`config cache examples <setup-config-cache>`

        Determine the maximum cache lifetime of a page.

        The maximum cache lifetime of a page can be determined by
        start and stop times of content elements on that page, as well as
        arbitrary records on any other page. The page needs to be
        configured so that TYPO3 knows which records' start and stop times to
        take into account. Otherwise, the cache entry might be used although a
        start/stop date has already passed by.

        To include records of type <table name> on page <pid> in the cache
        lifetime calculation of page <page-id>, add the following TypoScript:

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            config.cache.<page-id> = <table name>:<storage-pid>

        Multiple record sources can be added as a comma-separated list. See
        :ref:`examples <setup-config-cache>`.

        Use the keyword "all" instead of a <page-id> to take all records
        from all pages into account for the cache lifetime calculation.

        Use the keyword "current" instead of a <storage-pid> to take only records
        on the current page into account for the cache lifetime calculation.

    ..  rubric:: cache_clearAtMidnight

    ..  confval:: cache_clearAtMidnight
        :name: config-cache-clearAtMidnight
        :type: :ref:`boolean <data-type-boolean>`
        :default: `0`

        This setting ensures that the cache expires at midnight on the day that the
        page is scheduled to expire.

        ..  versionchanged:: 14.3.1
            Since the default of :confval:`config-cache-period` was raised to
            365 days, a page is by default scheduled to expire one year from
            now, so the cache expires at midnight of that day. Set
            :confval:`config-cache-period` to `86400` or less for the cache to
            expire at the upcoming midnight. See :issue:`109054`.

    ..  rubric:: cache_period

    ..  confval:: cache_period
        :name: config-cache-period
        :type: :ref:`integer <data-type-integer>`
        :default: `31536000` *(= 365 days)*

        ..  versionchanged:: 14.3.1
            The default was raised from `86400` (24 hours) to `31536000`
            (365 days), so that a calculated cache lifetime of more than 24
            hours is no longer capped. TYPO3 v14.3.0 and TYPO3 v13.4 and
            below use `86400`. See :issue:`109054`.

        The number of seconds a page can remain in the cache.

        This value is overridden by the value in the page record
        `field="cache_timeout"` if that value is greater than zero.

    ..  rubric:: contentObjectExceptionHandler

    ..  confval:: contentObjectExceptionHandler
        :name: config-contentObjectExceptionHandler
        :type: :ref:`boolean <data-type-boolean>`
        :default: `0`
        :Example: :ref: `setup-config-contentObjectExceptionHandler`

        Exceptions which occur during the rendering of content objects (typically plugins)
        are caught by default in a production context. An error message
        is displayed with the rendered output.

        If there is an exception, the page will remain available while the section of the page
        that produces the error (i.e. throws an exception) will show a configurable error message.
        By default the error message contains a random code referencing
        the exception and the error is logged by the :ref:`logging framework <t3coreapi:logging>`
        for developer reference.

        ..  important::

            Instead of a whole page breaking when an exception occurs, an error message
            is displayed just in the part of the page that is broken.
            Be aware that a page displaying an error message can get cached.

        To get rid of the error message, the error needs to be fixed
        and the cache must be cleared for the page.

    ..  rubric:: debug

    ..  confval:: debug
        :name: config-debug
        :type: :ref:`boolean <data-type-boolean>`

        If set, debug information for the TypoScript code is sent.
        This applies to menu objects and parse-time output.
        The parse-time will be sent in HTTP response header `X-TYPO3-Parsetime`.

    ..  rubric:: disableAllHeaderCode

    ..  confval:: disableAllHeaderCode
        :name: config-disableAllHeaderCode
        :type: :ref:`boolean <data-type-boolean>`
        :default: `0`
        :Example: :ref:`Provide JSON and disable HTML headers <setup-config-disableallheadercode>`

        If this is not set or set to `0`, the :ref:`PAGE object type in TypoScript <page>`
        outputs a HTML skeleton, see :ref:`Output of the PAGE object <page-output>`.

        To disable the default behaviour set :typoscript:`disableAllHeaderCode = 1`.
        The page then consists of only the cObject array
        (1,2,3,4...) output of the :ref:`PAGE object type in TypoScript <page>`.

        Use this feature for templates for content types other than HTML,
        for example images, RSS-feeds or ajax requests in an
        XML or JSON format.

        This property can also be used to generate complete HTML pages,
        including the :html:`<html>` and :html:`<body>` tags.

    ..  rubric:: disableBodyTag

    ..  confval:: disableBodyTag
        :name: config-disableBodyTag
        :type: :ref:`boolean <data-type-boolean>`
        :default: `0`

        If this option is set, the TYPO3 core will not generate the
        opening :html:`<body ...>` part of the body tag. The closing :html:`</body>`
        is not affected and will still be generated.

        :typoscript:`disableBodyTag` takes precedence over
        :typoscript:`bodyTagCObject`, :typoscript:`bodyTag` and
        :typoscript:`bodyTagAdd` in the :ref:`PAGE object type in TypoScript <page>` properties. If
        :typoscript:`config.disableBodyTag = 1` then the other settings are ignored
        and won't have any effect.

    ..  rubric:: disableCanonical

    ..  confval:: disableCanonical
        :name: config-disableCanonical
        :type: :ref:`boolean <data-type-boolean>`

        If the SEO system extension is installed, canonical tags are generated
        to prevent duplicate content. A good canonical is added
        in many cases by default. For edge cases, you might want to disable the
        rendering of this tag by setting it to `1`.

    ..  rubric:: disableHrefLang

    ..  confval:: disableHrefLang
        :name: config-disableHrefLang
        :type: :ref:`boolean <data-type-boolean>`

        If the SEO system extension is installed, hreflang tags are generated
        in multi-language setups. By settings this option to `1`
        the rendering of the tags will be skipped.

    ..  rubric:: disablePrefixComment

    ..  confval:: disablePrefixComment
        :name: config-disablePrefixComment
        :type: :ref:`boolean <data-type-boolean>`

        If set, stdWrap :ref:`prefixComment <stdwrap-prefixcomment>` will be disabled, thus
        preventing any potentially revealing and space-consuming comments in the HTML
        source code.

    ..  rubric:: disablePreviewNotification

    ..  confval:: disablePreviewNotification
        :name: config-disablePreviewNotification
        :type: :ref:`boolean <data-type-boolean>`
        :default: `0`

        Disables the "preview" notification box.

    ..  rubric:: disableLanguageHeader

    ..  confval:: disableLanguageHeader
        :name: config-disableLanguageHeader
        :type: :ref:`boolean <data-type-boolean>`
        :default: `0`

        TYPO3 by default sends a `Content-language: XX` HTTP header,
        where "XX" is the ISO code of the relevant language. The
        value is based on the language defined in the
        :ref:`Site Configuration <t3coreapi:sitehandling>`.

        If :typoscript:`config.disableLanguageHeader` is set, this header will not be sent.

    ..  rubric:: doctype

    ..  confval:: doctype
        :name: config-doctype
        :type: :ref:`string <data-type-string>`

        If set, then a document type declaration (and an XML prologue) will be
        generated. If the value is not one of the following keywords, the HTML5
        doctype is rendered:

        `xhtml_trans`
            for the XHTML 1.0 Transitional doctype.
        `xhtml_strict`
            for the XHTML 1.0 Strict doctype.
        `xhtml_basic`
            for the XHTML basic doctype.
        `xhtml_11`
            for the XHTML 1.1 doctype.
        `xhtml+rdfa_10`
            for the XHTML+RDFa 1.0 doctype.
        `html5`
            for the HTML5 doctype.
        `none`
            for *no* doctype.

        See :ref:`config.htmlTag_setParams <setup-config-htmltag-setparams>`
        for more details on the effect on the HTML tag.

        It defaults to the HTML 5 doctype:

        ..  code-block:: html

            <!DOCTYPE html>

    ..  rubric:: enableContentLengthHeader

    ..  confval:: enableContentLengthHeader
        :name: config-enableContentLengthHeader
        :type: :ref:`boolean <data-type-boolean>`
        :default: `1`

        If set, the header "content-length: [bytes of content]" is sent.

        This is disabled if a backend user is logged in. The reason is
        that the content length header cannot include the length of these
        objects and the content-length will truncate the length of the
        document in some browsers.

    ..  rubric:: extTarget

    ..  confval:: extTarget
        :name: config-extTarget
        :type: target
        :default: `_top`

        Default external target. Used by :ref:`typolink <typolink>` if no extTarget is set.

    ..  rubric:: fileTarget

    ..  confval:: fileTarget
        :name: config-fileTarget
        :type: target

        Default file link target. Used by :ref:`typolink <typolink>` if no fileTarget is set.

    ..  rubric:: forceAbsoluteUrls

    ..  confval:: forceAbsoluteUrls
        :name: config-forceAbsoluteUrls
        :type: :ref:`boolean <data-type-boolean>`
        :default: `0`

        If this option is set, all links, image references or assets
        previously built with a relative or absolute path (for example,
        :file:`/fileadmin/my-pdf.pdf`) will be rendered as absolute URLs
        with the site prefix / current domain.

        An example of a possible use case is generating a static
        version of a TYPO3 site for sending a page via email.

        ..  note::
            Setting this option will override :ref:`config.absRefPrefix
            <setup-config-absrefprefix>` and any typolink
            :ref:`forceAbsoluteUrl <typolink-forceabsoluteurl>` options.

    ..  rubric:: forceTypeValue

    ..  confval:: forceTypeValue
        :name: config-forceTypeValue
        :type: :ref:`boolean <data-type-boolean>`

        Force the `&type` value of TYPO3 generated links to a specific value
        (except if overruled by local :typoscript:`forceTypeValue` values).

        This is useful if you have a template with special content, for example
        `&type=95`, but still want to keep your targets neutral. Then you can
        set your targets to blank and this value to your required type value.

    ..  rubric:: headerComment

    ..  confval:: headerComment
        :name: config-headerComment
        :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`
        :changed: 15.0 feature-109862-1792231200

        ..  versionchanged:: 15.0
            :changelog: feature-109862-1792231200

        This content is added above the "TYPO3 Content Management Framework"
        comment in the <head> of each page that is built. Use this to insert text
        like "Programmed by My-Agency".

        The value is processed with
        `stdWrap <https://docs.typo3.org/permalink/t3tsref:stdwrap>`_, so you can
        use properties such as
        `insertData <https://docs.typo3.org/permalink/t3tsref:confval-stdwrap-insertdata>`_,
        `data <https://docs.typo3.org/permalink/t3tsref:confval-stdwrap-data>`_,
        `wrap <https://docs.typo3.org/permalink/t3tsref:confval-stdwrap-wrap>`_,
        and `if <https://docs.typo3.org/permalink/t3tsref:confval-stdwrap-if>`_
        on this value. Fields like `{field:title}` come from the current page record.

        The header comment is an HTML coment which ends at the first `-->`.
        TYPO3 escapes the comment endings `-->` and `--!>` in the result, so
        that your value cannot close the comment early. All other text stays as
        your wrote it.

        The comment is part of the cached page content. TYPO3 evaluates a
        dynamic value once per page cache entry, not on every request.

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            config.headerComment = (c) 2011-{date:Y} Example Inc.
            config.headerComment.insertData = 1

        The current year is inserted into the comment:

        ..  code-block:: html
            :caption: Example output

            <!--
                (c) 2011-2026 Example Inc.
            -->

    ..  rubric:: htmlTag.attributes.[attribute]

    ..  confval:: htmlTag.attributes.[attribute]
        :name: config-htmlTag-attributes
        :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`
        :Example: setup-config-htmltag-attributes

        ..  versionchanged:: 14.0
            It is now possible to use `stdWrap <https://docs.typo3.org/permalink/t3tsref:stdwrap>`_
            options as a subkey for an attribute, for example,  :ref:`userFunc <t3tsref:confval-parsefunc-userfunc>`,
            :ref:`override <t3tsref:confval-stdwrap-override>` and
            `Data / getText <https://docs.typo3.org/permalink/t3tsref:data-type-gettext>`_.

        Sets the :html:`<html>` tag attributes on the page. Allows attributes to
        be customized and overridden using TypoScript without having to re-add
        attributes generated by siteHandling.

        This property supersedes the previous :typoscript:`config.htmlTag_setParams` option by providing
        a more flexible API to add attributes.

        ..  code-block:: typoscript

            config.htmlTag.attributes.my-attribute = 123

        ..  code-block:: typoscript

            config.htmlTag.attributes.my-attribute = 123
            config.htmlTag.attributes.my-attribute.userFunc = MyVendor\MyExtension\HtmlTagEnhancer->overrideMyAttribute

    ..  rubric:: htmlTag_setParams

    ..  confval:: htmlTag_setParams
        :name: config-htmlTag-setParams
        :type: :ref:`string <data-type-string>`
        :Example: :ref:`htmlTag_setParams example <setup-config-htmltag-setparams>`

        Sets the :html:`<html>` tag attributes on the page. If you set
        :ref:`Properties of 'config' <setup-config-doctype>` to a keyword that enables XHTML then some
        attributes will already be set. This property allows you to override preset
        attributes with your own content.

        **Special:** If you set it to "none" then setting attributes is no longer
        possible.

        If you have set `htmlTag.attributes` this property (`htmlTag_setParams`)
        will not have any effect.

    ..  rubric:: htmlTag_stdWrap

    ..  confval:: htmlTag_stdWrap
        :name: config-htmlTag-stdWrap
        :type: :ref:`stdWrap <stdwrap>`

        Modify the :html:`<html>` tag with stdWrap functionality. Use
        this property to extend or override this tag.

    ..  rubric:: index_descrLgd

    ..  confval:: index_descrLgd
        :name: config-index-descrLgd
        :type: :ref:`integer <data-type-integer>`
        :default: `200`

        This indicates how many chars to preserve in the description of an
        indexed page. This can be used in search result output.

    ..  rubric:: index_enable

    ..  confval:: index_enable
        :name: config-index-enable
        :type: :ref:`boolean <data-type-boolean>`

        Enables cached pages to be indexed.

        Automatically enabled when :t3-ext:`indexed_search` is enabled.

    ..  rubric:: index_externals

    ..  confval:: index_externals
        :name: config-index-externals
        :type: :ref:`boolean <data-type-boolean>`

        ..  versionchanged:: 14.3.7
            :changelog: important-59007-1786032000

            Before, files of a storage that is not public were not indexed.
            To keep them out of the index, disable
            :typoscript:`index_externals` or remove them from the index.

        If set, external media linked to on pages is indexed.

        This includes files of a storage that is not public, which are linked
        through the file dump script with a valid token. Search results link to
        the file dump URL, which checks access to the file itself.

        Automatically enabled when :t3-ext:`indexed_search` is enabled.

    ..  rubric:: index_metatags

    ..  confval:: index_metatags
        :name: config-index-metatags
        :type: :ref:`boolean <data-type-boolean>`
        :default: `1`

        This allows the indexing of metatags to be switched on or off. It is
        switched on by default.

    ..  rubric:: inlineStyle2TempFile

    ..  confval:: inlineStyle2TempFile
        :name: config-inlineStyle2TempFile
        :type: :ref:`boolean <data-type-boolean>`
        :default: `1`
        :Example: :ref:`inlineStyle2TempFile example <setup-config-inlinestyle2tempfile>`

        If set, the inline styles TYPO3 controls in the core are written to
        the :file:`typo3temp/assets/css/stylesheet\_[hashstring].css` file and
        the header then contains just a link to the stylesheet.

        The file hash is based on the content of the styles.

    ..  rubric:: intTarget

    ..  confval:: intTarget
        :name: config-intTarget
        :type: target

        Default internal target. Used by :ref:`typolink <typolink>` if no target is set.

    ..  rubric:: linkSecurityRelValue

    ..  confval:: linkSecurityRelValue
        :name: config-linkSecurityRelValue
        :type: `noreferrer` (default) or `noopener`
        :added: 14.2

        Define global `rel` attribute for external links. This can be changed
        from the default behavior `noreferrer` to less strict option `noopener`.
        Other values are not allowed and will fall back to the default behavior.

        The specified string is added to the `rel="..."` attribute of external
        links. If the link already contains a valid attribute from another
        source (for example added manually), it remains unchanged.

    ..  rubric:: linkVars

    ..  confval:: linkVars
        :name: config-linkVars
        :type: list
        :Example: :ref:`Add &print parameter to all links <setup-config-linkvars>`

        :php:`HTTP_GET_VARS`, which should be passed on with links in TYPO3.
        This is compiled into a string.

        The values are rawurlencoded in PHP.

        You can specify a range of valid values by appending a () after each
        value. If the range does not match, the variable won't be appended to
        links. This is very important to prevent that the cache system gets
        flooded with forged values.

        The range can contain one of the following values:

        `[a]-[b]`
            A range of allowed integer values
        `int`
            Only integer values are allowed
        `[a]\|[b]\|[c]`
            A list of allowed strings (whitespace will be removed)
        `/[regex]/`
            Match against a regular expression (PCRE style)

        You can use the pipe character (|) to access nested properties.

        ..  versionchanged:: 15.0
            :changelog: important-35069-1787591772

            Before, a parameter listed here was always added to the link, even
            if :typoscript:`addQueryString.exclude` listed it.

        A link with :typoscript:`typolink.addQueryString` leaves out a parameter
        listed here if
        :confval:`addQueryString.exclude <typolink-addQueryString-exclude>`
        lists it as well.

        ..  note::

            Do **not** include the `type` and `L` parameters in the linkVars
            list as this will result in unexpected behavior.

    ..  rubric:: message_preview

    ..  confval:: message_preview
        :name: config-message_preview
        :type: :ref:`string <data-type-string>`

        Alternative message in HTML that appears when the preview function is
        active.

    ..  rubric:: message_preview_workspace

    ..  confval:: message_preview_workspace
        :name: config-message-preview-workspace
        :type: :ref:`string <data-type-string>`
        :Example: :ref:`Customize workspace display box <setup-config-message-preview-workspace>`

        Alternative message in HTML that appears when the preview function is
        active in a draft workspace. You can use sprintf() placeholders for
        Workspace title (first) and number (second).

    ..  rubric:: moveJsFromHeaderToFooter

    ..  confval:: moveJsFromHeaderToFooter
        :name: config-moveJsFromHeaderToFooter
        :type: :ref:`boolean <data-type-boolean>`

        If set, all JavaScript (includes and inline) will be moved to the
        bottom of the HTML document, which is after the content and before the
        closing body tag.

    ..  rubric:: MP_defaults

    ..  confval:: MP_defaults
        :name: config-MP-defaults
        :type: :ref:`string <data-type-string>`
        :Syntax: `[id],[id],... : [MP-var] \| [id],[id],... : [MP-var] \| ...`
        :Example: :ref:`Define mounting point defaults for certain pages <setup-config-mp-defaults>`

        Allows you to set a list of page id numbers which will always have a
        certain "&MP=..." parameter added.

        Imagine you have a TYPO3 site with several mount points, and you need
        certain pages to always include a specific mount point parameter for
        correct content rendering. By configuring :typoscript`MP_defaults`, you
        can ensure consistency and reduce the risk of broken links or incorrect
        content being displayed due to missing parameters.

    ..  rubric:: MP_disableTypolinkClosestMPvalue

    ..  confval:: MP_disableTypolinkClosestMPvalue
        :name: config-MP-disableTypolinkClosestMPvalue
        :type: :ref:`boolean <data-type-boolean>`

        If set, the :ref:`typolink <typolink>` function will not try to find the closest MP
        value for the id.

    ..  rubric:: MP_mapRootPoints

    ..  confval:: MP_mapRootPoints
        :name: config-MP-mapRootPoints
        :type: list of PIDs / :ref:`string <data-type-string>`

        Defines a list of ID numbers from which the MP-vars are automatically
        calculated for the branch.

        The result is used just like :ref:`MP\_defaults <setup-config-mp-defaults>` are used to
        find MP-vars if none have been specified prior to the call to
        :php:`\TYPO3\CMS\Frontend\Typolink\PageLinkBuilder`.

        You can specify `root` as a special keyword in the list of IDs and
        that will create a map-tree for the whole site (but this may be VERY
        processing intensive if there are many pages!).

        The order of IDs can be significant - any ID in a branch
        which has already been processed (by a previous ID root point) will not be
        processed again.

        Configured IDs have to be the uids of actual mount point pages, not the targets.

    ..  rubric:: namespaces.[identifier]

    ..  confval:: namespaces.[identifier]
        :name: config-namespaces
        :type: :ref:`string <data-type-string>`
        :Example:setup-config-namespaces

        This property enables you to add XML namespaces (`xmlns`) to the :html:`<html>`
        tag. This is especially useful if you want to add RDFa or microformats
        to your HTML.

    ..  rubric:: no_cache

    ..  confval:: no_cache
        :name: config-no-cache
        :type: :ref:`boolean <data-type-boolean>`
        :default: `0`

        If this is set to `1`, it disables the `pages` cache, meaning that the
        rendered result/response will not be saved to cache.

        If set to `0`, it is ignored. The rendered result (e.g. full html of a page)
        is stored in the `pages` cache.

        Other parameters may have set it to true for other reasons.
        Note that setting this to `1` doesn't disable other TYPO3 caches.
        Instead of setting `config.no_cache` you can change dynamic
        (non-cacheable) content from :ref:`USER <cobj-user>` to :ref:`USER_INT <cobj-user>`
        (:ref:`COA <cobj-coa>` to :ref:`COA_INT<cobj-coa>`).

        For more information about cache types see the
        :ref:`cache types chapter <t3coreapi:caching-architecture-core>`.

    ..  rubric:: noPageTitle

    ..  confval:: noPageTitle
        :name: config-noPageTitle
        :type: :ref:`integer <data-type-integer>`
        :default: `0`
        :Example: :ref:`Set a custom page renderer template <setup-config-pagerenderertemplatefile>`

        If you only want to have the site name (from the template record) in
        your :html:`<title>` tag, set this to 1. If the value is 2 then the :html:`<title>`
        tag is not output.

        Please note that this tag is required for (X)HTML compliant
        output, so you should only disable this tag if you have already
        generated it manually.

    ..  rubric:: pageRendererTemplateFile

    ..  confval:: pageRendererTemplateFile
        :name: config-pageRendererTemplateFile
        :type: :ref:`string <data-type-string>`
        :default: file:`EXT:core/Resources/Private/Templates/PageRenderer.html`

        Sets the template for page renderer class
        :php:`TYPO3\CMS\Core\Page\PageRenderer`.

    ..  rubric:: pageTitle

    ..  confval:: pageTitle
        :name: config-pageTitle
        :type: :ref:`stdWrap <stdwrap>`

        stdWrap for the page title. This option will be executed *after* all
        other processing options like :ref:`Properties of 'config' <setup-config-pagetitlefirst>`.

    ..  rubric:: pageTitleFirst

    ..  confval:: pageTitleFirst
        :name: config-pageTitleFirst
        :type: :ref:`boolean <data-type-boolean>`
        :default: `0`
        :Example: :ref:`Reorder the default page title providers <setup-config-pagetitleproviders>`

        TYPO3 by default prints title tags in the format "website: page
        title".

        If :typoscript:`pageTitleFirst` is set (and if the page title is printed), then the
        page title will be printed before the template title, i.e. "page title: website".

    ..  rubric:: pageTitleProviders

    ..  confval:: pageTitleProviders
        :name: config-pageTitleProviders
        :type: array

        In order to set page titles, an API is available. The API uses
        :typoscript:`PageTitleProviders` to set the page title based on the page record and the content on that page.

        Based on the priority of providers,
        :php-short:`\TYPO3\CMS\Core\PageTitle\PageTitleProviderManager` will
        check the providers to see if they have titles. It will start with the
        highest priority :typoscript:`PageTitleProviders`.

    ..  rubric:: pageTitleSeparator

    ..  confval:: pageTitleSeparator
        :name: config-pageTitleSeparator
        :type: array
        :default: `:` *(colon with following space)*
        :Example: :ref:`Use custom separators between page title parts <setup-config-pagetitleseparator>`

        The symbols ouput in the title tag between the website
        name and the page title. If :typoscript:`pageTitleSeparator` is set, but *no*
        sub-properties are defined, then a space will be added to the end of the
        separator. stdWrap can be used to adjust whitespace at the beginning and
        end of the separator.

    ..  rubric:: recordLinks

    ..  confval:: recordLinks
        :name: config-recordLinks
        :type: array of link configurations

        Defines how links to records are rendered. The key is the identifier
        of the link, for example `my_content` in
        `t3://record?identifier=my_content&uid=123`. The same identifier must
        exist in the page TSconfig
        `TCEMAIN.linkHandler <https://docs.typo3.org/permalink/t3tsref:pagetcemaintables-linkhandler>`_.

        ..  literalinclude:: _codesnippets/_properties.typoscript
            :caption: Frontend TypoScript definition for identifier `my_content`

        TYPO3 defines the identifier `content` for links to content elements.
        Such a link leads to the page on which the content element is stored:

        ..  literalinclude:: _codesnippets/_recordLinksContent.typoscript
            :caption: Frontend TypoScript setup added by EXT:frontend

        ..  versionchanged:: 15.0
            :changelog: breaking-111379-1794219680

            Before, TYPO3 did not define the identifier `content`. If you
            already use it, your configuration is merged with the one from
            TYPO3. Remove the properties that you do not want, for example
            with :typoscript:`section >` and
            :typoscript:`parameter.field >`.

    ..  rubric:: removeDefaultCss

    ..  confval:: removeDefaultCss
        :name: config-removeDefaultCss
        :type: :ref:`boolean <data-type-boolean>`
        :Example: :ref:`Remove default external JavaScript and all default CSS <setup-config-removedefaultjs>`

        Remove CSS generated by the :ref:`\_CSS\_DEFAULT\_STYLE
        <setup-plugin-css-default-style>` extension property.
        (:typoscript:`_CSS_DEFAULT_STYLE` outputs a set of default styles for
        extensions with frontend plugins)

    ..  rubric:: removeDefaultJS

    ..  confval:: removeDefaultJS
        :name: config-removeDefaultJS
        :type: :ref:`boolean <data-type-boolean>` / :ref:`string <data-type-string>`
        :Example: :ref:`Remove default external JavaScript and all default CSS <setup-config-removedefaultjs>`

        If set, default JavaScript in the header will be removed.

        The default JavaScript decrypts email addresses.

        **Special case:** If the value is set to the string `external`, then the default
        JavaScript is written to a temporary file and included in that file.
        See :ref:`inlineStyle2TempFile example <setup-config-inlinestyle2tempfile>`.

    ..  rubric:: sendCacheHeaders

    ..  confval:: sendCacheHeaders
        :name: config-sendCacheHeaders
        :type: :ref:`boolean <data-type-boolean>`

         If set, TYPO3 will output cache-control headers to the client based
         on whether the page was internally cached. This feature allows
         client browsers and/or reverse proxies to take load off TYPO3
         websites.

         The conditions for allowing client caching are:

         *   page was cached
         *   No `*_INT` or `*_EXT` objects are on the page (e.g. :ref:`USER and USER_INT <cobj-user>`)
         *   No frontend users are logged in
         *   No backend users are logged in

         If these conditions are met, the headers sent are:

         *   Last-Modified [SYS\_LASTCHANGED of page id]
         *   Expires [expire time of page cache]
         *   ETag [md5 of content]
         *   Cache-Control: max-age: [seconds til expiretime]
         *   Pragma: public

         If caching is not allowed, the following headers are sent to avoid client
         caching:

         *   Cache-Control: private, no-store

         Notice that enabling browser caches means you will have to consider how
         log files are written because when a page is cached on the client it
         will not invoke a request to the webserver, thus not writing the
         request to a log. There should be ways to circumvent these problems
         but they are outside the domain of TYPO3.

         **Tip:** Enabling cache-control headers might confuse editors seeing
         old content served from the browser cache. "Shift-Reload" will bypass
         both browser- and reverse-proxy caches and make TYPO3 regenerate
         the page. A good tip worth knowing about!

    ..  rubric:: sendCacheHeadersForSharedCaches

    ..  confval:: sendCacheHeadersForSharedCaches
        :name: config-sendCacheHeadersForSharedCaches
        :type: `auto`, `force`, or empty

        When working with proxies, keeping a cached version for a period of
        time and answering requests from the client will take load
        off TYPO3 / the webserver, while at the same time notifying the
        client not to cache the response in the browser cache.

        This is achieved by setting
        :typoscript:`config.sendCacheHeadersForSharedCaches = auto`.

        When this option is enabled, TYPO3 evaluates the current TYPO3 frontend
        request to see if it is being executed behind a reverse proxy. If so, TYPO3
        sends the following HTTP Response Headers as a cached response:

        ..  code-block:: plaintext

            Expires: Thu, 26 Aug 2024 08:52:00 GMT
            ETag: "d41d8cd98f00b204ecs00998ecf8427e"
            Cache-Control: max-age=0, s-maxage=86400
            Pragma: public

        When :typoscript:`config.sendCacheHeadersForSharedCaches = force` the reverse
        proxy evaluation can be omitted. Use for local webserver internal
        caches.

        See https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Cache-Control
        for details and whether your reverse proxy supports this directive.

    ..  rubric:: showWebsiteTitle

    ..  confval:: showWebsiteTitle
        :name: config-showWebsiteTitle
        :type: :ref:`boolean <data-type-boolean>`
        :default: 1

        This option can be used to specify whether the website title defined in
        the :ref:`site configuration <t3coreapi:sitehandling>` should be added
        to the page title (used for the :html:`<title>` tag, for example).

        By default, the website title is added. To omit the website title, set the
        option to `0`.

    ..  rubric:: spamProtectEmailAddresses

    ..  confval:: spamProtectEmailAddresses
        :name: config-spamProtectEmailAddresses
        :type: `-10` to `10`
        :Example: :ref:`Spam protect email addresses automatically <setup-config-spamprotectemailaddresses-lastdotsubst>`

        If set, all email addresses in typolinks will be encrypted so
        that it is harder for spam bots to detect them.

        If you set this value to a number then the encryption method is an
        offset of character values. If you set this value to "-2" all
        characters will have their ASCII value offset by "-2". It works by adding
        a small piece of JavaScript code to every web page.

        (It is recommended to set the option to a value between -5 to 1 since
        setting it to >= 2 means a "z" is converted to "\|" which is a special
        character in TYPO3 table syntax – which might lead to confusion.)

        Default JavaScript needs to be enabled.
        (see :ref:`removeDefaultJS <setup-config-removedefaultjs>`)

    ..  rubric:: spamProtectEmailAddresses_atSubst

    ..  confval:: spamProtectEmailAddresses_atSubst
        :name: config-spamProtectEmailAddresses-atSubst
        :type: :ref:`string <data-type-string>`
        :default: `(at)`
        :Example: :ref:`Spam protect email addresses automatically <setup-config-spamprotectemailaddresses-lastdotsubst>`

        Substitute label for the at-sign (`@`).

    ..  rubric:: spamProtectEmailAddresses_lastDotSubst

    ..  confval:: spamProtectEmailAddresses_lastDotSubst
        :name: config-spamProtectEmailAddresses-lastDotSubst
        :type: :ref:`string <data-type-string>`
        :default: `.` *(just a simple dot)*
        :Example: :ref:`Spam protect email addresses automatically <setup-config-spamprotectemailaddresses-lastdotsubst>`

        Substitute label for the last dot in the email address.

    ..  rubric:: tx_extbase

    ..  confval:: tx_extbase
        :name: config-tx-extbase
        :type: array
        :Example: :ref:`Set defaults for all Extbase plugins <setup-config-tx-extbase>`

        Default configuration for all Extbase plugins and backend modules of
        the installation. Extbase starts from this configuration and merges
        the configuration of the extension and of the plugin over it:
        `plugin.tx_myextension` and `plugin.tx_myextension_pluginname` in
        the frontend, `module.tx_myextension` and
        `module.tx_myextension_modulename` in the backend.

        It takes the same properties as the
        :ref:`plugin configuration of an Extbase extension <setup-plugin-extbase>`,
        for example `persistence` and `mvc`.

        TYPO3 sets these defaults:

        ..  literalinclude:: _codesnippets/_txExtbaseDefaults.typoscript
            :caption: EXT:extbase/ext_localconf.php

    ..  rubric:: tx_[extension key with no underscores]_[*]

    ..  confval:: tx_[extension key with no underscores]_[*]
        :name: config-tx-extension-key-with-no-underscores
        :type: array
        :Example: :ref:`Define configuration for custom namespaces <setup-config-tx-extension-key-with-no-underscores>`

        Configuration space for extensions. This can be used for plugins that
        have TypoScript configuration, but that don't display anything in the frontend
        (i.e. don't receive their configuration as an argument from the frontend
        rendering process).

    ..  rubric:: typolinkLinkAccessRestrictedPages

    ..  confval:: typolinkLinkAccessRestrictedPages
        :name: config-typolinkLinkAccessRestrictedPages
        :type: :ref:`integer <data-type-integer>` (page id) / keyword "NONE"
        :Example: :ref:`Define custom styling for access restricted page links <setup-config-typolinklinkaccessrestrictedpages>`

        If set, typolinks pointing to access restricted pages will still link
        to the page even though the page cannot be accessed. If the value of
        this setting is an integer it will be interpreted as a page id to
        which the link will be directed.

        If the value is :typoscript:`NONE`, the original link to the page will be kept
        although it will generate a page-not-found situation (which could, of
        course, be properly handled by the page-not-found handler and present
        a nice login form).

        See :confval:`menu-common-properties-showaccessrestrictedpages`
        for menu objects as well (similar feature for menus)

    ..  rubric:: typolinkLinkAccessRestrictedPages.ATagParams

    ..  confval:: typolinkLinkAccessRestrictedPages.ATagParams
        :name: config-typolinkLinkAccessRestrictedPages-ATagParams
        :type: :ref:`string <data-type-string>`
        :Example: :ref:`Define custom styling for access restricted page links <setup-config-typolinklinkaccessrestrictedpages>`

        `typolinkLinkAccessRestrictedPages.ATagParams` Add custom attributes to
        the anchor tag.

    ..  rubric:: typolinkLinkAccessRestrictedPages_addParams

    ..  confval:: typolinkLinkAccessRestrictedPages_addParams
        :name: config-typolinkLinkAccessRestrictedPages-addParams
        :type: :ref:`string <data-type-string>`
        :Example: :ref:`Define custom styling for access restricted page links <setup-config-typolinklinkaccessrestrictedpages>`

        See :ref:`Define custom styling for access restricted page links <setup-config-typolinklinkaccessrestrictedpages>` above.

    ..  rubric:: xmlprologue

    ..  confval:: xmlprologue
        :name: config-xmlprologue
        :type: :ref:`string <data-type-string>`

        If empty (not set), the XML prologue depends on the
        `doctype <https://docs.typo3.org/permalink/t3tsref:confval-config-doctype>`_:

        *   XML 1.1 for `xhtml_11` and `xhtml+rdfa_10`
        *   XML 1.0 for the other XHTML doctypes
        *   No prologue for `html5` and `none`

        This is the XML 1.0 prologue:

        ..  code-block:: none
            :caption: Output

            <?xml version="1.0" encoding="utf-8"?>

        The value can also be one of these keywords:

        `xml_10`, `xml_11`
            The same as an empty value. The XML version depends on the doctype,
            not on the keyword.
        `none`
            The XML prologue is *not* set.

        Any other string is used as the XML prologue itself. To use a fixed
        XML version, set the complete prologue as a string.

..  _setup-config-examples:

Examples of configuration in TypoScript using `config.`
=======================================================

..  contents::
    :local:

..  _setup-config-absrefprefix-examples:
..  _setup-config-absrefprefix:

Prefix the URLs of files and resources
--------------------------------------

Demonstrates:
    *   :confval:`config.absRefPrefix <config-absrefprefix>`

This adds a "/" in front of the URLs of files and resources:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.absRefPrefix = /

This adds the path of a sub-folder in front of the URLs of files and resources:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.absRefPrefix = /some-subsite/

This adds a domain in front of the URLs of files and resources:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.absRefPrefix = https://example.org/

..  _setup-config-additionalheaders:

Send additional HTTP headers
----------------------------

Demonstrates:
    *   :confval:`config.additionalHeaders <config-additionalHeaders>`

Each entry contains the name and the value of the header, separated by a colon:

..  literalinclude:: _codesnippets/_additionalheaders.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

A page that returns JSON sets its own content type:

..  literalinclude:: _codesnippets/_additionalheadersJson.typoscript
    :caption: EXT:my_extension/Configuration/Sets/Main/setup.typoscript

..  _setup-config-cache:

config cache examples
---------------------

Demonstrates:
    *   :confval:`config.cache <config-cache>`

This includes the `fe_users` records on page 2 in the cache lifetime
calculation for page 10:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.cache.10 = fe_users:2

This includes records from multiple sources; `fe_users`
records on page 2 and `tt_new` records on page 11:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.cache.10 = fe_users:2,tt_news:11

Take `fe_users` records on storage page 2 into account for the cache lifetime of all
pages:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.cache.all = fe_users:2

Each page's cache lifetime is affected if fe_users stored on the same page are
changed:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.cache.all = fe_users:current

..  _setup-config-contentobjectexceptionhandler:

contentObjectExceptionHandler example
-------------------------------------

Demonstrates:
    *   :confval:`config.contentObjectExceptionHandler <config-contentObjectExceptionHandler>`

..  literalinclude:: _codesnippets/_contentObjectExceptionHandler.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

..  _setup-config-disableallheadercode:

Provide JSON and disable HTML headers
-------------------------------------


A page type providing JSON:

..  literalinclude:: _codesnippets/_disableallheadercode.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

..  _setup-config-htmltag-attributes:

HTML tag attributes example
---------------------------

Demonstrates:
    *   :confval:`config.htmlTag.attributes <config-htmlTag-attributes>`

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.htmlTag.attributes.class = no-js

Results in :

..  code-block:: html
    :caption: Example output

    <html lang="fr" class="no-js">

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.htmlTag.attributes.amp =

Results in :

..  code-block:: html
    :caption: Example output

    <html lang="fr" amp>


..  warning::
    If you are using :typoscript:`htmlTag.attributes` the property
    :ref:`htmlTag_setParams example <setup-config-htmltag-setparams>` will not have any effect.

..  note::
    Please note that the `lang` attribute in these examples are auto-generated by
    :ref:`site handling<t3coreapi:sitehandling>`, depending on the value added there.


..  _setup-config-htmltag-setparams:

htmlTag\_setParams example
--------------------------


Demonstrates:
    *   :confval:`config.htmlTag_setParams <config-htmlTag-setParams>`

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.htmlTag_setParams = xmlns="http://www.w3.org/1999/xhtml" xml:lang="en-US"

..  _setup-config-inlinestyle2tempfile:

inlineStyle2TempFile example
----------------------------

Demonstrates:
    *   :confval:`config.inlineStyle2TempFile <config-inlineStyle2TempFile>`

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.inlineStyle2TempFile = 0

..  _setup-config-linkvars:

Add `&print` parameter to all links
-----------------------------------

Demonstrates:
    *   :confval:`config.linkVars <config-linkVars>`

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.linkVars = print

This will add `&print=[print-value]` to all links in TYPO3.

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.linkVars = tracking|green(0-5)

In the above configuration, GET parameter `&tracking[green]=3` would
be kept, but `tracking[blue]` would not be kept.

..  _setup-config-message-preview-workspace:

Customize workspace display box
-------------------------------

Demonstrates:
    *   :confval:`config.message_preview_workspace <config-message_preview_workspace>`

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.message_preview_workspace = <div class="previewbox">Displaying workspace named "%s" (number %s)!</div>
    config.message_preview_workspace = <div class="previewbox">Displaying workspace number %2$s named "%1$s"!</div>


..  _setup-config-mp-defaults:

Define mounting point defaults for certain pages
------------------------------------------------

Demonstrates:
    *   :confval:`config.MP_defaults <config-MP_defaults>`

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.MP_defaults = 36,37,48 : 2-207

This will by default add `&MP=2-207` to all links pointing to pages
36,37 and 48.

..  _setup-config-namespaces:

Define Dublin Core Metadata Element Set (dc) xmlns namespace
------------------------------------------------------------

Demonstrates:
    *   :confval:`config.namespaces <config-namespaces>`

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.namespaces.dc = http://purl.org/dc/elements/1.1/
    config.namespaces.foaf = http://xmlns.com/foaf/0.1/

This configuration will result in an :html:`<html>` tag like:

..  code-block:: html
    :caption: Example output

    <html xmlns:dc="http://purl.org/dc/elements/1.1/"
        xmlns:foaf="http://xmlns.com/foaf/0.1/">

..  _setup-config-pagerenderertemplatefile:

Set a custom page renderer template
-----------------------------------

Demonstrates:
    *   :confval:`config.pageRendererTemplateFile <config-pageRendererTemplateFile>`

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.pageRendererTemplateFile = EXT:my_extension/Resources/Private/Templates/TestPagerender.fluid.html


..  _setup-config-pagetitleproviders:

Reorder the default page title providers
----------------------------------------

Demonstrates:
    *   :confval:`config.pageTitleProviders <config-pageTitleProviders>`

By default, TYPO3 ships with two providers:

..  literalinclude:: _codesnippets/_pagetitleproviders.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

The order of providers is based on the :typoscript:`before` and
:typoscript:`after` parameters. If you want a provider
to be handled before a specific other provider, set that provider in
:typoscript:`before` and :typoscript:`after`.

..  note::
    The :typoscript:`seo` PageTitleProvider is only available if the SEO system
    extension is installed.

You can find information about creating your own PageTitleProviders in the section
:ref:`PageTitle API <t3coreapi:pagetitle>`.


..  _setup-config-pagetitleseparator:

Use custom separators between page title parts
----------------------------------------------

Demonstrates:
    *   :confval:`config.pageTitleSeparator <config-pageTitleSeparator>`

This produces a title tag with the format "website . page title":

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.pageTitleSeparator = .

This produces a title tag with the format "website - page title":

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.pageTitleSeparator = -
    config.pageTitleSeparator.noTrimWrap = | | |

This produces a title tag with the format "website*page title":

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.pageTitleSeparator = *
    config.pageTitleSeparator.noTrimWrap = |||

If you want to remove the web page title from the title, choose a separator that is not included in the web page title.
Then split the title from that character and return the second part only:

..  literalinclude:: _codesnippets/_pagetitleseparator.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

..  _setup-config-removedefaultjs:

Remove default external JavaScript and all default CSS
------------------------------------------------------

Demonstrates:
    *   :confval:`config.removeDefaultJS <config-removeDefaultJS>`
    *   :confval:`config.removeDefaultCss <config-removeDefaultCss>`

..  literalinclude:: _codesnippets/_removedefaultjs.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript


..  _setup-config-spamprotectemailaddresses-lastdotsubst:

Spam protect email addresses automatically
------------------------------------------

Demonstrates:
    *   :confval:`config.spamProtectEmailAddresses <config-spamProtectEmailAddresses>`
    *   :confval:`config.spamProtectEmailAddresses_atSubst <config-spamProtectEmailAddresses_atSubst>`
    *   :confval:`config.spamProtectEmailAddresses_lastDotSubst <config-spamProtectEmailAddresses_lastDotSubst>`

..  literalinclude:: _codesnippets/_lastdotsubst.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

..  _setup-config-tx-extbase:

Set defaults for all Extbase plugins
------------------------------------

Demonstrates:
    *   :confval:`config.tx_extbase <config-tx-extbase>`

All Extbase plugins read and store their records on page 42 and show the
"Page not found" page when a record in the URL does not exist, unless an
extension or plugin sets a value of its own:

..  literalinclude:: _codesnippets/_txExtbase.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

..  _setup-config-tx-extension-key-with-no-underscores:

Define configuration for custom namespaces
------------------------------------------

Demonstrates:
    *   :confval:`config.tx_myextension <config-tx-extension-key-with-no-underscores>`

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    config.tx_realurl_enable = 1
    config.tx_myextension.width  = 10
    config.tx_myextension.length = 20

..  _setup-config-typolinklinkaccessrestrictedpages:

Define custom styling for access restricted page links
------------------------------------------------------

Demonstrates:
    *   :confval:`config.typolinkLinkAccessRestrictedPages <config-typolinkLinkAccessRestrictedPages>`
    *   :confval:`config.typolinkLinkAccessRestrictedPages.ATagParams <config-typolinkLinkAccessRestrictedPages-ATagParams>`
    *   :confval:`config.typolinkLinkAccessRestrictedPages_addParams <config-typolinkLinkAccessRestrictedPages_addParams>`

..  literalinclude:: _codesnippets/_typolinklinkaccessrestrictedpages.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

Will create a link to the page with id 29 and add GET parameters with
the return URL and original page id. Additionally, CSS
class "restricted" is added to the anchor tag.

..  _frontend-asset-concat-compress-not-supported:
..  _setup-config-compresscss:
..  _setup-config-compressjs:
..  _setup-config-concatenatecss:
..  _setup-config-concatenatejs:

Frontend asset concatenation and compression not supported
==========================================================

..  versionchanged:: 14.0
    TYPO3 no longer provides built-in frontend asset concatenation or
    pre-compression.

The following TypoScript options were removed and have no effect in TYPO3 v14:

-   config.concatenateCss
-   config.concatenateJs
-   config.compressCss
-   config.compressJs

Projects upgrading from earlier TYPO3 versions must replace these
runtime features with build-time asset processing (for example using
Vite, Webpack, or similar tooling).

See: `Breaking: #108055 - Removed frontend asset concatenation and compression <https://docs.typo3.org/permalink/changelog:breaking-108055-1762346705>`_.
