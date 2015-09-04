# Rotation

A Rotation represents the order in which associates have been picked for the next set amount of [FoodEvent](//github.com/AnEmortalKid/yummers/wiki/FoodEvent). The rotation will only get regenerated if the set of associates changes.

## Field Guide

* **breakfastAssociates** list of associate ids that have breakfast preferences in the rotation order
* **snackAssociates** list of associate ids that have snack preferences in the rotation order
* **nextBreakfastStarter** associate id for which associate should be picked first from the breakfast associates in the next generation of a rotation
* **nextSnackStarter** associate id for which associate should be picked first from the snack associates in the next generation of a rotation
* **active** indicator for whether this rotation is active or not