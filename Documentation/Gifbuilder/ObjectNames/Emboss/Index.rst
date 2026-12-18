..  include:: /Includes.rst.txt
..  index:: GIFBUILDER; EMBOSS
..  _gifbuilder-emboss:

======
EMBOSS
======

..  confval:: EMBOSS
    :name: gifbuilder-emboss
    :type: :ref:`GIFBUILDER object <gifbuilder-object-names>`

    Makes a text look embossed, with two shadows in opposite directions.

The :typoscript:`EMBOSS` object uses two shadow offsets in opposite directions
and with different colors to create an effect of light cast onto an embossed
text.

..  _gifbuilder-emboss-properties:

Properties
==========

..  contents::
    :local:


..  _gifbuilder-emboss-blur:

blur
----

..  confval:: blur
    :name: gifbuilder-emboss-blur
    :type: :ref:`integer <data-type-integer>` (1-99) / :ref:`stdWrap <stdwrap>`

    Blurring of the shadow. Above 40 only values of 40, 50, 60, 70, 80, 90
    are relevant.


..  _gifbuilder-emboss-highcolor:

highColor
---------

..  confval:: highColor
    :name: gifbuilder-emboss-highColor
    :type: :ref:`Colors in TypoScript GIFBUILDER <data-type-graphiccolor>` / :ref:`stdWrap <stdwrap>`

    Upper border color.


..  _gifbuilder-emboss-intensity:

intensity
---------

..  confval:: intensity
    :name: gifbuilder-emboss-intensity
    :type: :ref:`integer <data-type-integer>` (0-100) / :ref:`stdWrap <stdwrap>`

    How "massive" the emboss is. This value can - if it has a high value
    combined with a blurred shadow - create a kind of soft-edged outline.


..  _gifbuilder-emboss-lowcolor:

lowColor
--------

..  confval:: lowColor
    :name: gifbuilder-emboss-lowColor
    :type: :ref:`Colors in TypoScript GIFBUILDER <data-type-graphiccolor>` / :ref:`stdWrap <stdwrap>`

    Lower border color.


..  _gifbuilder-emboss-opacity:

opacity
-------

..  confval:: opacity
    :name: gifbuilder-emboss-opacity
    :type: :ref:`integer <data-type-integer>` (1-100) / :ref:`stdWrap <stdwrap>`

    The degree to which the shadow conceals the background. Mathematically
    speaking: Opacity = Transparency^-1. For example, 100% opacity = 0%
    transparency.

    Only active with a value for :ref:`blur <gifbuilder-emboss-blur>`.


..  _gifbuilder-emboss-offset:

offset
------

..  confval:: offset
    :name: gifbuilder-emboss-offset
    :type: x,y / :ref:`stdWrap <stdwrap>`

    Offset of the emboss.


..  _gifbuilder-emboss-textobjnum:

textObjNum
----------

..  confval:: textObjNum
    :name: _gifbuilder-emboss-textObjNum
    :type: :ref:`positive integer <data-type-positive-integer>` / :ref:`stdWrap <stdwrap>`

    Must point to the :ref:`TEXT <gifbuilder-text>` object, if these
    :typoscript:`EMBOSS` properties are not properties to a TEXT object directly
    ("stand-alone emboss"). Then the emboss needs to know which TEXT object it
    should be an emboss of!

    If - on the other hand - the :typoscript:`EMBOSS` object is a property to a
    :ref:`TEXT <gifbuilder-text>` object, this property is not needed.
