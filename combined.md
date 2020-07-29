The `combined` branch merges the `contracts` ([wiki](https://github.com/lock3/gcc/wiki/contracts)) branch with the current work in progress modules implementation provided by upstream ([upstream wiki](https://gcc.gnu.org/wiki/cxx-modules)). New features for controlling how contracts interact with modules and how modules behave on their own have been added.

## Flags

In addition to flags provided by upstream and the `contracts` branch, additional flags are available for controlling how contracts interact with modules:

`-Wlong-distance-friends` Warn when friends are declared across module boundaries. (implied by `-Wall`)

Contract versioning:  
`-fcontract-versioning` Enable guarded template functions to be versioned in importers based on contract configuration. This implies a `[[versioned]]` attribute on all guarded template functions.

## Extensions

### Module access

In addition to the standard access levels, class members may have the `restrict` access level:  

    struct Foo {
      restrict:
        int bar;
    };

Inside the module owning the `Foo` type, `bar` can be used as if it were public. Any usage of `bar` outside its owning module are treated as errors.
