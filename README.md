# Day-in-life-of-a-college-student
----------
Student Name: Sila Tas


Student Number: A00028029


Class Group: TU984

----------------------
# GAMEPLAY VIDEO

https://youtu.be/MwVNzYQDCCo

----------------------
# SCREENSHOTS

**Main Menu:**

<img width="704" height="394" alt="image" src="https://github.com/user-attachments/assets/4246e23e-0c64-47ef-a7a0-41da70fb4543" />







**2D Scenes:**

<img width="1256" height="693" alt="image" src="https://github.com/user-attachments/assets/8395bad2-41ce-46b2-bff5-af73a25bcec2" />


















<img width="1510" height="848" alt="image" src="https://github.com/user-attachments/assets/edf4acf7-fa89-44be-81c5-a598d67cf22c" />






**3D Scene:**


<img width="1145" height="648" alt="image" src="https://github.com/user-attachments/assets/b366b748-dab6-470d-8868-258053520b58" />





----------------------------------------------------------------








# DESCRIPTION OF PROJECT 

This was made for my Computational Arts End of Semester Assignment 2026. In this game, you play as a college student making their way to college. I based this off my own experience in getting to college while also adding mini games for my tasks. It is a short game giving insight into what it is like to be a college student with mini games set throughout to make it a fun experience.



-----------------------------------


# INSTRUCTIONS TO PLAY


This game should be played on itch.io (https://bqsil.itch.io/day-in-the-life-of-game-design). Move the mouse and left click to collect items in the 2D Scenes. Use WASD to move around in the 3D Scene and use E to interact with the bus.


---------------------------------

# HOW THE GAME WORKS

**A Day in the Life of a First Year Game Designer** going through the morning routine of an average college student using **Multi Modual Gameplay (2D and 3D)** and **Rapid Task Switching**



----------------------------------

# CORE LOOP

Start the day
Get ready for college in the 2D section
Enter the 3D world
Explore and collect dropped items
Go to the bus
Swipe the Leap Card
Finish the journey / ending scene


# FEEDBACK LOOP

The player is rewarded for collecting items through progress updates and unlocking new sections of gameplay, encouraging continued exploration and progression.



---------------------------------


## List of classes/assets in the project

## List of classes/assets in the project

| Class/asset | Source | Use |
|---|---|---|
| 2dto3d.gd | Self written | Changes from 2D scene to 3D scene |
| BUS.gd | Self written | Handles bus interaction |
| credits.gd | Self written | Controls credits scene |
| GameManager.gd | Self written | Tracks collected items and UI |
| headphones.gd | Self written | Collectible headphones item |
| label.gd | Self written | Updates on-screen text |
| laptop.gd | Self written | Collectible laptop item |
| leapcr.gd | Self written | Handles Leap Card swipe system |
| main.gd | Self written | Main scene controller |
| main_menu.gd | Self written | Handles main menu buttons |
| swipe.gd | Self written | Controls swipe interactions |
| texture_button.gd | Self written | Handles clickable 2D item |
| texture_button_2.gd | Self written | Handles clickable 2D item |
| texture_button_3.gd | Self written | Handles clickable 2D item |
| texture_button_4.gd | Self written | Handles clickable 2D item |
| water.gd | Self written | Collectible water item |

**ALL ART ASSETS MADE BY ME**


---------------------------

# WHAT I AM MOST PROUD OF


I am most proud of creating a game with both 2D and 3D sections that work together smoothly. I enjoyed designing the gameplay progression from getting ready for college, to exploring the 3D environment and collecting items, to finishing the journey with the Leap Card system. I am also happy that I could create and connect all the scripts myself, including scene transitions, UI updates, item collection systems, and interactions.


--------------------------------

# WHAT DID I LEARN?


Through this project, I learned how to use Godot to create both 2D and 3D scenes, connect scripts, and manage scene transitions. I improved my understanding of GDScript, signals, UI systems, and collision detection. I learned how to create interactive gameplay systems such as item collection, button interactions, and progress tracking. In addition, I gained experience debugging errors, organising project files, exporting a game, and uploading projects online.


-------------------------------
# CODE EXAMPLES:


### main_menu.gd

```gdscript
extends Control

func _on_start_pressed() -> void:
	get_tree().change_scene_to_file("res://makeup.tscn")

func _on_credits_button_pressed() -> void:
	get_tree().change_scene_to_file("res://credits.tscn")

func _on_quit_pressed() -> void:
	get_tree().quit()
```



### BUS.gd

```gdscript
extends Area3D

@export var next_scene_path := "res://lepacardreader.tscn"

var player_inside := false

func _ready():
	body_entered.connect(_on_enter)
	body_exited.connect(_on_exit)

func _process(delta):
	if player_inside:
		print("PLAYER INSIDE BUS")

		if GameManager.all_collected:
			print("ALL ITEMS COLLECTED")

			if Input.is_key_pressed(KEY_E):
				print("E PRESSED")
				print("LOADING:", next_scene_path)

				get_tree().change_scene_to_file(next_scene_path)

func _on_enter(body):
	if body is CharacterBody3D:
		player_inside = true
		print("ENTERED BUS")

func _on_exit(body):
	if body is CharacterBody3D:
		player_inside = false
		print("EXITED BUS")
```




### swipe.gd

```gdscript
label.text = "Click the Leap Card to swipe"

card.pressed.connect(_on_card_pressed)

func _on_card_pressed():

	if swiped:
		return

	swiped = true

	label.text = "Processing..."

	var tween = create_tween()

	tween.tween_property(
		card,
		"position",
		card.position + Vector2(400, 0),
		0.4
	)

	tween.parallel().tween_property(
		card,
		"modulate:a",
		0.0,
		0.4
	)

	await tween.finished

	label.text = "Journey Started!"

	await get_tree().create_timer(1.0).timeout

	get_tree().change_scene_to_file("res://ending.tscn")



### 2dto3d.gd

```gdscript
extends Node2D

var items_clicked = 0
var total_items = 4

func _ready():
	$TextureButton.pressed.connect(item_pressed)
	$TextureButton2.pressed.connect(item_pressed)
	$TextureButton3.pressed.connect(item_pressed)
	$TextureButton4.pressed.connect(item_pressed)

func item_pressed():
	items_clicked += 1

	if items_clicked >= total_items:
		get_tree().change_scene_to_file("res://bus.tscn")
```
```
