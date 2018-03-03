## React Compiler

Prepack has an embedded React compiler that allows for various ahead-of-time optimizations to React applications, with the aim of improving runtime performance.

## How to use

To enable the React compiler, ensure that the `reactEnabled` option is passed to the Prepack CLI (`--reactEnabled`) or node entry point (`{ reactEnabled: true }`). 

## Configuring the compiler

There are other important configuration options related to the React compiler too:

- ### ReactElement output
  By default, the serialization output of ReactElements is to `create-element`.

  `create-element` output is the non-JSX form of `React.createElement(SomeComponent, props, ...children)`. Alternatively, the ReactElement output can be set to `jsx`, resulting in the a form of `<SomeComponent {...props}>{children}</SomeComponent/>`.
  
  This can be configured via the CLI using `--reactOutput=jsx` or the Node entry point `{ reactOutput: "jsx" }`.