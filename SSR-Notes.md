## Component Lifecycle changes

1. Initial page load split into page.svelte (route) and page.js (load)

> - see https://github.com/nisargbe/benable-ui/blob/master/src/server/profileLoad.js for example

> - Partial loading of data for profile/group on page load, rest of data loads in onMount

> - Redirects can now be done before component load, use that in a few places (see `throw redirect`)

2. Component render

> - All browser related code needs to be in either a `if (browser)` check or put in the onMount (generally preferred)
> - use the `return` of onMount instead of onDestroy so that onDestroy has access to onMount logic

## Store changes

- **No longer globally accessible**
- Accessed and set differently, needs to be initialized and can be initialized with default values
- Wrapped in a `setContext`
  - set per page
  - initialized in layout if needed globally
    - ideally limit these, unsure of performance implications
  - if `setContext` is not set and the store is called, locally it will show a `console.error`, in production it will not work properly but also not break the page rendering.

- Stores now initialized using helpers, see store/helpers.js
  - internals of store kept mostly the same

- see `allGroupRecsLoadedStore` for example of a svelte default store. May be nice to move to these eventually but not that important.

## Auth changes

- More similar to other stores now, access via store vs global `Auth.user()` method. 
- Cookie is used for SSR auth, otherwise remains the same
- Need to check both the parent cookie and session on load (SSR vs `goto`)
