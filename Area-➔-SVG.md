I want to go from an object like:

```
[
{
  id: 1,
  image: 'base.svg',
  contains: [
    {
      id: 2,
      position: { x: 50, y: 50 },
      size: { width: 35, height: 35 }
    },
    {
      id: 3,
      position: { x: 150, y: 150 },
      size: { width: 40, height: 40 }
    }
  ]
},
{
  id: 2,
  image: 'kitchen.svg'
},
{
  id: 3,
  image: 'den.svg',
  contains: [ {
    id: 4,
    position: { x: 25, y: 25 },
    size: { width: 10, height: 10 }
  } ]
},
{
  id: 4,
  image: 'tv.svg'
}
]
```

To a set of pages like:

`/areas/1`:

```
<html><body>
<object data='/areas/1.svg' />
</body></html>
```

`/areas/1.svg`:

```
<svg>
  <!-- Contents of base.svg -->
  <a xlink:href='/areas/2'>
    <image x='50' y='50' width='35' height='35' xlink:href='/areas/2.svg' />
  </a>
  <a xlink:href='/areas/3'>
    <image x='150' y='150' width='45' height='45' xlink:href='/areas/3.svg' />
  </a>
</svg>
```

`/areas/2.svg`: `kitchen.svg`

`/areas/3.svg`:

```
<svg>
  <!-- Contents of den.svg -->
  <a xlink:href='/areas/4'>
    <image x='25' y='25' width='10' height='10' xlink:href='/areas/4.svg' />
  </a>
</svg>
```

`/areas/4.svg`: `tv.svg`