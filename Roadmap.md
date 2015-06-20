This document aims to outline the roadmap of the Reedb project. It is structured into version sections that then describe implemented and non-implemented features.
If you want to suggest something gets added onto the roadmap, create a new issue with the "enhancement" tag and describe the feature + the timeline integration with the roadmap.

===

#### Version 0.10.7 [current]
```
[X] All basic Vault operations
[X] Basic Gem interface
[X] All basic HTTP interface features
[X] Configuration Interface
[X] Vault debouncer
```

#### Version 0.11
```
[ ] Change passphrase on vaults
[ ] Provide shared config directories
[ ] Create packaging pipeline/ workflow
```

### Version 0.12
```
[ ] Interfaces for operating systems to manage service
[ ] General bugfixes and stability improvements
[ ] Twofish encryption on vault files
```

#### Version 0.13
```
[ ] Implement data integrity checkers for data-files/ configs and keys
[ ] Implement Serpent encryption on vault files
[ ] Physically split Headers and Bodies to parse them independently
[ ] First preparations for multi-user vaults
[ ] Implement migration helpers to move vaults between versions
```