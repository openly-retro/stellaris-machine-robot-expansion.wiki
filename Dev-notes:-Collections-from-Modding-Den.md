Gladry
 — 
06/09/2024 9:15 PM
don't forget optimize_memory

TTFTCUTS (Gigastructures)
 — 
06/09/2024 9:18 PM
well it's a script value not a scripted_trigger or effect, so I don't think that's even usable there, but that's for very large effects or ones used at many different places, so they're only kept in one place in memory to reduce their impact on overall memory footprint at the cost of ruining error log entries about their contents (can't list the right line in script any more)

----

Shoobers
 — 
06/04/2024 8:49 AM
Yeah, you REALLY want to have a good grasp of math if you are going to work with factors.   The main takeaway is that 1.0 doesn't mean yes.  All factors are ratios.   If you have factor 20, it means they're 20x more likely to say yes than a 1, only providing there is a 1 factor in there.   If you have it set up as 20 100 and 5, it's 20/125, 100/125, and 5/125 chance
As for mtth factors, ALL factors that can affect the outcome are always applied multiplicatively
Have 20 .75s?  Your mtth is quartered 20 times. 
So 5000 quartered 20 times ends up as 16ish, not a negative value or clamped at 0 or 1

----
![image](https://github.com/openly-retro/stellaris-machine-robot-expansion/assets/3236094/64ff4b85-ef94-4345-a4e5-3a6cdd3c5400)
