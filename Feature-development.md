## Feature branches

We do use feature branches for specific cases; these should be short lived however, to avoid issues in keeping feature and development branches synchronised. The general rule is that the development branch should regularly be merged back into the feature branch to keep it current. 

When the feature is complete, create a PR to merge the entire branch into develop, even though the individual commits have been PR'd into the feature branch. This is for consistency, to comply with branch protection rules, and to ensure visibility of changes.

## Feature flags

**packages/config/src/config.ts**
```
declare const FEATURE_PACK_VARIANTS: boolean;

...

  FEATURE_PACK_VARIANTS:
    typeof FEATURE_PACK_VARIANTS === 'undefined'
      ? false
      : FEATURE_PACK_VARIANTS,
```