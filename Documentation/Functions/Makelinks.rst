..  include:: /Includes.rst.txt
..  index:: Functions; makelinks
..  _makelinks:

=========
makelinks
=========

..  confval:: makelinks
    :name: makelinks
    :type: :ref:`function <functions>`

    Turns web addresses and email addresses in a text into links.

:typoscript:`makelinks` substitutes all appearances of web addresses or mail links
with a real link tag. Web addresses and mail links must be contained in
the text in the following form:

..  code-block:: none

    https://example.org

    mailto:name@example.org


..  contents::
    :local:

..  index:: makelinks; Properties
..  _makelinks-properties:

Properties
==========

..  _makelinks-http:

http
----

Substitutes all external web addresses with a link tag so they are displayed
as a link.

Can handle links of the form:

..  code-block:: none

    https://example.org
    http://example.org


..  _makelinks-http-exttarget:

http.extTarget
~~~~~~~~~~~~~~

..  confval:: http.extTarget
    :name: makelinks-http-extTarget
    :type: :ref:`string <data-type-string>`
    :default: \_top

    The target of the link.


..  _makelinks-http-wrap:

http.wrap
~~~~~~~~~

..  confval:: http.wrap
    :name: makelinks-http-wrap
    :type: :ref:`Wrap <data-type-wrap>` / :ref:`stdWrap <stdwrap>`

    Wrap around the link.

..  _makelinks-http-atagbeforewrap:

http.ATagBeforeWrap
~~~~~~~~~~~~~~~~~~~

..  confval:: http.ATagBeforeWrap
    :name: makelinks-http-ATagBeforeWrap
    :type: :ref:`boolean <data-type-boolean>`
    :default: 0

    If set, the link is first wrapped with :typoscript:`http.wrap` and then the
    :html:`<a>` tag.


..  _makelinks-http-keep:

http.keep
~~~~~~~~~

..  confval:: http.keep
    :name: makelinks-http-keep
    :type: list: "scheme","path","query"

    As default the link-text will be the full domain-name of the link.

    ..  rubric:: Examples

    With the URL :samp:`https://example.org/test/doc.php?id=3` in our text we will
    get the following results:

    ..  literalinclude:: _keep.typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

..  _makelinks-http-atagparams:

http.ATagParams
~~~~~~~~~~~~~~~

..  confval:: http.ATagParams
    :name: makelinks-http-ATagParams
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    Additional parameters

    ..  rubric:: Examples

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        http.ATagParams = class="board"

..  _makelinks-mailto:

mailto
------

Substitutes all appearances of mail addresses
with a link tag. Mail addresses must be contained in
the text in the following form:

..  code-block:: none

    mailto:name@example.org

..  _makelinks-mailto-wrap:

mailto.wrap
~~~~~~~~~~~

..  confval:: mailto.wrap
    :name: makelinks-mailto.wrap
    :type: :ref:`Wrap <data-type-wrap>` / :ref:`stdWrap <stdwrap>`

    Wrap around the link.

..  _makelinks-mailto-atagbeforewrap:

mailto.ATagBeforeWrap
~~~~~~~~~~~~~~~~~~~~~

..  confval:: mailto.ATagBeforeWrap
    :name: makelinks-mailto.ATagBeforeWrap
    :type: :ref:`boolean <data-type-boolean>`
    :default: 0

    If set, the link is first wrapped with mailto :typoscript:`wrap` and then the
    :html:`<a>` tag.


..  _makelinks-mailto-atagparams:

mailto.ATagParams
~~~~~~~~~~~~~~~~~

..  confval:: mailto.ATagParams
    :name: makelinks-mailto.ATagParams
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    Additional parameters

    ..  rubric:: Examples

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        mailto.ATagParams = class="board"
