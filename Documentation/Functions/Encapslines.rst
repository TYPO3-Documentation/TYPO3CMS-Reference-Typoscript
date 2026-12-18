..  include:: /Includes.rst.txt
..  index::
    Functions; encapsLines
    encapsLines
..  _encapslines:

===========
encapsLines
===========

..  confval:: encapsLines
    :name: encapslines
    :type: :ref:`function <functions>`

    Processes a text line by line: it wraps each line in a tag, unless the
    line is already wrapped in one of the allowed tags.

This function is a sub-function of :ref:`stdWrap <stdwrap>` and can be used
like this:

..  literalinclude:: _codesnippets/_encapslines.typoscript
    :caption: EXT:my_extension/Configuration/Sets/Main/setup.typoscript


..  contents::
    :local:

..  _encapslines-properties:

Properties
==========

..  _encapslines-encapstaglist:

encapsTagList
-------------

..  confval:: encapsTagList
    :name: encapslines-encapsTagList
    :type: list of :ref:`string <data-type-string>`

    List of tags which qualify as encapsulating tags. Must be lowercase.

    ..  rubric:: Example

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        encapsTagList = div, p

    This setting will recognize the highlighted lines below as encapsulated lines:

    ..  code-block:: text
        :caption: Example input
        :emphasize-lines: 3,4

        First line of text
        Some <div>text</div>
        <p>Some text</p>
        <div>Some text</div>
        <B>Some text</B>


..  _encapslines-remaptag:

remapTag.[*tagname*]
--------------------

..  confval:: remapTag
    :name: encapslines-remapTag
    :type: array of :ref:`string <data-type-string>`

    Enter a new tag name here if you wish the tag name of any encapsulation
    to be unified to a single tag name.

    For instance, setting this value to :typoscript:`remapTag.P=DIV` would convert:

    ..  code-block:: html

        <p>Some text</p>
        <div>Some text</div>

    to :

    ..  code-block:: html

        <div>Some text</div>
        <div>Some text</div>

    ([*tagname*] is in uppercase.)


..  _encapslines-addattributes:

addAttributes.[*tagname*]
-------------------------

..  confval:: addAttributes
    :name: encapslines-addAttributes
    :type: array of :ref:`string <data-type-string>`
    :default: Always override/set the value of the attributes.

    Attributes to set in the encapsulation tag.

    ([*tagname*] is in uppercase.)

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        addAttributes.P.setOnly = exists

    exists
        This will set the value ONLY if the property does not already exist.

    blank
        This will set the value ONLY if the property does not already exist OR is
        blank ("").

    ..  rubric:: Example

    ..  literalinclude:: _codesnippets/_addAttributes.typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript


..  _encapslines-removewrapping:

removeWrapping
--------------

..  confval:: removeWrapping
    :name: encapslines-removeWrapping
    :type: :ref:`boolean <data-type-boolean>`

    If set, then all existing wrapping will be removed.

    This:

    ..  code-block:: text
        :caption: Example input

        First line of text
        Some <div>text</div>
        <p>Some text</p>
        <div>Some text</div>
        <b>Some text</b>

    becomes this:

    ..  code-block:: text
        :caption: Example output

        First line of text
        Some <div>text</div>
        Some text
        Some text
        <b>Some text</b>


..  _encapslines-wrapnonwrappedlines:

wrapNonWrappedLines
-------------------

..  confval:: wrapNonWrappedLines
    :name: encapslines-wrapNonWrappedLines
    :type: :ref:`wrap <data-type-wrap>`

    Wrapping for non-encapsulated lines

    ..  rubric:: Example

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        wrapNonWrappedLines = <p>|</p>

    This:

    ..  code-block:: html

        First line of text
        <p>Some text</p>

    becomes this:

    ..  code-block:: html

        <P>First line of text</P>
        <p>Some text</p>


..  _encapslines-innerstdwrap-all:

innerStdWrap\_all
-----------------

..  confval:: innerStdWrap_all
    :name: encapslines-innerStdWrap-all
    :type: :ref:`stdWrap <stdwrap>`

    Wraps the content inside all lines, whether they are encapsulated or
    not.


..  _encapslines-encapslinesstdwrap:

encapsLinesStdWrap.[*tagname*]
------------------------------

..  confval:: encapsLinesStdWrap
    :name: encapslines-encapsLinesStdWrap
    :type: array of :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    Wraps the content inside all encapsulated lines.

    ([*tagname*] is in uppercase.)


..  _encapslines-defaultalign:

defaultAlign
------------

..  confval:: defaultAlign
    :name: encapslines-defaultAlign
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    If set, this value is set as the default "align" value of the wrapping
    tags, both from :ref:`encapsTagList <encapslines-encapstaglist>` and
    :ref:`nonWrappedTag <encapslines-nonwrappedtag>`


..  _encapslines-nonwrappedtag:

nonWrappedTag
-------------

..  confval:: nonWrappedTag
    :name: encapslines-nonWrappedTag
    :type: :typoscript:`tagname`

    For all non-wrapped lines, you can set a tag here in which they
    should be wrapped. Example would be "p". This is an alternative to
    :typoscript:`wrapNonWrappedLines` and has the advantage that its attributes are
    set by :typoscript:`addAttributes` as well as :typoscript:`defaultAlign`.
    Thus you can match the wrapping tags used for non-wrapped and wrapped
    lines more easily.


..  _encapslines-examples:

Examples
========

..  _encapslines-examples-tag-used-encapsulate:

:html:`<p>` tag is used to encapsulate each line
------------------------------------------------

..  literalinclude:: _codesnippets/_encapsulate.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

This example shows how to handle content rendered by TYPO3 and
stylesheets where the :html:`<p>` tag is used to encapsulate each line.

Say, you have made this content with the rich text editor:

..  code-block:: none
    :caption: Example input

    This is line # 1

    [Above is an empty line!]
    <div style="text-align: right;">This line is right-aligned.</div>

After being processed by encapsLines with the above configuration, the
content looks like this:

..  code-block:: html
    :caption: Example output

    <p>This is line # 1 </p>
    <p>&nbsp;</p>
    <p>[Above is an empty line!] </p>
    <p style="text-align: right;">This line is right-aligned.</p>

Each line is nicely wrapped with :html:`<p>` tags. The line from the database
which was *already* wrapped (but in :html:`<div>` tags) has been converted to
:html:`<p>`, but keeps its alignment. Overall, notice that the rich text editor
ONLY stored the line which was in fact right-aligned - every other line from the
RTE was stored without any wrapping tags, so that the content in the database
remains as human readable as possible.


..  _encapslines-examples-advanced-example:

Advanced example
----------------

..  literalinclude:: _codesnippets/_advanced.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

This is an example of how to wrap the table field `tt_content.bodytext`
with :html:`<p>` tags, setting the line distances to regular space like that
generated by a :html:`<br>` tag, but staying compatible with the RTE features
such as assigning classes and alignment to paragraphs.
