# PROBLEM DEFINITION:

Design a gaming machine ,which is exciting ,user friendly ,cost efficient and entertaining . Cost of the machine should not exceed more than Rs. 4000 & it should not weigh more 2-3 kg.The machine targets should be able to sense the commands given by the user and the game time limits is 2 mins. The targets should be movable with variable speed and it should be able to sense lights and notify the gaming process and display the score. The target should fall down when we hit through the laser gun and it must stand after 5-7 seconds and the radiations produced by the laser must be intense enough.

## List of main Functions:

1. It should be movable with variable speed and should sense the lights.
2. It should be able to notify the process and display the score.
3. The machine should be able to sense the commands given by the user.
4. The target should fall down when we hit through the laser gun and it must stand after 5-7 seconds.
5. The targets are continuously there in a movement.
6. Laser gun should produce intense radiation when we trigger it.

| FUNCTIONS | INPUT         | OUTPUT        |
|-----------|---------------|---------------|
| MOVEMENT |  ELECTRICAL ENERGY | HEAT ENERGY  |
|SENSING |  DATA |   NOTIFICATION RESPONSE|
|  NOTIFICATION | GAMING PROCESS  | ENTERTAINMENT  |
|  DISPLAY | DATA  | DISPLAY SCORE  |

## BLACK BOX:  ![expo7 1](https://user-images.githubusercontent.com/46953452/52828232-f35f4400-30ed-11e9-855b-ced134bb5827.PNG)


## User and system interaction:

### MOVEMENT
| USER  | SYSTEM FUNCTIONS |
| ------------- | ------------- |
| <ul><li>Provide external supply</li><li>Aim the moving targets</li></ul> | <ul><li>Start of game with instructions</li><li>Motion of targets in variable speed</li></ul>   |

### SENSING
| USER  | SYSTEM FUNCTIONS |
| ------------- | ------------- |
| Provide laser light   | <ul><li>Sense light</li><li>Fall of target</li></ul> <ul><li>Stand of targets</li><li>Count the score</li></ul>|

### NOTIFICATION
| USER  | SYSTEM FUNCTIONS |
| ------------- | ------------- |
| Hit as many as targets possible | <ul><li>End the game by fall of all targets </li></ul>   |

### DISPLAY
| USER  | SYSTEM FUNCTIONS |
| ------------- | ------------- |
| Hit as many as targets possible | <ul><li>Display the score digitally</li></ul>   |


## FUNCTIONAL TREE:

![](https://user-images.githubusercontent.com/46954034/52688195-66947900-2f7b-11e9-900e-1eb3c04a3325.JPG)

## GLASS BOX: ![expo7](https://user-images.githubusercontent.com/46953452/52828267-1d186b00-30ee-11e9-8303-53efd6b383aa.PNG)

## MORPHOLOGICAL CHART:

| FUNCTION     | MEAN 1        | MEAN 2             | MEAN 3          | MEAN 4 |
|--------------|---------------|--------------------|-----------------|--------|
| Movement     | Belt drives   | Chain drives       | Gear drives     | Wheels |
| Sensors      | Photo diodes  | proximity | light dependent | Photo voltaic cells |             
| Notification | Beeping sound |     tunes | light blinkers | Vibrate |
| Display | Digitally |  7 segment   | Message | Audio |

## DESIGN 1: ![wxpo7 2](https://user-images.githubusercontent.com/46953452/52828504-1ccc9f80-30ef-11e9-9c7f-4558f1831a7b.jpeg)

## DESIGN 2: ![expo7 5](https://user-images.githubusercontent.com/46953452/52828560-45549980-30ef-11e9-9152-0f8af1ade390.jpeg)

## DESIGN 3: ![expo7 6](https://user-images.githubusercontent.com/46953452/52828575-52718880-30ef-11e9-8b63-43f2fa720936.jpeg)

## DESIGN 4: ![expo7 4](https://user-images.githubusercontent.com/46953452/52828600-6b7a3980-30ef-11e9-9c5a-6a992bd31830.jpeg)


## Weightage for the objectives

|   Objectives  | Weightage |
|:-------------:|:---------:|
| safety |           |
|     entertainment   |           |
|     ease of use  |           |
|     portability   |           |
|    cost           |           |

## Pugh Chart

|   Objectives  | Design 1 | Design 2 | Design 3 | Design 4 |
|:-------------:|:--------:|----------|----------|----------|
| User-friendly |          |          |          |          |
|     Safety    |          |          |          |          |
|     Budget    |          |          |          |          |
|     Rugged    |          |          |          |          |
| Score +       |          |          |          |          |
| Score -       |          |          |          |          |
| Total         |          |          |          |          |




