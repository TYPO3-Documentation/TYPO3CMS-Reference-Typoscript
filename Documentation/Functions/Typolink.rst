..  include:: /Includes.rst.txt
..  index::
    Functions; typolink
    typolink
..  _typolink:

========
typolink
========

..  confval:: typolink
    :name: typolink
    :type: :ref:`function <functions>`

    Wraps the incoming value in a link with an HTML 'a' tag.

If you do not want to have the HTML 'a' tag around the link, then you
must set the property by :typoscript:`returnLast = url` or
:php:`$lconf['returnLast'] = 'url'`.

..  attention::

    If typolink is used from :typoscript:`parseFunc` the :php:`$cObj->parameters` array is
    loaded with the lowercase link parameters!

..  contents::
    :local:

..  index:: tags; Properties
..  _typolink-properties:

Properties
==========

..  _typolink-exttarget:

extTarget
---------

..  confval:: extTarget
    :name: typolink-extTarget
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`
    :default: "" (no target set)

    Target used for external links


..  _typolink-filetarget:

fileTarget
----------

..  confval:: fileTarget
    :name: typolink-fileTarget
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    Target used for file links


..  _typolink-language:

language
--------

..  confval:: language
    :name: typolink-language
    :type: :ref:`integer <data-type-integer>`

    Language uid for link target

    Omitting the parameter :typoscript:`language` will use the current language.

    ..  rubric:: Example

    ..  literalinclude:: _codesnippets/_language.typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript


..  _typolink-target:

target
------

..  confval:: target
    :name: typolink-target
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    Target used for internal links


..  _typolink-no-cache:

no\_cache
---------

..  confval:: no_cache
    :name: typolink-no-cache
    :type: :ref:`boolean <data-type-boolean>` / :ref:`stdWrap <stdwrap>`

    Adds `&no_cache=1` to the link


..  _typolink-additionalparams:

additionalParams
----------------

..  confval:: additionalParams
    :name: _typolink-additionalParams
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    This is parameters that are added to the end of the URL. This must be
    code ready to insert after the last parameter.

    ..  rubric:: Example

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        page.10.typolink.additionalParams = '&print=1'
        page.20.typolink.additionalParams = '&sword_list[]=word1&sword_list[]=word2'

    ..  rubric:: Applications

    This is very useful – for example – when linking to pages from a
    search result. The search words are stored in the register-key
    SWORD\_PARAMS and can be insert directly like this:

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

           page.20.typolink.additionalParams.data = register:SWORD_PARAMS

    ..  note:: additionalParams are only considered for internal links.


..  _typolink-addquerystring:

addQueryString
--------------

..  confval:: addQueryString
    :name: typolink-addQueryString
    :type: :ref:`boolean <data-type-boolean>` / :ref:`string <data-type-string>`

    Add the current query string to the start of the link.

    ..  note::
        This option does not check for any duplicate parameters. This is not a
        problem: Only the last parameter of the same name will be applied.

    Possible values:

    `0`
        No query parameters are added.

    `1`
        Only query parameters resolved by
        :ref:`route enhancers <t3coreapi:routing-advanced-routing-configuration-enhancers>`
        are added, any other query arguments are rejected. This way, additional
        query arguments are never added by default. This is the recommended
        behaviour.

    :typoscript:`untrusted`
        Any given query parameters of the current request are added.

    ..  rubric:: Example

    ..  literalinclude:: _codesnippets/_addQueryString.typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript


..  _typolink-addquerystring-exclude:

addQueryString.exclude
~~~~~~~~~~~~~~~~~~~~~~

..  confval:: addQueryString.exclude
    :name: typolink-addQueryString-exclude
    :type: :ref:`string <data-type-string>`

    ..  versionchanged:: 15.0
        :changelog: important-35069-1787591772

        Before, a parameter from :confval:`config.linkVars <config-linkVars>`
        was added to the link again.

    List of query arguments to exclude from the link. Typical examples are
    :typoscript:`L` or :typoscript:`cHash`.

    The list also removes the parameters that
    :confval:`config.linkVars <config-linkVars>` adds to the link, as long as
    :typoscript:`addQueryString` is active.

    ..  attention::
        This property should not be used for cached contents without a valid
        cHash. Otherwise the page is cached for the first set of parameters
        and subsequently taken from the cache no matter what parameters
        are given. Additionally the security risk of cache poisoning has to
        be considered.

    ..  rubric:: Example

    ..  code-block:: typoscript

        # Remove parameter "gclid" from query string
        typolink.addQueryString.exclude = gclid


..  _typolink-wrap:

wrap
----

..  confval:: wrap
    :name: typolink-wrap
    :type: :ref:`wrap <data-type-wrap>` / :ref:`stdWrap <stdwrap>`

    Wraps the links.


..  _typolink-atagbeforewrap:

ATagBeforeWrap
--------------

..  confval:: ATagBeforeWrap
    :name: typolink-ATagBeforeWrap
    :type: :ref:`boolean <data-type-boolean>`
    :default: 0

    If set, the link is first wrapped with :typoscript:`wrap` and then the
    <A>-tag.


..  _typolink-parameter:

parameter
---------

..  confval:: parameter
    :name: typolink-parameter
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    This is the main data that is used for creating the link. It can be
    the id of a page, the URL of some external page, an email address, or
    a reference to a file on the server. On top of this there can be
    additional information for specifying a target, a class, a title,
    additional parameters, a `rel` attribute, and a `download` attribute.
    Below are a few examples followed by full explanations.

    ..  rubric:: Examples

    #.  Most simple. Will create a link to page 51 (if this is not default language,
        the correct target language will be resolved from the parameter):

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            page.10.typolink.parameter = t3://page?uid=51

    #.  A full example. A link to the *current* page that will open in a new window.
        The link will have a class attribute with value "specialLink" and a
        title attribute reading "Very important information":

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            page.10.typolink.parameter = t3://page?uid=current _blank specialLink "Very important information"

        which is converted to a link like this:

        ..  code-block:: html
            :caption: Example output

            <a href="?id=51" target="_blank" class="specialLink" title="Very important information">

    #.  An external link with a class attribute. Note the dash (-) that
        replaces the second value (the target). This makes it possible to
        define a class (third value) without having to define a target:

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            page.10.typolink.parameter = https://example.com/ - specialLink

    #.  A mailto link with a title attribute (but no target and no class):

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            page.10.typolink.parameter = mailto:info@example.org - - "Send a mail to main TYPO3 contact"


    As you can see from the examples, each significant part of the
    parameter string is separated by a space. Values that can themselves
    contain spaces must be enclosed in double quotes. Each of these values
    are described in more detail below.

    Link targets that are external or contain `_blank` will be added
    :html:`rel="noreferrer"` automatically.

    ..  rubric:: Resource reference

    1.  The link

        The first value is the destination of the link. It may start with:

        -   `t3://`: internal TYPO3 resource references.
            See `Resource references`_ for an in depth explanation on the
            syntax of these references.

        -   `http(s)://`: regular external links

        -   `mailto:info@example.org`: regular mailto links

        It's also possible to direct the typolink to use a custom function (a
        "link handler") to build the link. This is described in more detail
        below.

    2.  Target or popup settings

        Targets are normally as described above (extTarget, fileTarget,
        target). But it is possible to override them by explicitly defining
        a target in the parameter property. It's possible to use a dash (-)
        to skip this value when one wants to define a third or fourth
        value, but no target.

        Instead of a target, this second value can be used to define the
        parameters of a JavaScript popup window into which the link will be
        opened (using window.open). The height and width of the window can be
        defined, as well as additional parameters to be passed to the
        JavaScript function. Also see property "Jswindow".

        ..  rubric:: Examples

        Open page 51 in a popup window measuring 400 by 300 pixels:

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            typolink.parameter = 51 400x300

        Open page 51 in a popup window measuring 400 by 300 pixels. Do
        not make the window resizable and show the location bar:

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            typolink.parameter = 51 400x300:resizable=0,location=1

    3.  Class

        The third value can be used to define a class name for the link tag.
        This class is inserted in the tag before any other value from the
        "ATagParams" property. Beware of conflicting class attributes. It's
        possible to use a dash (-) to skip this value when one wants to define
        a fourth value, but no class (see examples above).

    4.  Title

        The standard way of defining the title attribute of the link would
        be to use the :typoscript:`title` property or even the :typoscript:`ATagParams`
        property. However it can also be set in this fourth value, in which
        case it will override the other settings. Note that the title
        should be wrapped in double quotes (") if it contains blanks.

        ..  attention::
            When used from :typoscript:`parseFunc`, the value should not
            be defined explicitly, but imported like this:

            ..  code-block:: typoscript
                :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

                typolink.parameter.data = parameters : allParams

    5.  Additional parameters

        The fifth value adds parameters to the URL of a link to a page, like
        the :ref:`additionalParams <typolink-additionalparams>` property:

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            page.10.typolink.parameter = t3://page?uid=51 - - - &print=1

    6.  Relationship

        ..  versionadded:: 14.2
            :changelog: feature-99699-1772582400

        The sixth value sets the :html:`rel` attribute of the link. It
        overrides a :html:`rel` attribute from :typoscript:`ATagParams`.
        Enclose several values in double quotes:

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            page.10.typolink.parameter = https://example.org/ - - - - "nofollow sponsored"

    7.  Download

        ..  versionadded:: 14.2
            :changelog: feature-100254-1742119200

        The seventh value sets the :html:`download` attribute of the link.
        The browser then downloads the file instead of opening it.

        *   With the value `true`, the attribute has no value. The browser
            uses the name of the file.
        *   Any other value is the file name for the download.

        ..  code-block:: typoscript
            :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

            page.10.typolink.parameter = t3://file?uid=42 - - - - - report.pdf

        which is converted to a link like this:

        ..  code-block:: html
            :caption: Example output

            <a href="/fileadmin/reports/annual-report-2026.pdf" download="report.pdf">


..  _typolink-forceabsoluteurl:

forceAbsoluteUrl
----------------

..  confval:: forceAbsoluteUrl
    :name: typolink-forceAbsoluteUrl
    :type: :ref:`boolean <data-type-boolean>`
    :default: :php:`false`

    Forces links to internal pages to be absolute, thus having a proper
    URL scheme and domain prepended.

    Additional sub-property: :ref:`forceAbsoluteUrl.scheme <typolink-forceabsoluteurl-scheme>`

..  note::
    If the option :ref:`config.forceAbsoluteUrls <setup-config-forceabsoluteurls>`
    is enabled, :ref:`forceAbsoluteUrl.scheme <typolink-forceabsoluteurl-scheme>` is overridden.


..  _typolink-forceabsoluteurl-scheme:

forceAbsoluteUrl.scheme
~~~~~~~~~~~~~~~~~~~~~~~

..  confval:: forceAbsoluteUrl.scheme
    :name: typolink-forceAbsoluteUrl-scheme
    :type: :ref:`string <data-type-string>`

    :Values: `http` / `https`
    :Default: `http`

    Defines the URL scheme to be used (https or http). http is the
    default value. Example:

    ..  literalinclude:: _codesnippets/_scheme.typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript


..  _typolink-title:

title
-----

..  confval:: title
    :name: typolink-title
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    Sets the title parameter of the A-tag.


..  _typolink-jswindow-params:

JSwindow\_params
----------------

..  confval:: JSwindow_params
    :name: typolink-JSwindow-params
    :type: :ref:`string <data-type-string>`

    Preset values for opening the window. This example lists almost all
    possible attributes:

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        page.10.typolink.JSwindow_params = status=1,menubar=1,scrollbars=1,resizable=1,location=1,directories=1,toolbar=1


..  _typolink-returnlast:

returnLast
----------

..  confval:: returnLast
    :name: typolink-returnLast
    :type: :ref:`string <data-type-string>`

    If set to "url", then it will return the URL of the link
    (:php:`$this->lastTypoLinkUrl`).

    If set to ``target``, it will return the target of the link.

    So, in these two cases you will not get the value wrapped but the URL
    or target value returned!

    If set to ``result``, it will return the json_encoded output of the
    internal ``LinkResult`` object.

    ..  literalinclude:: _returnLastResult.json
        :caption: Example output


..  _typolink-section:

section
-------

..  confval:: section
    :name: typolink-section
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    If this value is present, it's prepended with a "#" and placed after
    any internal URL to another page in TYPO3.

    This is used create a link, which jumps from one page directly the
    section on another page.

    The anchor of a content element is the letter `c` followed by its UID, for
    example `c123`. To link to a content element independently of its page,
    `link it as a record <https://docs.typo3.org/permalink/t3tsref:typolink-handler-record>`_.

    ..  deprecated:: 15.0
        :changelog: deprecation-111379-1794219680

        For a numeric value, TYPO3 adds the prefix `c`: `123` is rendered as
        `#c123`. This logs a deprecation. In TYPO3 v16.0, `123` will be
        rendered as `#123`. Set `c123` instead.


..  _typolink-atagparams:

ATagParams
----------

..  confval:: ATagParams
    :name: typolink-ATagParams
    :type: <A>-params / :ref:`stdWrap <stdwrap>`

    Additional parameters

    ..  rubric:: Example

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        page.10.typolink.ATagParams = class="board"


..  _typolink-linkaccessrestrictedpages:

linkAccessRestrictedPages
-------------------------

..  confval:: linkAccessRestrictedPages
    :name: typolink-linkAccessRestrictedPages
    :type: :ref:`boolean <data-type-boolean>`

    If set, typolinks pointing to access restricted pages will still link
    to the page even though the page cannot be accessed.


..  _typolink-userfunc:

userFunc
--------

..  confval:: userFunc
    :name: typolink-userFunc
    :type: :ref:`function name <data-type-function-name>`

    ..  important::

        ..  versionchanged:: 14.0

            PHP functions called via TypoScript **must** now use the PHP
            attribute :php:`#[AsAllowedCallable]`
            (:php:`TYPO3\CMS\Core\Attribute\AsAllowedCallable`).

    All of the :typoscript:`typolink` TypoScript configuration will be parsed
    and evaluated by the TYPO3 Core's :php:`LinkFactory->create()` method, and
    then passed on to the defined :typoscript:`userFunc` for further
    manipulation. The :typoscript:`userFunc` needs to return an object
    implementing the
    :php-short:`\TYPO3\CMS\Frontend\Typolink\LinkResultInterface`. The currently
    calculated typolink is passed as an argument to the `userFunc` as an object
    of the same type. This allows to return either an enriched link, or a
    completely new one.

    The detailed execution steps are:

    First, the :typoscript:`typolink` will be created as configured by the
    specified TypoScript. This will result in an object of Type
    :php-short:`\TYPO3\CMS\Frontend\Typolink\LinkResultInterface`. This
    immutable object receives all of the TypoScript :typoscript:`typolink`
    configuration as properties, and makes them available via corresponding
    getters. Then your custom :typoscript:`userFunc` is executed and receives
    the following arguments (delivered via
    :php:`$contentObjectRenderer->callUserFunction()`):

    `$content`
        This contains the object implementing
        :php-short:`\TYPO3\CMS\Frontend\Typolink\LinkResultInterface`. Inside
        your :php:`userFunc()` you can call for example:

        *   :php:`$content->getUrl()` to get the URL of a link,
        *   :php:`$content->getLinkText()` to get the text of your link
            (everything with the :html:`<a>...</a>` tag),
        *   :php:`$content->getLinkConfiguration()` for the array with all typolink configuration options,
        *   :php:`$content->getAttributes()` returns current anchor link attributes (like :typoscript:`typolink.additionalArguments`),
        *   :php:`$content->getType()` returns the kind of link that is operated on, like
            :php:`LinkService::TYPE_PAGE` (specific pages in your TYPO3 setup) or :php:`LinkService::TYPE_URL`
            for links to external pages.

        See the PHP definition of
        :php-short:`\TYPO3\CMS\Frontend\Typolink\LinkResultInterface` for the
        full list of getters.

        Since :php-short:`\TYPO3\CMS\Frontend\Typolink\LinkResultInterface` is
        an immutable object, you must use the methods :php:`withLinkText()`
        and/or :php:`withAttributes()` to create a new object variant, which at
        the end of your `userFunc` must be returned (see below for examples). In
        case you do not make any changes to the object, the function must return
        the original object.

    `$conf`
        Contains an array of the TypoScript configuration of your :typoscript:`userFunc` parameters.

    `$request`
        Contains the PSR-7 request object that allows you to operate on your
        current frontend environment and retrieve things like Site Settings,
        current Language, current URL, related
        :php-short:`\TYPO3\CMS\Frontend\ContentObject\ContentObjectRenderer`
        (:php:`$cObj`) and other aspects, see
        :ref:`TYPO3 request object <t3coreapi:typo3-request>`.

    See :ref:`Examples for typolink.userFunc <typolink-userfunc-examples>` for more details.

..  index:: typolink; Resource references
..  _typolink-resource-references:

Resource references
===================

..  todo: Move the link handler syntax to TYPO3 explained? It is also used in
    in the Fluid ViewHelpers etc

TYPO3 supports a modern and future-proof way of referencing resources using an
extensible and expressive syntax.

In order to understand the syntax, we will guide you through using a simple
page link.

`t3://page?uid=13&campaignCode=ABC123`

The syntax consists of three main parts, much like parts on an URL:

Syntax Namespace (`t3://`)
    The namespace is set to `t3://` to ensure the `LinkService` should be called
    to parse the URL. This value is fixed and mandatory.

Resource handler key (`page`)
    The resource handler key is a list of available handlers that TYPO3 can work
    with. At the time of writing these handlers are:

    -   :ref:`page <typolink-handler-page>`
    -   :ref:`file <typolink-handler-file>`
    -   :ref:`folder <typolink-handler-folder>`
    -   :ref:`url <typolink-handler-url>`
    -   :ref:`email <typolink-handler-email>`
    -   :ref:`record <typolink-handler-record>` (see :php:`\TYPO3\CMS\Core\LinkHandling\RecordLinkHandler`)
    -   :ref:`phone <typolink-handler-phone>` (see :php:`\TYPO3\CMS\Core\LinkHandling\TelephoneLinkHandler`)

    More keys can be added via :php:`$GLOBALS['TYPO3_CONF_VARS']['SYS']['linkHandler']` in
    an associative array where the key is the handler key and the value is a
    class implementing the LinkHandlerInterface.

Resource parameters (`?uid=13&campaignCode=ABC123`)
    These are the specific identification parameters that are used by any
    handler. Note that these may carry additional parameters in order to
    configure the behavior of any handler.


..  index::
    typolink; Link handler syntax
    Link handler

..  _typolink-handler-syntax:

Handler syntax
==============

..  index:: Link handler; page
..  _typolink-handler-page:

page
----

..  confval:: page
    :name: typolink-handler-page
    :type: :ref:`string <data-type-string>` of parameters
    :Implementation: :t3src:`core/Classes/LinkHandling/PageLinkHandler.php`
    :Example:  `t3://page?uid=42&type=3`

    The page identifier is a compound string based on several optional settings.

..  _typolink-handler-page-uid:

page.uid
~~~~~~~~

..  confval:: page.uid
    :name: typolink-handler-page-uid
    :type: :ref:`integer <data-type-integer>` / :ref:`string <data-type-string>`
    :Example:  `t3://page?uid=13`

    The UID (field `uid`) of a page record, or "current" to reference
    the current page.

    *   `t3://page?uid=13`
    *   `t3://page?uid=current`

..  _typolink-handler-page-alias:

page.alias
~~~~~~~~~~

..  confval:: page.alias
    :name: typolink-handler-page-alias
    :type: :ref:`string <data-type-string>`
    :Example: `t3://page?alias=myfunkyalias`

    The alias (field `alias`) of a page record (as an alternative to
    :ref:`page.uid <typolink-handler-page-uid>`).

..  _typolink-handler-page-type:

page.type
~~~~~~~~~

..  confval:: page.type
    :name: typolink-handler-page-type
    :type: :ref:`integer <data-type-integer>`
    :default: 0
    :Example: `t3://page?uid=13&type=3`

    The type (:ref:`Properties <setup-page-typenum>` property of the :ref:`PAGE object type in TypoScript <page>` top level
    object). `t3://page?uid=13&type=3` will reference page 13 in type 3.

..  _typolink-handler-page-parameters:

page.parameters
~~~~~~~~~~~~~~~

..  confval:: page.parameters
    :name: typolink-handler-page-parameters
    :type: :ref:`string <data-type-string>` of parameters
    :Example: `t3://page?uid=1313&my=param&will=get&added=here`

    String of parameters, prefixed with `&`, to be added to the URL.

..  _typolink-handler-page-fragment:

page.fragment
~~~~~~~~~~~~~

..  confval:: page.fragment
    :name: typolink-handler-page-fragment
    :type: :ref:`string <data-type-string>`
    :Example: `t3://page?uid=13&type=3#c123`

    The anchor or section to jump to. Must be prefixed with `#`.

    ..  versionchanged:: 15.0
        :changelog: breaking-111379-1794219680

        Before, a numeric fragment such as `#123` was a link to the content
        element with this UID. The upgrade wizard "Migrate links to content
        elements to record links" migrates such links. TYPO3 still renders
        `#123` as `#c123`, but this is deprecated and will be removed in
        TYPO3 v16.0.


..  index:: Link handler; file
..  _typolink-handler-file:

file
----

..  confval:: file
    :name: typolink-handler-file
    :type: :ref:`string <data-type-string>` of parameters
    :Implementation: :t3src:`core/Classes/LinkHandling/FileLinkHandler.php`
    :Example:  `t3://file?uid=13`

    Links to a file to download.

..  _typolink-handler-file-uid:

file.uid
~~~~~~~~

..  confval:: file.uid
    :name: typolink-handler-file-uid
    :type: :ref:`integer <data-type-integer>`
    :Example:  `t3://file?uid=13`

    The UID of a file within the file abstraction layer (FAL) database table
    `sys_file`.

..  _typolink-handler-file-identifier:

file.identifier
~~~~~~~~~~~~~~~

..  confval:: file.identifier
    :name: typolink-handler-file-identifier
    :type: :ref:`string <data-type-string>`
    :changed: 15.0 breaking-110361-1785715200
    :Example: `t3://file?identifier=fileadmin/path/myfile.jpg`

    The identifier of a file, consisting of the uid of the storage that contains
    the file and the path of the file in that storage, `<storage>:<path>`, or
    just a path (as in the example above). If it is just a path,
    TYPO3 uses the storage that contains the path, for example, the
    :path:`fileadmin/` storage in path `fileadmin/path/myfile.jpg`. If the file
    does not exist or its path is not in any storage, TYPO3 renders the link text only,
    or nothing if there is no link text.

    ..  versionchanged:: 15.0
        :changelog: breaking-110361-1785715200

        A path that is not in any storage is no longer resolved to default uid `0`
        storage. TYPO3 does not create a link for it.

    Examples:

    *    `t3://file?identifier=1:/path/myfile.jpg`
    *    `t3://file?identifier=fileadmin/path/myfile.jpg`

    ..  attention::
        :typoscript:`file` cannot resolve links to files in extensions.
        The files must lie in a storage and be accessible via the backend module
        :guilabel:`Media`.


..  index:: Link handler; folder
..  _typolink-handler-folder:

folder
------

..  confval:: folder
    :name: typolink-handler-folder
    :type: :ref:`string <data-type-string>` of parameters
    :Implementation: :t3src:`core/Classes/LinkHandling/FolderLinkHandler.php`
    :Example:  `t3://folder?storage=1&identifier=myfolder`

    Links to a folder.

..  _typolink-handler-folder-identifier:

folder.identifier
~~~~~~~~~~~~~~~~~

..  confval:: folder.identifier
    :name: typolink-handler-folder-identifier
    :type: :ref:`string <data-type-string>`
    :Example:  `t3://folder?identifier=fileadmin`

    The identifier of a given folder.

..  _typolink-handler-folder-storage:

folder.storage
~~~~~~~~~~~~~~

..  confval:: folder.storage
    :name: typolink-handler-folder-storage
    :type: :ref:`string <data-type-string>`
    :Example: `t3://folder?storage=1&identifier=myfolder`
    :default: 0

    The file abstraction layer (FAL) storage UID to the given folder.

..  index:: Link handler; email
..  _typolink-handler-email:

email
-----

..  confval:: email
    :name: typolink-handler-email
    :type: :ref:`string <data-type-string>` of parameters
    :Implementation: :t3src:`core/Classes/LinkHandling/EmailLinkHandler.php`
    :Example:  `t3://email?email=mailto:user@example.org`

    Mail address to be used, prefixed with `mailto:`

..  index:: Link handler; url
..  _typolink-handler-url:

url
---

..  confval:: url
    :name: typolink-handler-url
    :type: :ref:`string <data-type-string>` of parameters
    :Implementation: :t3src:`core/Classes/LinkHandling/EmailLinkHandler.php`
    :Example:  `t3://url?url=example.org`

    URL to be used, if no scheme is used
    :php:`$GLOBALS['TYPO3_CONF_VARS']['SYS']['defaultScheme']` is prefixed
    automatically. The schemes `javascript:` and `data:` are forbidden for
    security reasons and result in an empty url.

    Query parameters have to be URL-encoded.

    Examples:

    *   `t3://url?url=example.org`
    *   `t3://url?url=https://example.org`
    *   `t3://url?url=https://example.org%26parameter=value`

..  index:: Link handler; record
..  _typolink-handler-record:

record
------

..  confval:: record
    :name: typolink-handler-record
    :type: :ref:`string <data-type-string>` of parameters
    :Implementation: :t3src:`core/Classes/LinkHandling/RecordLinkHandler.php`
    :Example: `t3://record?identifier=content&uid=123`

    Can be used to link to a record of a certain table. See also the
    :ref:`Record link tutorial in TYPO3 Explained
    <t3coreapi:TableRecordLinkBrowserTutorials>`.

    Parameters :ref:`record.identifier <typolink-handler-record-identifier>` and
    :ref:`record.uid <typolink-handler-record-uid>` are mandatory for this link
    handler.

..  _typolink-handler-record-identifier:

record.identifier
~~~~~~~~~~~~~~~~~

..  confval:: record.identifier
    :name: typolink-handler-record-identifier
    :type: :ref:`string <data-type-string>`

    The (individual) identifier of the link building configuration to be used.

    The same identifier is used as key in the TypoScript configuration of
    the frontend rendering: :ref:`Properties of 'config' <setup-config-recordlinks>` and the :ref:`TSconfig
    backend link handler configuration <pagetcemaintables-linkhandler>`

    TYPO3 defines the identifier `content` for links to content elements.

..  _typolink-handler-record-uid:

record.uid
~~~~~~~~~~

..  confval:: record.uid
    :name: typolink-handler-record-uid
    :type: :ref:`integer <data-type-integer>`

    The UID of the referenced record to be linked.

..  _typolink-handler-record-pageuid:

record.pageUid
~~~~~~~~~~~~~~

..  confval:: record.pageUid
    :name: typolink-handler-record-pageUid
    :type: :ref:`integer <data-type-integer>`
    :Example: `t3://record?identifier=content&uid=123&pageUid=20`

    ..  versionadded:: 15.0
        :changelog: breaking-111379-1794219680

        Before, a parameter with this name was added to the URL.

    The UID of the page that displays the record. Use it, for example, for a
    content element that another page displays with the content element
    "Insert Records". This parameter is optional and takes precedence over the
    page set in
    `config.recordLinks <https://docs.typo3.org/permalink/t3tsref:confval-config-recordlinks>`_.

    The link browser cannot set this parameter. Add it to the link by hand.
    The link browser keeps it when the link is edited.


..  index:: Link handler; url
..  _typolink-handler-phone:

phone
-----

..  confval:: phone
    :name: typolink-handler-phone
    :type: :ref:`string <data-type-string>` of parameters
    :Implementation: :t3src:`core/Classes/LinkHandling/TelephoneLinkHandler.php`
    :Example:  `t3://phone?phone=tel:+4912345678`

    This link handler sets links to phone numbers using the `tel:` protocol.

..  _typolink-examples:

Examples
========

Create a link to page with uid 2:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    page.20 = TEXT
    page.20.value = anchor text
    page.20.typolink.parameter = 2

Output:

..  code-block:: html
    :caption: Example output

    <a href="/somepage">anchor text</a>

Just display the URL:

..  code-block:: typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

    page.30 = TEXT
    page.30.typolink.parameter = 2
    page.30.typolink.returnLast = url

Output:

..  code-block:: text
    :caption: Example output

    /somepage


..  _typolink-link-handler:
..  _link-handler:

Using link handlers
===================

See :ref:`Link handler documentation in "TYPO3 Explained" <t3coreapi:linkhandler>`.
