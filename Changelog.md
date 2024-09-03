# GTS Changelog

## v0.1.0
### Added
- First person character controller, with ability to look around and walk
- Cubes to look at, one "interactable" and one plain
- A floor to walk on

***

## v0.2.0
### Added
- Greybox scene with roads, carpark, stock drop zone and main shop
- Added prototype models (shelves, can, bottle, box)
### Changed
- Player is now shorter

***

## v0.3.0
### Added
- Money
- Shop menu to buy stock and structures
- Inventory menu to see bought items
- Ability to select items from the inventory, will show in players hand
- Ability to place selected item
- Placed stock randomly gets sold
- Ability to crouch
- Player will respawn if out of bounds
### Changed
- Moved player spawn location
### Removed
- Placeholder objects from middle of store

***

## v0.4.0
### Added
- Customers that buy stock
- HUD which includes money and control tips
### Changed
- Items are only placeable on shelves
- Shop menu shows "too expensive" before clicking buy
### Fixed
- Look sensitivity with both mouse and controller adjusted
- Player can't move or look around when in a menu

***

## v0.5.0
### Added
- Sale prices display in inventory for each stock item
- Error popup to inform players they cannot place an object
- Ghost object shows when holding an items and looking at something within interaction distance

*** 

## v0.6.0
### Added
* Player can run and jump
* Error popup when trying to place an item on a non-flat surface
* Customers walk around outside

### Changed
* Shelves can only be place on the ground, in store
* Softlock prevention - you cannot buy shelves without stock or leftover money