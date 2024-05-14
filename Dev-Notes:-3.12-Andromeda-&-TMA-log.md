# Info / catch-all
## empire triggers
```
is_cyborg_empire = {
	owner_species = { has_trait = trait_cybernetic }
}

is_mechanical_empire = {
	OR = {
		owner_species = { has_trait = trait_mechanical }
		has_country_flag = synthetic_empire
	}
}

is_robot_empire = {
	OR = {
		owner_species = { has_trait = trait_mechanical }
		owner_species = { has_trait = trait_machine_unit }
		has_country_flag = synthetic_empire
		has_authority = auth_machine_intelligence
	}
}

is_individual_machine = {
	founder_species = {
		is_archetype = MACHINE
	}
	is_gestalt = no
}

is_machine_empire = {
	has_authority = auth_machine_intelligence
}

is_gestalt = {
	has_ethic = ethic_gestalt_consciousness
}

```
## Species
Species Archetype <- Species Classes <- Portrait set

Portrait set name does not seem to matter. Just that it references a valid species class.


# Testing

## Bio-Robot
1. Empire creation screen
2. Select Mechanical species, pick portrait
3. Continue creating empire
4. See error message about picking Mechanical species, because origin is required
5. Select either of the Mechanical origins
6. Start game
7. Assert leaders have Synth trait and pops have Mechanical trait

## AP Restrictions
|    AP Name              | Gestalt only |
|:------------------------|:-------------|
| Distributed Multikernel | Yes |
| Self-Assembling Colony Ship | Yes |
| Source Code Reprogramming | Yes |
| World-Machines | Yes |

