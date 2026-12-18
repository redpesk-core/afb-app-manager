# Resource bindings

Some bindings are like libraries for programs and
don't do anything by themselves and need some
extra elements, like a configuration, to run.

A typical example is the MODBUS binding. That binding
requires a configuration file describing connected
hardwares.

Because bindings and configurations are coming from
different sources and are developed by different
teams, there is a need for guidelines on how to assemble
them.

The redpesk framework gives flexibility on how to
implement such assembly. This document presents
the recommended solution(s) to solve the problem.

## Basic usage of a resource bindings

The resource bindings are bindings that are exported
to third parties. To achieve this the manifest file
must include the `provided-binding` declaration,
like in this example:

```yaml
targets:
  - target: main
    content:
      src: lib/extra-binding.so
      type: application/vnd.redpesk.resource
provided-binding:
  - name: extra
    value: lib/extra-binding.so
file-properties:
   - name: lib/extra-binding.so
     value: public
```

In this example, the resource binding `lib/extra-binding.so`
(a shared library) is exported under the name `extra`.
Note well that the provided binding must be exported
publicly using the file-properties section.

Such provided bindings can be imported by applications
by requiring it in the manifest. This is achieved by
adding `required-binding` to the target that requires it,
as in the below example:

```yaml
targets:
  - target: main
    content:
      src: .rpconfig/manifest.yml
      type: application/vnd.redpesk.service
    required-binding:
      - name: extra
        value: extern
```

In this example, the service imports the binding exported
as extra.

A resource binding with no further configuration than shown
here is run as a user binding and can only be used by bindings
of the same user. A resource binding installed platform-wide
(with the `urn:redpesk:permission::partner:scope-platform` permission)
can be used by bindings from all users and by other platform-wide
bindings.

## Using a resource binding with a config

When a service imports a binding and when that binding
expects a configuration specific to the service, the
service must provide a configuration.

This is done in two steps:

- tell to use a config file through manifest file 
- in that config file, tell the binding what is its configuration

Since version 12.2.4, the framework allows telling
what configuration files need to be loaded.
This is done using `required-config` at target level,
as in the below example:

```yaml
targets:
  - target: main
    content:
      src: .rpconfig/manifest.yml
      type: application/vnd.redpesk.service
    required-binding:
      - name: extra
        value: extern
    required-config:
      - etc/config-extra-common.yml
      - etc/config-extra-extra.yml
```

In this example, the service requires to load two configurations.

When more that one configuration is given, the configurations are
merged together to form the final configuration.

Such given configuration are equivalent to giving options on the
binder command lines. Then for setting the configuration of a binding
it is the afb-binder's option `--set`. Here is the manual extract of
this option:

```man
   -s, --set VALUE
       Set parameters values for APIs.  The  value  can  be  of  the  form
       [API]/[KEY]:JSON or {"API":{"KEY":JSON},...}
```

So as explained in the manual, the configuration file should look
like below:

```json
{
   "set": {
      "API": {
         ...
      }
   }
}
```

Here caution has to be taken because two types of bindings exist:

- when the binding dynamically creates APIs without using [afb_binding_t]({% chapter_link afb-binding-c.bindings-version-4-references.types-and-globals#the-type-afb_binding_t %})
  static description and when the API name depends of the configuration.
  In that case the API name is the basename of the binding library and must
  be used (example: if the binding is `lib/hello.so` then the API is `hello.so`).

- In other cases, this is the usual API name.


