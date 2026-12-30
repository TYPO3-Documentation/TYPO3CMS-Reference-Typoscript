..  include:: /Includes.rst.txt
..  index:: GIFBUILDER; TEXT
..  _gifbuilder-text:

====
TEXT
====

..  confval:: TEXT
    :name: gifbuilder-text
    :type: :ref:`GIFBUILDER object <gifbuilder-object-names>`

    Renders a text.

..  _gifbuilder-text-properties:

Properties
==========

..  contents::
    :local:


..  _gifbuilder-text-align:

align
-----

..  confval:: align
    :name: gifbuilder-text-align
    :type: align / :ref:`stdWrap <stdwrap>`
    :default: left

    The alignment of the :ref:`text <gifbuilder-text-text>`.

    Possible values:

    *   :typoscript:`left`
    *   :typoscript:`center`
    *   :typoscript:`right`

..  _data-type-degree:
..  _gifbuilder-text-angle:

angle
-----

..  confval:: angle
    :name: gifbuilder-text-angle
    :type: :ref:`integer <data-type-integer>`
    :default: 0
    :Range: -90 to 90

    The rotation degree of the :ref:`text <gifbuilder-text-text>`.

    ..  note::
        The angle is not available, if :ref:`spacing <gifbuilder-text-spacing>`
        / :ref:`wordSpacing <gifbuilder-text-wordspacing>` is set.


..  _gifbuilder-text-antialias:

antiAlias
---------

