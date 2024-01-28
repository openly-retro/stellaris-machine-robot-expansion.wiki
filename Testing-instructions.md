# Automated tests

There are some Python scripts that automatically generate script used in the mod's files.

1. Ensure pytest is installed in your system
2. From the mod root folder, run `pytest -vv .\mre_code_tools\`
3. All tests should pass

# Manual tests
## Loading the mod

- Stellaris launcher should not show <!> warning icon, for the version.
- Leader-making edict and core assembly edict are visible, if you have the Paragons DLC
- Mod settings edict is visible in edict menu

## Leader-making feature
All this is WIP.

**Expectations**

- UI should not have any "ERROR" graphics anywhere
- No gaps between trait icons
- All tooltips are filled out
- Traits requiring a subclass should show which subclass is required

**Instructions**

Start a not-ironman game with the Paragons and Synthetic Ascension DLCs.

1. console command: `skill 10` this will make all your leaders level 10
2. Open the leader assembly window via the edict
3. Select "scientist", "explorer"
4. Try assembling a skill lvl 10 leader with any destiny trait. Pick some other traits.
5. Assemble the leader and verify it was created with the traits & class that you picked

## World-machines

Planet blocker should not permit Auto-machine world decision to be started.

1. Start game, give self resources and `research_all_technologies`
2. Open homeworld, check that there is one blocker
2. Open homeworld, go to decision panel, choose Auto Machine World decision
3. It should not be possible to enact the decision

## Other features

TBD