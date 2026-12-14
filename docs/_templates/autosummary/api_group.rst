{%- set parts = module.split('.') -%}
{%- set version = parts[-2][1:].split('_')[:4] | join('.') -%}
.. _{{ parts[-1] }}_{{ parts[-2][1:] }}:

{{ (parts[-1] ~ ' (v' ~ version ~ ')') | escape | underline }}

.. autoclass:: {{ fullname }}()
