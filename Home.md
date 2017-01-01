**HearthStone Scripting Language** is a custom made scripting language as a part of [hearthmod](http://hearthmod.com/) project.

Each card can contain one or more of the following **sections**, while each section can be only used once per card:

## Sections

* buff 
* battlecry
* defender
* properties
* spell_aoe
* spell
* attack
* attack_effect
* deathrattle
* secret

Sections contain specific subsections. Subsections specify all necessary options. 

    # Goldshire Footman
    {
    ".section attack" : {
        "code" : "
            hsl_attack($attacker, $defenders);
        ",

        "target" : "$minions"
    },

    ".section properties" : { 
        "all": [ "taunt" ]
    }
    }



