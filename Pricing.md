*Note: GitHub doesn't render math in markdown. You can also [view the pretty form of this page](http://dhappy.org/.../bin/markdown+mathjax/?markdown=https://rawgit.com/wiki/oakscastle/event/Pricing.md).*

One aspect of the system is the capacity to create reservations. My ideal payment system is pay-what-you-will with the system providing the user with a "fair price". The question is how that price should be computed.

Potentially pertinent variables are:

* $A = \\{a_1, a_2, …, a_n\\}$: the set of reservable areas. For the purposes of this model, there are no composite areas, such as the Castle containing floors, or the floors containing rooms
* $D = \\{d_i | d_i = d(a_i); d_i ∈ ℝ\\}$: the relative desirability of an area
* $U = \\{u_i | 0 ≤ u_i ≤ 1\\}$: the percentage of a day the area is expected to be reserved
* $t_b$: the break even cost per year
* $c_h$: the base cost for a reservation per hour
* $C = \\{c_i | c_i = c × (d_i + 1)\\}$: the modified cost per hour for each area
* $t_d = 24 × ∑ c_i × u_i$: the estimated daily take
* $t_y ≅ 365 × t_d$: the estimated yearly take
* $p | p ≥ 0; t_y = (1 + p)t_b$: the percentage of the total take which is profit

If 15 areas are reserved on average 5 hours a day with a 20% profit, and there's no differences in desirability:

* $n = 15$
* $u_i = 5 / 24$
* $d_i = 0$
* $t_d = 24 × ∑ c_i × u_i = 24 × ∑ 5c / 24 = 24 × 5 × nc / 24 = 5 × 15 × c = 75c$
* $t_y ≅ 365 × 75c = 27 375c$
* $c_h = t_y / 27 375 = (1 + 1 / 5)t_b / 27 375 = 2t_b / 45 625$

At a rate of \$5 per hour, the break even price would be \$91 250 with a 20% profit.

Ultimately, a system should be dynamically adjusting $d_i$ and $u_i$ based on how frequently an area is reserved.

I'd like to later add the quantity of previously reserved hours into the calculation, such that the price reduces with repeated usage.