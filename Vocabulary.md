> The vocabulary is based on concepts taken from [Atomic Design](http://bradfrost.com/blog/post/atomic-web-design/). All the chemistry related nomenclature is taken from there, so please read that article if you want to know more about the specific meaning of the terms. After comparing the terms in Atomic Design with the ones described below, you might wonder why we use slightly different meanings for the same terms: the reason is that some concepts from Atomic Design do not have a one-to-one mapping with the concepts that we use.

- **Component**: A component is an _Atom_ level piece of UI that is implemented as a single React component or a set of tightly knit React components meant to be used together. Examples:
  - **Simple component**: [Button](https://klarna.github.io/ui/#Button)
  - **Complex component**: [Alert](https://klarna.github.io/ui/#Alert)

- **Composition**: A set of Components that play well (_Molecule_ level UI). Unlike a Component, a Composition is not implemented as a single or multiple part component: instead, it might be encoded in CSS so that position those components next to each other will result in special margins being applied that make the components play well together. Examples:
  - [Text label and text](http://klarna.github.io/ui/#Text/Text%20Labels)

- **Template**: An _Organism_ level UI implemented as a single React component that can be wrapped by a `Wrapper` component that sets the context for the Template (for example, by rendering it as a Dialog). Examples:
  - [Explanation template](https://klarna.github.io/ui/#Explanation)