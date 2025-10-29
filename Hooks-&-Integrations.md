Cannons works together with other plugins:

- Movecraft support to have ships with cannons
- Vault to allow prices for cannons buying cannons
- Allows to define cannon schematics with WorldEdit
- Hooks for [custom block handling](https://github.com/Intybyte/Cannons/wiki/Custom-block-schematics)

## Movecraft

Other than allowing cannons to move properly we also define a custom tag usable in your `.craft` files:

```yml
maxCannons:
    <cannonName>: <quantity>
```

Example:

```yml
maxCannons:
    6 inch: N1 # only one allowed
    Basic cannon: 0.01 # one per hundred blocks
```



