..  include:: /Includes.rst.txt
..  index:: Content objects; IMAGE_RESOURCE
..  _cobj-img-resource:

=============
IMG\_RESOURCE
=============

..  confval:: IMG_RESOURCE
    :name: cobj-img-resource
    :type: :ref:`cObject <data-type-cobject>`

    Returns the path of an image file, without an :html:`<img>` tag.

Objects of type IMG_RESOURCE returns a reference to an image, possibly
wrapped with :ref:`stdWrap <cobj-img-resource-stdwrap>`. It can be used, for example,
for putting background images in tables or
table rows or to import an image in your own include scripts.
Depending on your use case you might prefer using the cObject
:ref:`IMAGE <cobj-image>`, which creates a complete :html:`img` tag.

..  contents::
    :local:

..  _cobj-img-resource-properties:

Properties
==========

..  confval-menu::
    :exclude: cobj-img-resource
    :display: table
    :type:

..  _cobj-img-resource-cache:

cache
-----

..  confval:: cache
    :name: img-resource-cache
    :type: :ref:`cache <cache>`

    See :ref:`cache function description <cache>` for details.

..  _cobj-img-resource-file:

file
----

..  confval:: file
    :name: img-resource-file
    :type: :ref:`imgResource <data-type-imgresource>`

..  _cobj-img-resource-stdwrap:

stdWrap
-------

..  confval:: stdWrap
    :name: img-resource-stdWrap
    :type: :ref:`stdWrap <stdwrap>`
