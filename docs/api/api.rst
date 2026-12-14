.. _User API Doc:

.. currentmodule:: dnacentersdk

============
User API Doc
============




------------
DNACenterAPI
------------

The :class:`DNACenterAPI` class creates "connection objects" for working with the DNA Center APIs and hierarchically organizes the DNA Center APIs and their endpoints underneath these connection objects.


DNACenterAPI versions
=====================

Each supported version has its own page, with one page per API group and a
summary of all its methods.

.. toctree::
    :maxdepth: 1

    v3_1_6_0
    v3_1_3_0
    v2_3_7_9
    v2_3_7_6
    v2_3_5_3


DNACenterAPI Class
==================

.. autoclass:: DNACenterAPI()
    :members:

    .. automethod:: DNACenterAPI.__init__



.. _authentication:

authentication
--------------

.. autoclass:: dnacentersdk.api.authentication.Authentication()



.. _custom_caller:

custom_caller
-------------

.. autoclass:: dnacentersdk.api.custom_caller.CustomCaller()



.. _DNA Center Data Object:

DNA Center Data Object
======================


.. _MyDict:

MyDict
------

.. autoclass:: dnacentersdk.models.mydict.MyDict()
    :members:
    :exclude-members: get_dict, clear, fromkeys, pop, popitem, setdefault, update, values


.. _DownloadResponse:

DownloadResponse
----------------

.. autoclass:: dnacentersdk.restsession.DownloadResponse()
    :members:


.. _Exceptions:

Exceptions
==========

.. autoexception:: dnacentersdkException()
    :show-inheritance:
    :members:

.. autoexception:: AccessTokenError()
    :show-inheritance:
    :members:

.. autoexception:: VersionError()
    :show-inheritance:
    :members:

.. autoexception:: ApiError()
    :show-inheritance:
    :members:

.. autoexception:: RateLimitError()
    :show-inheritance:
    :members:

.. autoexception:: RateLimitWarning()
    :show-inheritance:
    :members:

.. autoexception:: MalformedRequest()
    :show-inheritance:
    :members:

.. autoexception:: DownloadFailure()
    :show-inheritance:
    :members:



*Copyright (c) 2019-2021 Cisco Systems.*
