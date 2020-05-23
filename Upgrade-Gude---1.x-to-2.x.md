PCR 2.0 recently went GA. Along with major internal changes, there were a few breaking API changes done.

## Internal Changes

* Moved to typescript
* Adding more unit tests
* Decoupled state logic into hooks
* Improved a11y
* and more...

## Breaking Changes

* `style` was **renamed** to `fill`

```diff
- <Checkbox style="fill" />
+ <Checkbox fill="fill" />
```

* `inputProps` has been **removed**, pass props directly to the component

```diff
- <Checkbox inputProps={{ tabIndex: 0 }} />
+ <Checkbox tabIndex={0} />
```

* Render prop has been **removed** on all controls. See [`Pretty` components for special customizations](https://github.com/atomicpages/pretty-checkbox-react/tree/master/src/factory).
* `svg`, `icon`, and `image` prop has been merged into a single `icon` prop

```diff
- <Checkox svg={<svg>...</svg>} />
+ <Checkox icon={<svg>...</svg>} />
```