# Abusing "Customize Run Instances..." feature

This Godot 4 feature allows to run multiple different instances of the project at once but the most interesting is you can set specific launch arguments and feature tags for each instances.

It can be really useful for different purposes but for multiplayer projects it's specifically useful to run a server and multiple clients at once from the same Godot editor in one click.

On a small scale project we can simply use two feature tags to deterim if the instance should start as a client or a server.
In code it can be translated like this:
```gdscript
func _ready() -> void:
	if OS.has_feature("client"):
		start_as_client()
	elif OS.has_feature("server"):
		start_as_server()
```
And here is how it should look on "Run Instances" window.
![image](https://github.com/user-attachments/assets/0353a35e-7988-4f81-ae87-5a55f4a33926)
