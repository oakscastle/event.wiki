One aspect of the system is the capacity to create reservations. My ideal payment system is pay-what-you-will with the system providing the user with a "fair price". The question is how that price should be computed.

Potentially pertinent variables are:

* $A = {a_1, a_2, …, a_n}$: The set of reservable areas. For the purposes of this model, there are no composite areas, such as the Castle containing floors, or the floors containing rooms.
* $D = {d_i | d(a_i) = d_i; −1 ≤ d_i ≤ 1}$: The relative desirability of an area.
* $U = {u_i | 0 ≤ d_i ≤ 1}$: The percentage of a day the area is expected to be reserved.
* $t_b$: The break even cost per year.
* $c$: The base cost for a reservation per hour.
* $C = {c_i | c_i = c * d_i}$: The modified cost per hour for each area.
* $t_d = 24 * ∑ c_i * (u_i + 1)$: The estimated daily take.
* $t_y = t_d * 365.24$: The estimated yearly take.
* $p | p ≥ 0; t_y = t_b * (1 + p)$: The percentage of the estimated total which is profit.
