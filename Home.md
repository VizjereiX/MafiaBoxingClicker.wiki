# What it is?
It is a script that may help you to play "boxing mini-game" inside H5 Mafia City.

# What to do first - installation
1. Install Python3
2. Download project
3. Install requiremetns via `pip install -r requirements.txt`
4. Do the config!

# How to use?
1. Run the script.
2. Switch to browser and open mini-game.
3. Press "a" key to start.
4. Press "q" key to quit.

# Config
No real config editor yet or even config file - you had to do some work and hardcode pixel locations.
Open `src/gameConfig.py` and change values to those which are correct fot your screen resolution
To find out what value should be in every field do a FULLSCREEN screenshot, open it in Paint or other image manipualtion software, move your mouse cursor over specific location and write down X and Y coordinates.

## Values to be defined before game start
### NEWGAME_BTN_POS
```
        if key == "NEWGAME_BTN_POS":
            return (X1, Y1)
```
![](https://github.com/VizjereiX/MafiaBoxingClicker/blob/main/resources/tutorial/NEWGAME_BTN_POS.jpg) 

## Values to be defined after game start
### BOARD_LOCATION
```
        if key == "BOARD_LOCATION":
            return (X1, Y1, X2, Y2)
```
![](https://github.com/VizjereiX/MafiaBoxingClicker/blob/main/resources/tutorial/BOARD_LOCATION.jpg) 

### ATK_BTN_POS
```
        if key == "ATK_BTN_POS":
            return (X1, Y1)
```
![](https://github.com/VizjereiX/MafiaBoxingClicker/blob/main/resources/tutorial/ATK_BTN_POS.jpg) 

### TICKET_BTN_POS
```
        if key == "TICKET_BTN_POS":
            return (X1, Y1)
```
![](https://github.com/VizjereiX/MafiaBoxingClicker/blob/main/resources/tutorial/TICKET_BTN_POS.jpg) 

### ROUND_BTN_POS
```
        if key == "ROUND_BTN_POS":
            return (X1, Y1)
```
![](https://github.com/VizjereiX/MafiaBoxingClicker/blob/main/resources/tutorial/ROUND_BTN_POS.jpg) 

