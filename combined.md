The `combined` branch merges the `contracts` ([wiki](https://github.com/lock3/gcc/wiki/contracts)) branch with the current work in progress modules implementation provided by upstream ([upstream wiki](https://gcc.gnu.org/wiki/cxx-modules)). New features for controlling how contracts interact with modules and how modules behave on their own have been added.

## Flags

In addition to flags provided by upstream and the `contracts` branch, additional flags are available for controlling how contracts interact with modules:

`-Wlong-distance-friends` Warn when friends are declared across module boundaries. (implied by `-Wall`)

Contract versioning:  
`-fcontract-versioning` Enable guarded template functions to be versioned in importers based on contract configuration. This implies a `[[versioned]]` attribute on all guarded template functions.

## Extensions

### Module access

In addition to the standard access levels, class members may have the `restrict` access level:  

```cpp
struct Foo {
  restrict:
    int bar;
};
```

Inside the module owning the `Foo` type, `bar` can be used as if it were public. Any usage of `bar` outside its owning module are treated as errors.

### Views

Views provide a way to restrict access to entities reachable but not explicitly `export` from outside of the owning/importing module.

```cpp
export module foo;

export struct Foo {
  int cat;
  int dog;
};
export struct Bar {
  int cat;
  int dog;
};
export namespace foons {
  struct Baz {
    int cat;
    int dog;
  };
}
```

```cpp
export module bar;
import foo;

// views can be made of types
export protected Foo permit cat; // only .cat is accessible
export protected Bar restrict cat; // only .dog is accessible
// or of namespaces
export protected foons permit; // empty permit list, everything is restricted
```

### Contract versioning

For contracts in a context where the concrete semantic may be reinterpreted (namely templates), the idea of contract versioning has been introduced. By default the original configuration set when compiling the module itself is always used for a template function, regardless of the current configuration of an importer. Using the `-fcontract-versioning` the default is changed to versioned, or the `[[versioned]]` attribute can be selectively applied for more granular control.

```cpp
// can be applied directly to function decl
export template<typename T>
[[versioned]] void foo1(T t) [[ pre: t > 0 ]] { }

// can be applied to a type, which implies it for all members
export template<typename T>
struct [[versioned]] FooT {
  void fn1(T t) [[ pre: t > 0 ]] { }
};

export template<typename S>
struct FooS {
  // or it can be applied to a specific member
  [[versioned]] void cat(S s) [[ pre: s > 0 ]] { }
  
  // not versioned
  void dog(S s) [[ pre: s > 0 ]] { }
};

// can also be applied to an entire namespace
namespace [[versioned]] foons {
  export template<typename T>
  void foo2(T t) [[ pre: t > 0 ]] { }

  // since foo3 is not a template it cannot be versioned
  // this is fine; foo3 will always have the module's contract configuration
  export void foo3(int n) [[ pre: n > 0 ]] { }
}
```
