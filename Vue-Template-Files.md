1. the order of definitions in a vue component should be
```html
<template></template>

<script>
// imports

// your code

export default {
    name
    extends
    mixins
    components
    vModel
    props
    data
    computed
    created
    mounted
    methods
    watch
    events
    render
}
</script>

<style></style>
```

Every component should adhere to this convention.

2. **In vue template**
  * Every property should be quoted. Use only double quote, `"`, to quote the property.
  * There should be no space between `propName`, `=` and `propValue`.
    eg. `<x-button @click="save">Save</x-button>` is correct, 
    while `<x-button @click = "save">Save</x-button>` is **not** correct.
  * Always use shorthand for `v-bind:` and `v-on:`, so instead of `v-bind:color="color"` use `:color="color"`, and instead of `v-on:click="save"` use `@click="save"`.
  * If there are many props (> 2-3), separate them by new line.
    eg. instead of
    ```html
    <suggest item="Stores" multiple size="small" v-model="filters.storeId"@change="handleFilterChange">
    </suggest>
    ```
    use this
    ```html
    <suggest
        item="Stores"
        multiple
        size="small"
        v-model="filters.storeId"
        @change="handleFilterChange">
    </suggest>
    ```