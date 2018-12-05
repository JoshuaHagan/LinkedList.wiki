## I. Requirements

### I. 1 Description of Problem

- **Name:** G-Fighters

- **Problem Statement:** 
-  N/A

- **Problem Specifications:**
-  N/A

### I. 2 Input Information
- N/A

### I. 3 Output Information
- Three circles are displayed in the window, one being user controlled.
The the other two circles affect whether the user wins or loses.

### I. 4 User Interface Information
- The user use the arrow keys to control the sprite can

## II. Design

### II. 1 System Architecture
- N/A
### II. 2 User Interface
- N/A
### II. 3 Object Information

- Class
    - **Name:** Player
    - **Description:** create a Player instance
    - **Base Class:** N/A
    - **Class Attributes:**
        - **Name:** m_position();
            - **Description:** create position for player
            - **Type:** vector
            - **Range:**N/A
    - **Class Operations:**
        - **prototype:** player();
            - **Description:** make the player for the game
            - **Pre-Conditions:** Player instance is created
            - **Post-Conditions:** constructor for a player
            - **Visibility:** Public
         - **prototype:** get_x();
            - **Description:** give a player a x position
            - **Pre-Conditions:** a X position is created
            - **Post-Conditions:** constructor for X position
            - **Visibility:** Public
          - **prototype:** get_y();
            - **Description:** give a player a y position
            - **Pre-Conditions:** a Y position is created
            - **Post-Conditions:** constructor for y position
            - **Visibility:** public

## III. Source Code
```c
#pragma once
#include "Room.h"


class player
{
public:

	player();

	 void update(float deltaTime, room*);

	float get_x();

	float get_y();

protected:

	vector2 m_position_;

};
```
```c
#include "Player.h"
#include "Input.h"

player::player()
{
	m_position_.set(550, 100);
}

void player::update(float deltaTime, room* room)
{
	aie::Input* input = aie::Input::getInstance();
	
	if (input->isKeyDown(aie::INPUT_KEY_LEFT))
	{
		m_position_.x -= 400.0f * deltaTime;
	}
	if (input->isKeyDown(aie::INPUT_KEY_RIGHT))
	{
		m_position_.x += 400.0f * deltaTime;
	}
	
}

float player::get_x()
{
	return m_position_.x;
}

float player::get_y()
{
	return m_position_.y;
};
```c