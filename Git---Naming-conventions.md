### **Branch names**

A branch is always lower cased and without spaces. instead of spaces a `-` is used. A branch is always prefixed with `hotfix/` or `feature/` depending on what the branch contains.

Examples: `hotfix/fixed-arrow-collision`, `feature/audio-system`

-----

### **File names**

All file names are in PascalCase and do not contain a `-` or `_`.

Examples: `PlayerMovement.cs`, `Main.unity`

-----

### **File prefixes**

Some files require a prefix to make it easier to indetify a certain asset.
Files normaly do not contain a `-` or `_` execpt for prefixes.

| Asset Type    | Prefix  | Example                                    |
| ------------- | --------| ------------------------------------------ |
| Material      | M_      | M_Concrete                                 |
| Texture       | T_      | T_GrassDiffuse                             |
| Static Mesh   | SM_     | SM_Rock                                    |
| Skeletal Mesh | SK_     | SK_PlayerCharacter                         |
| Particle System | P_      | P_Explosion                              |
| Sound         | S_      | S_AmbientWind                              |
| Animation     | Anim_   | Anim_Jump       