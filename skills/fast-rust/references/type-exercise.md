---
urls:
  - https://github.com/skyzh/type-exercise-in-rust
---

# Type Exercise

Shift runtime branching into compile-time structure when data representations and operations are known, using associated types, GATs, and declarative macros instead of monolithic enum dispatch trees.

## Patterns and Checks

- **Reciprocal abstractions**: pair owners and builders (or owned and borrowed views) with associated types that bind views to owners; keep associated type semantics stable to reduce signature churn.
- **GAT-based views**: unify fixed-width and borrowed views via a `RefItem<'a>` projection; decide explicitly which APIs are zero-copy views versus allocation/conversion boundaries.
- **Macro-driven dispatch**: generate repetitive type-to-representation mappings with declarative macros while keeping core algorithms, conversions, and invariants explicit and testable.

## Pitfalls

- Over-constraining lifetimes in `RefItem<'a>`, exploding trait bounds.
- Mixing enum dispatch with type dispatch, losing static type info while duplicating branches.
- Pushing GATs too deep in the type graph, driving up compile times.
- Assuming `Copy` on views: if you add a non-`Copy` view type, have the builder accept references instead of copying values.

## Example (validated with Rust)

```rust
use std::borrow::Cow;

trait Array {
    type Item;
    type RefItem<'a> where Self: 'a;
    type Builder: ArrayBuilder<Array = Self>;

    fn len(&self) -> usize;
    fn get(&self, idx: usize) -> Option<Self::RefItem<'_>>;
}

trait ArrayBuilder {
    type Array: Array;

    fn with_capacity(capacity: usize) -> Self;
    fn push(&mut self, item: Option<<Self::Array as Array>::RefItem<'_>>);
    fn finish(self) -> Self::Array;
}

struct I32Array(Vec<Option<i32>>);
struct I32ArrayBuilder(Vec<Option<i32>>);

impl Array for I32Array {
    type Item = i32;
    type RefItem<'a> = i32 where Self: 'a;
    type Builder = I32ArrayBuilder;
    fn len(&self) -> usize { self.0.len() }
    fn get(&self, idx: usize) -> Option<Self::RefItem<'_>> { self.0[idx] }
}

impl ArrayBuilder for I32ArrayBuilder {
    type Array = I32Array;
    fn with_capacity(n: usize) -> Self { Self(Vec::with_capacity(n)) }
    fn push(&mut self, item: Option<i32>) { self.0.push(item); }
    fn finish(self) -> I32Array { I32Array(self.0) }
}

struct StringArray(Vec<Option<String>>);
struct StringArrayBuilder(Vec<Option<String>>);

impl Array for StringArray {
    type Item = String;
    type RefItem<'a> = &'a str where Self: 'a;
    type Builder = StringArrayBuilder;
    fn len(&self) -> usize { self.0.len() }
    fn get(&self, idx: usize) -> Option<Self::RefItem<'_>> { self.0[idx].as_deref() }
}

impl ArrayBuilder for StringArrayBuilder {
    type Array = StringArray;
    fn with_capacity(n: usize) -> Self { Self(Vec::with_capacity(n)) }
    fn push(&mut self, item: Option<&str>) { self.0.push(item.map(str::to_owned)); }
    fn finish(self) -> StringArray { StringArray(self.0) }
}

fn build_array<A: Array>(items: &[Option<A::RefItem<'_>>]) -> A
where
    for<'a> A::RefItem<'a>: Copy,
{
    let mut b = A::Builder::with_capacity(items.len());
    for item in items { b.push(*item); }
    b.finish()
}

fn main() {
    let ints = build_array::<I32Array>(&[Some(1), Some(2), None, Some(4)]);
    assert_eq!((ints.len(), ints.get(1)), (4, Some(2)));

    let strs = build_array::<StringArray>(&[Some("a"), None, Some("b")]);
    assert_eq!((strs.len(), strs.get(2)), (3, Some("b")));
    let owned: Cow<'_, str> = strs.get(0).map(Cow::from).unwrap_or_default();
    assert_eq!(owned, "a");
}
```
