..  include:: /Includes.rst.txt
..  index:: GIFBUILDER; EFFECT
..  _gifbuilder-effect:

======
EFFECT
======

..  confval:: EFFECT
    :name: gifbuilder-effect
    :type: :ref:`GIFBUILDER object <gifbuilder-object-names>`

    Applies one or more effects to the image, such as blur, sharpen, or
    gamma.

The :typoscript:`EFFECT` object allows to apply one or more of the
:ref:`following effects <gifbuilder-effect-effects>` to the image.

It has only one property: :typoscript:`value`.
:ref:`stdWrap <stdwrap>` is available for :typoscript:`value`.

..  _gifbuilder-effect-syntax:

Syntax
======

..  code-block:: none
    :caption: Syntax

    20 = EFFECT
    20.value = <effect>=<value> | <effect>=<value>

All effects are defined as the effect only or as an effect/value pair inside
:typoscript:`value`. Multiple effects or effect/value pairs are separated by
:typoscript:`|`.

..  _gifbuilder-effect-example:

Example
=======

..  literalinclude:: _effect.typoscript
    :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

..  _gifbuilder-effect-effects:

Effects
=======

..  contents::
    :local:

..  _gifbuilder-effect-blur:

blur
----

..  confval:: blur
    :name: gifbuilder-effect-blur
    :type: :ref:`integer <data-type-integer>` (1-99)
    :default: 1

    Blurs the edges inside the image.

    TYPO3 raises a value below `1` to `1`, so `blur=0` still blurs the image
    slightly. Remove the effect to turn it off.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = blur=10


..  _gifbuilder-effect-charcoal:

charcoal
--------

..  confval:: charcoal
    :name: gifbuilder-effect-charcoal
    :type: :ref:`integer <data-type-integer>` (1-5)
    :default: 1

    Makes the image look as if it has been drawn with charcoal and defines
    the intensity of that effect.

    TYPO3 raises a value below `1` to `1`, so `charcoal=0` still changes the
    image. Remove the effect to turn it off.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = charcoal=5


..  _gifbuilder-effect-colors:

colors
------

..  confval:: colors
    :name: gifbuilder-effect-colors
    :type: :ref:`integer <data-type-integer>` (2-255)

    Defines the number of different colors to use in the image.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = colors=100


..  _gifbuilder-effect-edge:

edge
----

..  confval:: edge
    :name: gifbuilder-effect-edge

    Detects edges within an image. Flat areas become black, and edges show up
    as lines in their original color. The effect takes no value.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = edge


..  _gifbuilder-effect-emboss:

emboss
------

..  confval:: emboss
    :name: gifbuilder-effect-emboss

    Creates a relief effect: Creates highlights or shadows that replace
    light and dark boundaries in the image.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = emboss


..  _gifbuilder-effect-flip:

flip
----

..  confval:: flip
    :name: gifbuilder-effect-flip

    Vertical flipping.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = flip


..  _gifbuilder-effect-flop:

flop
----

..  confval:: flop
    :name: gifbuilder-effect-flop

    Horizontal flipping.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = flop


..  _gifbuilder-effect-gamma:

gamma
-----

..  confval:: gamma
    :name: gifbuilder-effect-gamma
    :type: double (0.1 - 10.0)
    :default: 0.1

    Sets the `gamma <https://en.wikipedia.org/wiki/Gamma_correction>`__ value.

    A value below `1.0` makes the image darker, and a value above `1.0` makes
    it brighter. `1.0` does not change the image. Always set a value: without
    one, TYPO3 uses `0.1`, and the image becomes very dark.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = gamma=1.3


..  _gifbuilder-effect-gray:

gray
----

..  confval:: gray
    :name: gifbuilder-effect-gray

    The image is converted to gray tones.

    **Example:**

    This gives the image a slight :ref:`wave <gifbuilder-effect-wave>` and
    renders it in gray.

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = wave=1,20 | gray


..  _gifbuilder-effect-invert:

invert
------

..  confval:: invert
    :name: gifbuilder-effect-invert

    Invert the colors.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = invert


..  _gifbuilder-effect-rotate:

rotate
------

..  confval:: rotate
    :name: gifbuilder-effect-rotate
    :type: :ref:`integer <data-type-integer>` (0-360)
    :default: 0

    Number of degrees for a clockwise rotation.

    Image dimensions will grow if needed, so that nothing is cut off from
    the original image.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = rotate=180


..  _gifbuilder-effect-sharpen:

sharpen
-------

..  confval:: sharpen
    :name: gifbuilder-effect-sharpen
    :type: :ref:`integer <data-type-integer>` (0-99)
    :default: 0

    Sharpens the edges inside the image.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = sharpen=12


..  _gifbuilder-effect-shear:

shear
-----

..  confval:: shear
    :name: gifbuilder-effect-shear
    :type: :ref:`integer <data-type-integer>` (-85 - 85)
    :default: 0

    Number of degrees for a horizontal shearing. Horizontal shearing
    slides one edge of the image along the X axis, creating a
    parallelogram. Provide an integer between -85 and 85 for the number
    of degrees.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = shear=-30


..  _gifbuilder-effect-solarize:

solarize
--------

..  confval:: solarize
    :name: gifbuilder-effect-solarize
    :type: :ref:`integer <data-type-integer>` (0-99)
    :default: 0

    Color reduction, "burning" the brightest colors black. The brighter the
    color, the darker the solarized color is. This happens in photography when
    chemical film is over exposed.

    The value sets the grayscale level above which the color is negated.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = solarize=15


..  _gifbuilder-effect-swirl:

swirl
-----

..  confval:: swirl
    :name: gifbuilder-effect-swirl
    :type: :ref:`integer <data-type-integer>` (-720 - 720)
    :default: 0

    The image is swirled or spun from its center.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = swirl=200


..  _gifbuilder-effect-wave:

wave
----

..  confval:: wave
    :name: gifbuilder-effect-wave
    :type: integer,integer (0-99, 1-99)
    :default: 0,30

    Provide values for the amplitude and the length of a wave, separated by
    comma. All horizontal edges in the image will then be transformed by a wave
    with the given amplitude and length.

    With the amplitude `0`, the image does not change.

    **Example:**

    ..  code-block:: typoscript
        :caption: EXT:my_sitepackage/Configuration/Sets/Main/setup.typoscript

        20 = EFFECT
        20.value = wave=1,20
