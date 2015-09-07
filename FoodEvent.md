# FoodEvent

A FoodEvent represents a scheduled date in which participants will bring the corresponding food. The FoodEvent consists of which participants are bringing what type of food, as well as the date of the event.

## Field Guide

* **id:** the unique identifier for the FoodEvent
* **breakfastParticipants:** id of the associates with breakfast preferences that will participate in this event
* **snackParticipants:** id of the associates with snack preferences that will participate in this event
* **slot** [Slot](//github.com/AnEmortalKid/yummers/wiki/Slot) for the food event
* **isActive** whether this event is currently scheduled to happen or not
* **calendarInviteSent** whether the system sent a calendar invite already or not
* **reminderSent** whether a reminder was sent by the system or not