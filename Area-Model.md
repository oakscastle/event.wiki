An Area:

* has a globally unique `id`
* `contains` zero or more Areas
* has a `position` in the containing Area
* has a `size` in the containing Area
* has an `image` depiction

*This model assumes that an `Area` will have a single parent. For some types of `Reservations`, it may be useful to have both display and semantic trees. Also, some structures, like walls, may be a part of more than one `Area`.*