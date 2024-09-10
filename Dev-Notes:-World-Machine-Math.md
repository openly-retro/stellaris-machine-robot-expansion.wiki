# Vanilla:

Terraform to Machine: 
| time | energy | minerals |
|------|--------|----------|
| 7200 (20 yrs) | 10000 | |

# MREC:

Decision - Terraform Machine to Auto-Machine:
| time | energy | minerals |
|------|--------|----------|
| 1800 (5 yrs)| 2000 | 2000 |

Decision - Terraform Standard World to Auto-Ecu with AP:
| time | energy | minerals |
|------|--------|----------|
| 3600 (10 yrs) | | 20000 |

## World Machine Origin

**Deploy Core (Standard world to Auto-Machine)**
| time | energy | minerals | alloys |
|------|--------|----------|--------|
| 3600 (10 yrs) | 5000 | |

**Restore Ruined World Machine**

Aggressive approach: 150 / 7.5/progress/mo = 600 days . 35 energy/mo = 700 energy

Standard approach: 150 / 5 progrss/mo = 900 days (2.5 yrs) . 20 energy/mo = 600 energy

**Manufacture Core**

-3x all research per "power level" (?)

| time | energy | minerals | alloys |
|------|--------|----------|--------|
| 1080 (3 yrs) | 5000 | | 1500 |

3 years = 36 months / 5000 energy = 138.8 energy/mo . 41.6 alloys/mo

### Summary: Time to Auto-World Machine

With AP : 9000 days (25 years), 12000 energy, 2000 minerals (because it goes from Machine world to Auto-Machine world)

With Origin : 13 years, 10000 energy, 1500 alloys


# Conversion/terraforming table

| World Tier | Type |
|----|----|
| T1 | Solid worlds |
| T2 | Machine World, Auto-Machine World |
| T3 | CPU/SER/ECU |


| Playstyle | From | To | Via | Conversion Time | Costs | Comment |
|----|----|----|----|----|----|----|
| Base | Solid World | Machine World (T2) | Terraform | 7200 | 10K E | Requires Machine World AP |
| WM AP | Machine World (T2) | Auto-Machine World | Decision | 720 | 2000 M 2000 E | done by XVCV |
| WM AP | Solid World or Auto-Machine World | T3 World | Decision | 3600 | 20K M | done by XVCV |
| WM AP | Auto-Machine World | Machine World (T2) | Terraform | 1800 | 2500 E | done by XVCV |
| WM AP | Auto-Machine World | T3 World | Terraform | 1800 | 2500 E | done by XVCV |
| WM AP | T3 World | T3 World | Terraform | 1800 | 2500 E | done by XVCV |
| WM AP | T3 World | Auto-Machine World | Terraform | 1800 | 2500 E | Requires Machine World AP |
| WM AP | Ringworld | Auto-Ringworld | Terraform | 7200 | 2500 E | done |
| WM AP | Auto-Ringworld | Ringworld | Terraform | ? | ? | TODO |
| Origin | Solid World | Auto-Machine World | Decision | 3600 | 1 WMC |
| Origin | Machine World (T2) | Auto-Machine World | Decision | 1800 | 1 WMC | TODO: Requires Machine World AP |
| Origin | Ruined Machine World | Auto-Machine World | Situation | 1800-3600 | 700 E | TODO: lengthen time, raise cost |
| Origin | Any Solid world | T3 World | Decision | ? | 1 WMC | TODO |
| Origin | Auto-Machine World | Machine World (T2) | Decision | ? | ? | TODO: Decommission Core, with Machine Worlds AP |
| Origin | Auto-Machine World | T3 World | Decision | ? | ? | TODO |
| Origin | T3 World | T3 World | Terraform | 1800 | 2500 E | TODO |
| Origin | T3 World | Auto-Machine World | Decision ? | 1800 | 2500 E | TODO: Machine World AP |
| Origin | Ringworld | Auto-Ringworld | Decision | ? | 1 WMC | TODO: Research project unlocks this |

T3 worlds can only be converted to other T3 types, or back to a Auto-Machine World, and THEN to whatever.
