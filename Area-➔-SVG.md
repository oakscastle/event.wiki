I want to go from an object like:

```
[
{
  id: 1,
  image: 'base.svg',
  contains: [ 2, 3 ]
},
{
  id: 2,
  image: 'kitchen.svg',
  position: { x: 50, y: 50 },
  size: { width: 35, height: 35 }
},
{
  id: 3,
  image: 'den.svg',
  position: { x: 150, y: 150 },
  size: { width: 40, height: 40 },
  contains: [ 4 ]
},
{
  id: 4,
  image: 'tv.svg',
  position: { x: 50, y: 50 },
  size: { width: 10, height: 10 }
}
]
```

To a page like:

```
<html><body>
<svg>
  <!-- Contents of base.svg -->
  <a xlink:href='/areas/2'>
    <svg x='50' y='50' width='35' height='35'>
      <!-- Contents of kitchen.svg -->
    </svg>
  </a>
  <a xlink:href='/areas/3'>
    <svg x='150' y='150' width='45' height='45'>
      <!-- Contents of den.svg -->
      <a xlink:href='/areas/3'>
        <svg x='50' y='50' width='10' height='10'>
          <!-- Contents of tv.svg -->
        </svg>
      </a>
    </svg>
  </a>
</svg>
</body></html>
```