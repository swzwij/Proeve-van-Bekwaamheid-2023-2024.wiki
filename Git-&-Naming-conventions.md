### **Branch names**

A branch is always lower cased and without spaces. instead of spaces a `-` is used. A branch is always prefixed with `hotfix/` or `feature/` depending on what the branch contains.

Examples: `hotfix/fixed-arrow-collision`, `feature/audio-system`

-----

### **Pull Request**

Pull requests are made when a feature is finished. When a pull request it made let the lead developer know that the pull request is made in the designated [discord channel](https://discord.com/channels/1206892352086741022/1206894689362513920). The lead dev will let you know in a thread of the message when the pull request has been reviewed or merged.

#### **Draft**

A pull request can be made before the feature is done if it is created as a draft. Creating a pull request early enables feedback before the feature is complete.

#### **Merge queue**

When multiple open pull requests could potentially conflict with one another, the lead developer will establish a merge queue. This queue determines the order in which pull requests will be merged, helping to minimize the risk of merge conflicts. The lead developer will communicate the merge queue and any updates through the designated [discord channel](https://discord.com/channels/1206892352086741022/1206894689362513920).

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

-----