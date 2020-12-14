# CAIT Visual Programming Guide

CAIT's visual programming interface extends from Google's Blockly visual code editor.  Google provides a great [user's guide](https://developers.google.com/blockly/guides/overview) to Blockly.  We will not cover these basic concepts here.  Instead, we will talk about the basic constructs that every program written for CAIT shares and describe the different A.I. blocks that you can use in your own project.

The main design goal of CAIT is to be intuitive and any program written for it should closely resemble simple structured programming.  For this reason, every program needs to have a least two blocks: a "setup" block and a "main" block.  The "setup" block can only contain initialization blocks for various A.I. modules, while the "main" block implements the program's logic flow.  We employ a sequential programming model in CAIT.  When a program executes, each of our A.I. blocks performs a specific task and waits for the result to return before moving on to the next block.  The complexity of event handling and callbacks are effectively hidden within each block to offer users an intuitive way to express their logic.

CAIT also offers a conversion tool to convert the visual code into either Jupyter notebook format or straight Python code.  The following describes the function of each custom block in CAIT.  These blocks have a one to one correspondence with the converted Python code statements.  

## Basic Blocks

<a href="https://github.com/cortictechnology/cait/blob/main/images/setup.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/setup.png" width="20%">	

**Description:** This block performs the initialization of A.I. components.  Every program needs to have a "setup" block.  It corresponds to the "setup" function in the converted Python code.  
**Usage:** This block is usually placed above the "main" block.  
* * *

<a href="https://github.com/cortictechnology/cait/blob/main/images/main.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/main.png" width="20%">	

**Description:** Main event loop. All program logic goes within this block.  
**Usage:** Must be placed after a setup block.  
* * *

## Data Structure Blocks

<a href="https://github.com/cortictechnology/cait/blob/main/images/create_dict.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/create_dict.png" width="20%">	

**Description:** Create an empty Dictionary.    
**Usage:** Can only be used in the main block.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/create_dict_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/create_dict_example.png" width="30%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/dict_add_element.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/dict_add_element.png" width="30%">	

**Description:** Adds a key-value pair into an existing dictionary.   
**Usage:** Can only be used in the main block.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/dict_add_element_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/dict_add_element_example.png" width="40%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/dict_get_keys.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/dict_get_keys.png" width="30%">	

**Description:** Get a list of keys of an existing dictionary.   
**Usage:** Can only be used in the main block.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/dict_keys_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/dict_keys_example.png" width="35%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/dict_get_value.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/dict_get_value.png" width="30%">	

**Description:** Get the value of a key in an existing dictionary.   
**Usage:** Can only be used in the main block. Returns None if the key does not exist in the dictionary.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/dict_get_value_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/dict_get_value_example.png" width="35%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/dict_set_value.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/dict_set_value.png" width="30%">	

**Description:** Set the value of a key in an existing dictionary.   
**Usage:** Can only be used in the main block. A new key-value pair is inserted into the dictionary if the key does not exist.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/dict_set_value_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/dict_set_value_example.png" width="35%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/dict_remove_element.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/dict_remove_element.png" width="30%">	

**Description:** Remove a key-value pair from an existing dictionary.   
**Usage:** Can only be used in the main block. Performs nothing if the key does not exist.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/dict_remove_element_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/dict_remove_element_example.png" width="35%">	
* * *

## AI Blocks

<a href="https://github.com/cortictechnology/cait/blob/main/images/init_vision.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/init_vision.png" width="20%">	

**Description:** Initialize the vision module, must call before using any other vision blocks.  
**Usage:** Can only be used in a setup block.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/init_vision_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/init_vision_example.png" width="20%">	
* * *

<a href="https://github.com/cortictechnology/cait/blob/main/images/recognize_face.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/recognize_face.png" width="20%">	

**Description:** Detect and recognize the largest face in the scene.   
**Usage:** Can only be used in the main block. The result is returned in the form of a dictionary, it can then be used with dictionary blocks.  
**Return Data Example:**  ```{"name" : "Michael", "coordinate": [0, 0, 10, 10]}```.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/recognize_face_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/recognize_face_example.png" width="40%">	
* * *

<a href="https://github.com/cortictechnology/cait/blob/main/images/add_face.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/add_face.png" width="20%">	

**Description:** Add a new face to the face recognition database.  
**Usage:** Can only be used in the main block. The added face can be recognized with the Recognize Face block afterward.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/add_face_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/add_face_example.png" width="30%">	
* * *

<a href="https://github.com/cortictechnology/cait/blob/main/images/remove_face.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/remove_face.png" width="20%">	

**Description:** Remove an existing face from the face recognition database.  
**Usage:** Can only be used in the main block. The person with the removed face becomes Unknown after calling the Face Recognize block.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/remove_face_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/remove_face_example.png" width="30%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/object_detect.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/object_detect.png" width="20%">	

**Description:** Detect objects in the scene, returns a list of detected object and their coordinates.  
**Usage:** Can only be used in the main block. The result is returned in the form of a combination of dictionary and list, it can then be used with the dictionary and list blocks.  
**Return Data Example:**  ```{"name" : ["tv", "cellphone", "mouse"], "coordinate": [[0, 0, 10, 10], [10, 10, 120, 120], [20, 20, 40, 40], [30, 30, 70, 70]]}```.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/object_detect_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/object_detect_example.png" width="40%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/classify_image.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/classify_image.png" width="20%">	

**Description:** Classify the current scene, returns the top 5 possible classes with corresponding confidences.  
**Usage:** Can only be used in the main block. The result is returned in the form of a combination of dictionary and list, it can then be used with the dictionary and list blocks.  
**Return Data Example:**  ```{"names" : [["cellphone", 0.799], ["iPod", 0.088], ["remote control", 0.0034], ["water bottle", 0.0022], ["Band Aid", 0.0015]}```.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/classify_image_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/classify_image_example.png" width="40%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/init_speech.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/init_speech.png" width="40%">	

**Description:** Initialize the speech module, must call before using any other speech blocks.  
**Usage:** Can only be used in a setup block. Use can choose to use online or on-device mode. If using online mode, a google cloud account must be associated with the system. The language option is only available in online mode.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/init_speech_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/init_speech_example.png" width="40%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/listen.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/listen.png" width="20%">	

**Description:** Listen for the user's speech through a microphone, then converts the speech to text.  
**Usage:** Can only be used in the main block. The result is returned as a string.  
**Return Data Example:**  ```"Hi, nice to meet you"```.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/listen_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/listen_example.png" width="30%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/say.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/say.png" width="20%">	

**Description:** Takes in a text and generates voice from it.  
**Usage:** Can only be used in the main block.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/say_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/say_example.png" width="20%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/init_nlp.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/init_nlp.png" width="30%">	

**Description:** Initialize the NLP module, must call before using any other NLP blocks.  
**Usage:** Can only be used in a setup block. Users can choose to use different models trained on their own. Model training can be done by using the train_nlu_model.sh from the utils folder.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/init_nlp_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/init_nlp_example.png" width="30%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/analyze.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/analyze.png" width="20%">	

**Description:** Takes in a text and analyze the user intention. It will also extract entity information from the text.  
**Usage:** Can only be used in the main block. The result is returned in the form of a combination of dictionary and list, it can then be used with the dictionary and list blocks.  
**Return Data Example:** ```{"confidence": 0.99, "entities": [{"entity_name": "person", "entity_value": "Michael"}], "topic": "user_give_name"}```.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/analyze_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/analyze_example.png" width="40%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/init_control.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/init_control.png" width="30%">	

**Description:** Initialize the control module, must call before using any other control blocks.  
**Usage:** Can only be used in a setup block. Users can choose to use the LEGO Mindstorms EV3 hub or the Robot Inventor Hub for their purposes.   
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/init_control_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/init_control_example.png" width="30%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/motor_speed.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/motor_speed.png" width="30%">	

**Description:** Rotate a motor at a certain speed for a number of seconds.  
**Usage:** Can only be used in the main block. Users can choose to use motor_A, motor_B, motor_C, or motor_D for their robot build. Speed can range from -100 to 100, with the negative sign being the direction of the rotation. Seconds can be 0 to inf.   
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/motor_speed_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/motor_speed_example.png" width="30%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/motor_speed_group.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/motor_speed_group.png" width="30%">	

**Description:** Rotate a set of motors at a certain speed for a number of seconds simultaneously.  
**Usage:** Can only be used in the main block. Users can choose to insert up to 4 motor speed blocks under this block for their robot build. Speed can range from -100 to 100, with the negative sign being the direction of the rotation. Seconds can be 0 to inf.   
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/motor_speed_group_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/motor_group_speed_example.png" width="30%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/motor_angle.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/motor_angle.png" width="30%">	

**Description:** Rotate a motor for a certain degree.  
**Usage:** Can only be used in the main block. Users can choose to use motor_A, motor_B, motor_C, or motor_D for their robot build. The degree can range from -inf to inf, with the negative sign being the direction of the rotation.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/motor_angle_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/motor_angle_example.png" width="30%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/motor_angle_group.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/motor_angle_group.png" width="30%">	

**Description:** Rotate a set of motors for certain degrees simultaneously.  
**Usage:** Can only be used in the main block. Users can choose to insert up to 4 motor speed blocks under this block for their robot build. Degrees can range from -inf to inf, with the negative sign being the direction of the rotation.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/motor_angle_group_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/motor_angle_group_example.png" width="30%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/init_smarthome.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/init_smarthome.png" width="30%">	

**Description:** Initialize the smart home module, must call before using any other smart home blocks.  
**Usage:** Can only be used in a setup block.
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/init_smarthome_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/init_smarthome_example.png" width="20%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/light.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/light.png" width="30%">	

**Description:** Control a smart light device.   
**Usage:** Can only be used in the main block. Users need to setup and integrate their smart light devices first through the Home Assistant Webapp located at port 8123. After that, they can choose which smart light device to control. Currently, CAIT supports the following control action: ```Turn On, Turn Off, Toggle, Change Colour, Set Brightness```.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/light_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/light_example.png" width="30%">	
* * *
<a href="https://github.com/cortictechnology/cait/blob/main/images/speaker.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/speaker.png" width="30%">	

**Description:** Control a smart speaker device.   
**Usage:** Can only be used in the main block. Users need to setup and integrate their smart speaker devices first through the Home Assistant Webapp located at port 8123. After that, they can choose which smart speaker device to control. Currently, CAIT supports the following control action: ```Play Music, Pause Music, Volume Up, Volume Down```.  
**Example:**   
<a href="https://github.com/cortictechnology/cait/blob/main/images/speaker_example.png"><img src="https://github.com/cortictechnology/cait/blob/main/images/speaker_example.png" width="30%">	
* * *