..  confval:: antiAlias
    :name: gifbuilder-text-antiAlias
    :type: :ref:`boolean <data-type-boolean>`
    :default: 1 (true)

    The FreeType antialiasing.

    ..  note::
        This option is not available, if
        :ref:`niceText <gifbuilder-text-nicetext>` is enabled.

        Setting this option to `0` will not work, if
        :ref:`fontColor <gifbuilder-text-fontcolor>` is set to black (or #000000).


..  _gifbuilder-text-breakspace:

breakSpace
----------

..  confval:: breakSpace
    :name: gifbuilder-text-breakSpace
    :type: float
    :default: 1.0

    Defines a value that is multiplied by the line height of the current
    element.


..  _gifbuilder-text-breakwidth:

breakWidth
----------

..  confval:: breakWidth
    :name: gifbuilder-text-breakWidth
    :type: :ref:`integer <data-type-integer>` / :ref:`stdWrap <stdwrap>`

    Defines the maximum width for an object, overlapping elements will
    force an automatic line break.


..  _gifbuilder-text-donotstriphtml:

doNotStripHTML
--------------

..  confval:: doNotStripHTML
    :name: gifbuilder-text-doNotStripHTML
    :type: :ref:`boolean <data-type-boolean>`
    :default: 0 (false)

    If set, HTML tags inserted in the :ref:`text <gifbuilder-text-text>` are
    **not** removed. Any other HTML code will be removed by default!


..  _gifbuilder-text-emboss:

emboss
------

..  confval:: emboss
    :name: gifbuilder-text-emboss
    :type: GIFBUILDER object :ref:`->EMBOSS <gifbuilder-emboss>`


..  _gifbuilder-text-fontcolor:

fontColor
---------

..  confval:: fontColor
    :name: gifbuilder-text-fontColor
    :type: :ref:`Colors in TypoScript GIFBUILDER <data-type-graphiccolor>` / :ref:`stdWrap <stdwrap>`
    :default: black

    The font color.


..  _gifbuilder-text-fontfile:

fontFile
--------

..  confval:: fontFile
    :name: gifbuilder-text-fontFile
    :type: :ref:`resource` <data-type-resource>` / :ref:`stdWrap <stdwrap>`
    :default: Nimbus (Arial clone)

    The font face (TrueType :file:`*.ttf` and OpenType :file:`*.otf` fonts can be
    used).


..  _gifbuilder-text-fontsize:

fontSize
--------

..  confval:: fontSize
    :name: gifbuilder-text-fontSize
    :type: :ref:`positive integer <data-type-positive-integer>` / :ref:`stdWrap <stdwrap>`
    :default: 12

    The font size.


..  _gifbuilder-text-hide:

hide
----

..  confval:: hide
    :name: gifbuilder-text-hide
    :type: :ref:`boolean <data-type-boolean>` / :ref:`stdWrap <stdwrap>`
    :default: 0 (false)

    If this is true, the text is **not** printed.

    This feature may be used, if you need a :ref:`SHADOW <gifbuilder-shadow>`
    object to base a shadow on the text, but do not want the text to be
    displayed.


..  _gifbuilder-text-iterations:

iterations
----------

..  confval:: iterations
    :name: gifbuilder-text-iterations
    :type: :ref:`positive integer <data-type-positive-integer>` / :ref:`stdWrap <stdwrap>`
    :default: 1

    How many times the :ref:`text <gifbuilder-text-text>` should be "printed"
    onto it self. This will add the effect of bold text.

    ..  note::
        This option is not available, if
        :ref:`niceText <gifbuilder-text-nicetext>` is enabled.


..  _gifbuilder-text-maxwidth:

maxWidth
--------

..  confval:: maxWidth
    :name: gifbuilder-text-maxWidth
    :type: :ref:`positive integer <data-type-positive-integer>` / :ref:`stdWrap <stdwrap>`

    Sets the maximum width in pixels, the :ref:`text <gifbuilder-text-text>`
    must be. Reduces the :ref:`fontSize <gifbuilder-text-fontsize>`, if the
    text does not fit within this width.

    Does not support setting alternative font sizes in
    :ref:`splitRendering <gifbuilder-text-splitrendering>` options.


..  _gifbuilder-text-nicetext:

niceText
--------

..  confval:: niceText
    :name: gifbuilder-text-niceText
    :type: :ref:`boolean <data-type-boolean>` / :ref:`stdWrap <stdwrap>`

    This is a very popular feature that helps to render small letters much nicer
    than the FreeType library can normally do. But it also loads the system
    very much!

    The principle of this function is to create a black/white image file in
    twice or more times the size of the actual image file and then print the
    text onto this in a scaled dimension. Afterwards GraphicsMagick/ImageMagick
    scales down the mask and masks the :ref:`fontColor <gifbuilder-text-fontcolor>` down on
    the original image file through the temporary mask.

    The fact that the font is actually rendered in the double size and
    scaled down adds a more homogeneous shape to the letters. Some fonts
    are more critical than others though. If you do not need the quality,
    then do not use the function.


..  _gifbuilder-text-nicetext-after:

after
~~~~~

..  confval:: niceText.after
    :name: gifbuilder-text-niceText-after

    GraphicsMagick/ImageMagick parameters after scale.


..  _gifbuilder-text-nicetext-before:

before
~~~~~~

..  confval:: niceText.before
    :name: gifbuilder-text-niceText-before

    GraphicsMagick/ImageMagick parameters before scale.


..  _gifbuilder-text-nicetext-scalefactor:

scaleFactor
~~~~~~~~~~~

..  confval:: niceText.scaleFactor
    :name: gifbuilder-text-niceText-scaleFactor
    :type: :ref:`integer <data-type-integer>` (2-5)

    The scaling factor.


..  _gifbuilder-text-nicetext-sharpen:

sharpen
~~~~~~~

..  confval:: niceText.sharpen
    :name: gifbuilder-text-niceText-sharpen
    :type: :ref:`integer <data-type-integer>` (0-99)

    The sharpen value for the mask (after scaling). This enables you to make the
    text crisper, if it is too blurred!


..  _gifbuilder-text-offset:

offset
------

..  confval:: offset
    :name: gifbuilder-text-offset
    :type: x,y :ref:`+calc <gifbuilder-calc>` / :ref:`stdWrap <stdwrap>`
    :default: 0,0

    The offset of the :ref:`text <gifbuilder-text-text>`.


..  _gifbuilder-text-outline:

outline
-------

..  confval:: outline
    :name: gifbuilder-text-outline
    :type: GIFBUILDER object :ref:`->OUTLINE <gifbuilder-outline>`


..  _gifbuilder-text-shadow:

shadow
------

..  confval:: shadow
    :name: gifbuilder-text-shadow
    :type: GIFBUILDER object :ref:`->SHADOW <gifbuilder-shadow>`


..  _gifbuilder-text-spacing:

spacing
-------

..  confval:: spacing
    :name: gifbuilder-text-spacing
    :type: :ref:`positive integer <data-type-positive-integer>` / :ref:`stdWrap <stdwrap>`
    :default: 0

    The pixel distance between letters. This may render ugly!


..  _gifbuilder-text-splitrendering:

splitRendering
--------------

..  confval:: splitRendering
    :name: gifbuilder-text-splitRendering
    :type: :ref:`integer <data-type-integer>` / *(array of keys)*

    Split the rendering of a string into separate processes with individual
    configurations. By this method a certain range of characters can be rendered
    with another font face or size. This is very useful if you want to use
    separate fonts for strings where you have latin characters combined with,
    for example, Japanese and there is a separate font file for each.

    You can also render keywords in another
    :ref:`font <gifbuilder-text-fontfile>` /
    :ref:`size <gifbuilder-text-fontsize>` /
    :ref:`color <gifbuilder-text-fontcolor>`.


..  _gifbuilder-text-splitrendering-array:

[array]
~~~~~~~

..  confval:: splitRendering.[array]
    :name: gifbuilder-text-splitRendering-array
    :type: :ref:`integer <data-type-integer>`

    With keyword being [charRange, highlightWord].

    *   **splitRendering.[array] = keyword** with keyword being
        [:ref:`charRange <gifbuilder-text-splitrendering-charrange>`,
        :ref:`highlightWord <gifbuilder-text-splitrendering-highlightword>`]

    *   **splitRendering.[array] {**

        *   **fontFile:** Alternative font file for this rendering.

        *   **fontSize:** Alternative font size for this rendering.

        *   **color:** Alternative color for this rendering, works *only*
            without :ref:`niceText <gifbuilder-text-nicetext>`.

        *   **xSpaceBefore:** x space before this part.

        *   **xSpaceAfter:** x space after this part.

        *   **ySpaceBefore:** y space before this part.

        *   **ySpaceAfter:** y space after this part.

        **}**

    ..  _gifbuilder-text-splitrendering-charrange:

    **Keyword: charRange**

    :typoscript:`splitRendering.[array].value` = Comma-separated list of
    character ranges (for example, :typoscript:`100-200`) given as Unicode
    character numbers. The list accepts optional starting and ending points,
    for example, :typoscript:`- 200` or :typoscript:`200 -` and single values,
    for example, :typoscript:`65, 66, 67`.

    ..  _gifbuilder-text-splitrendering-highlightword:

    **Keyword: highlightWord**

    :typoscript:`splitRendering.[array].value` = Word to highlight, makes a case
    sensitive search for this.

    **Limitations:**

    *   The pixel compensation values are not corrected for scale factor used
        with :ref:`niceText <gifbuilder-text-nicetext>`. Basically this means
        that when :typoscript:`niceText` is used, these values will have only
        the half effect.

    *   When word spacing is used the :typoscript:`highlightWord` mode does not
        work.

    *   The color override works only without :typoscript:`niceText`.

    **Example:**

    ..  literalinclude:: _array.typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript


..  _gifbuilder-text-splitrendering-compx:

compX
~~~~~

..  confval:: splitRendering.compX
    :name: gifbuilder-text-splitRendering-compX
    :type: :ref:`integer <data-type-integer>`

    Additional pixel space between parts, x direction.


..  _gifbuilder-text-splitrendering-compy:

compY
~~~~~

..  confval:: splitRendering.compY
    :name: gifbuilder-text-splitRendering-compY
    :type: :ref:`integer <data-type-integer>`

    Additional pixel space between parts, y direction.


..  _gifbuilder-text-text:

text
----

..  confval:: text
    :name: gifbuilder-text-text
    :type: :ref:`string <data-type-string>` / :ref:`stdWrap <stdwrap>`

    This is text on the image file. The item is rendered only, if this string is
    not empty.

    The :php:`$cObj->data` array is loaded with the page record, if, for
    example, the :typoscript:`GIFBUILDER` object is used in TypoScript.


..  _gifbuilder-text-textmaxlength:

textMaxLength
-------------

..  confval:: textMaxLength
    :name: gifbuilder-text-textMaxLength
    :type: :ref:`integer <data-type-integer>`
    :default: 100

    The maximum length of the :ref:`text <gifbuilder-text-text>`. This is just a
    natural break that prevents incidental rendering of very long texts!


..  _gifbuilder-text-wordspacing:

wordSpacing
-----------

..  confval:: wordSpacing
    :name: gifbuilder-text-wordSpacing
    :type: :ref:`positive integer <data-type-positive-integer>` / :ref:`stdWrap <stdwrap>`
    :default: :ref:`spacing <gifbuilder-text-spacing>` * 2

    The pixel distance between words.
