This doc outlines modifying the example packages in this repo to do this robot-y simulation:

![](https://nomnoml.com/image.svg?source=%23gutter%3A%2030%0A%23ranker%3A%20longest-path%0A%23direction%3A%20down%0A%0A%23.node%3A%20visual%3Dellipse%20title%3Dbold%0A%23.topic%3A%20visual%3Dclass%0A%23.service%3A%20visual%3Dclass%0A%23.interface%3A%20visual%3Droundrect%0A%23.client%3A%20visual%3Dsender%0A%23.server%3A%20visual%3Dreciever%0A%0A%0A%0A%0A%5B%3Cnode%3E%20pilot%5D%3C-%3Eclient%5B%3Cservice%3E%20run_motors%7C%0A%09%5B%3Cinterface%3E%20DriveInstruction%7C%7Cint8%20dir%7Cint64%20dist%7C%7Cbool%20crashed%5D%0A%5D%0A%5Brun_motors%5D%3C-%3Eserver%5B%3Cnode%3E%20world%5D%0A%0A%5Bworld%5D-%3Epublish%5B%3Ctopic%3E%20cam_stream%7C%0A%09%5B%3Cinterface%3E%20Image%7C%7Cchar%20object%7Cint64%20distance%5D%0A%5D%0A%5Bcam_stream%5D-%3Esubscribe%5B%3Cnode%3E%20display%5D)

The `world` node will keep track of the state of the world (where the robot is, what obstacles are in the way, etc.). The `pilot` node will request robot movements on key presses, and the `display` node will output the robot's current location, along with the obstacle it sees in front of itself.

## Renaming
It's convention in ROS to use `bot_name_package_name` as the name of packages which only apply to one robot. Pick a name for your bot. I'll use `bootcamp_bot`, so replace that with whatever you're using.

You may interact with files in WSL from either the terminal or file explorer (`Linux` on the left panel > `Ubuntu` > `home`). You can open VSCode in your current directory from the terminal by running `code .`. You can do the same from file explorer with right-click > `Open with Code`.

### Rename pubsub
Open the `src` folder in your workspace (probably named `bootcamp_ws`). Rename:
- the `pubsub` folder to `bootcamp_bot_world`
- the `pubsub` folder inside the first `pubsub` folder to `bootcamp_bot_world`
- `bootcamp_bot_world/resource/pubsub` to `bootcamp_bot_world/resource/bootcamp_bot_world`

Replace all instances of `pubsub` with `bootcamp_bot_world` in `bootcamp_bot_world/package.xml`, `bootcamp_bot_world/setup.cfg`, and `bootcamp_bot_world/setup.py`.

### Rename service
Perform the same process on the `service` package, this time replacing `service` with `bootcamp_bot_controller`.
On the line of `bootcamp_bot_controller/setup.py` which reads
```
'service = service.service_member_function:main'
```
replace only the second instance of `service`. The new line will read
```
'service = bootcamp_bot_controller.service_member_function:main'
```

### Test Renames
Build your new packages in the terminal from your workspace directory with
```
colcon build --packages-select <package1_name> <package2_name>
```

Open 2 new terminals; navigate to your workspace & source your overlay in each
```
. install/setup.sh
```

Run the executables in the appropriate terminals to test their behavior with
```
ros2 run <package_name> <executable_name>
```
The executables should be `talker` & `listener` for `bootcamp_bot_world` and `service` & `client` for `bootcamp_bot_controller`.


## Custom Interfaces
In order to communicate between nodes, we'll need to define interfaces which hold the datatypes we want.

Navigate to the `interfaces` package.

### Custom Topic Interfaces
Delete `Sphere.msg` from the `msg` folder. Rename `Num.msg` to `Image.msg`. Replace its contents with
```
char object
int64 dist
```
[View](https://docs.ros.org/en/galactic/Concepts/About-ROS-Interfaces.html) the complete list of allowable datatypes in ROS message files.

This message will describe an object (represented by a single character) at a certain distance from our virtual robot. It will be used to represent data coming in from a camera.

### Custom Service Interfaces
Rename `AddThreeInts.srv` to `DriveInstruction.srv`. Replace its contents with
```
int8 dir
int64 dist
---
bool crashed
```

The first two lines of this file is the request parameters. They define the information which a client must pass to a server, in this case integers representing the direction and distance of a requested movement by a `pilot` node. The last lines of these files are the response parameters. They are the results which the server must pass back to the client, in this case a boolean representing whether the robot crashed.

### Tell ROS about the new interfaces
Replace
```
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/Num.msg"
  "msg/Sphere.msg"
  "srv/AddThreeInts.srv"
  DEPENDENCIES geometry_msgs # Add packages that above messages depend on, in this case geometry_msgs for Sphere.msg
)
```
in `CMakeLists.txt` with
```
rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/Image.msg"
  "srv/DriveInstruction.srv"
)
```

### Test Interfaces
Build the `interfaces` package, then source your overlay in a new terminal and run
```
ros2 interface package interfaces
```
It should list
```
interfaces/msg/Image
interfaces/srv/DriveInstruction
```

## Custom Nodes
This section offers one method of changing the example packages to do the robot things in the image at the top of this page. It highlights the sections of code that you'll probably need to change. Feel free to experiment, as this is only a rough guide.

### Moving & Renaming
Rename `bootcamp_bot_controller/client_member_function.py` to `bootcamp_bot_controller/pilot.py`.

Move `bootcamp_bot_controller/service_member_function.py` to `bootcamp_bot_world/bootcamp_bot_world` (don't rename it).

Rename `bootcamp_bot_world/publisher_member_function.py` to `bootcamp_bot_world/world.py`.

Move `bootcamp_bot_world/subscriber_member_function.py` to `bootcamp_bot_controller/bootcamp_bot_controller` and rename it to `display.py`.

You should now have the following Python files:
```
bootcamp_bot_controller/
  bootcamp_bot_controller/
    pilot.py
    display.py
bootcamp_bot_world/
  bootcamp_bot_world/
    world.py
    service_member_function.py
```

### Tell ROS about the new executables
Change these lines in `bootcamp_bot_controller/setup.py`
```
'console_scripts': [
    'service = bootcamp_bot_controller.service_member_function:main',
    'client = bootcamp_bot_controller.client_member_function:main',
],
```
to
```
'console_scripts': [
    'pilot = bootcamp_bot_controller.pilot:main',
    'display = bootcamp_bot_controller.display:main',
],
```

Change these lines in `bootcamp_bot_world/setup.py`
```
'console_scripts': [
    'talker = bootcamp_bot_world.publisher_member_function:main',
    'listener = bootcamp_bot_world.subscriber_member_function:main',
],
```
to
```
'console_scripts': [
    'world = bootcamp_bot_world.world:main',
],
```

### Coding! (yay)
#### A note on string formatting
If you're ever confused by this style of inserting variables into strings
```
'Publishing: "%d"' % msg.num
```
check out [this guide](https://realpython.com/python-f-strings/) to Python's history with string formatting. tl;dr this is an old notation that you can replace with whatever you're most comfortable with.

#### pilot
Take a look at the `pilot.py` file. When it is executed, it runs the `main` function, which creates a `MinimalClientAsync` and sends a service request with it. This line
```
self.cli = self.create_client(AddThreeInts, 'add_three_ints')
```
creates the service client with the interface `AddThreeInts` and the name `add_three_ints`. `AddThreeInts` is imported with
```
from interfaces.srv import AddThreeInts
```
The `send_request` method accepts three arguments, attaches them to the `AddThreeInts` request, and sends that request.

Modify the `pilot.py` file to use our new interface `DriveInstruction` and the service name `run_motors`. Remember that `DriveInstruction` does not accept three ints called `a`, `b` & `c`, it accepts one int called `dir` & one called `dist`.

#### display
Open the `display.py` file. It also runs a `main` function, creating a `MinimalSubscriber` object. It then "spins" the `MinimalSubscriber`, making it wait for input from the topic it's subscribed to. When it receives that input, the `listener_callback` is called.

The line
```
self.subscription = self.create_subscription(
            Num, 'topic', self.listener_callback, 10)
```
creates a subscription with interface `Num` on a topic with the name `topic`. `Num` is imported with
```
from interfaces.msg import Num
```

Modify the `display.py` file to listen on the topic `cam_stream` and use the interface `Image`. Remember that `Image` does not have a `num` field, so you'll have to change the `listener_callback` function to print the character `object` and integer `dist` fields.

Because ROS interfaces are defined with C in mind, so characters are actually represented with integers. That means ROS will expect an integer for the `object` field, even though we've declared it as a character. In Python, you can convert between a string with one character and an integer encoded in ASCII with `ord(<string here>)`, and between an integer representing an ASCII character and a string with `chr(<integer here>)`.

#### world
Open the `world.py` file. Right now it's a publisher that publishes `Num`s on `topic`. Modify it to publish `Image` interfaces on `cam_stream`.

Test `world.py` and `display.py` by building the world & controller packages, sourcing your overlay in two other terminals, and running the `world` and `display` nodes in those terminals. You should see messages from `world` being received by `display`. You may want to look back at the **Test Renames** section for a reminder of how to run nodes.

Using `service_member_function.py` as a guide, add functionality to `world.py` to make it act as a server for `DriveInstruction` interfaces coming in on the `run_motors` service. For right now, have it send a simple response & print a message. You'll need to spin multiple nodes at once, but because `rcply.spin()` is blocking, it won't work for that. Instead, you should use an executor:
```
# Get the global executor
# rclpy.spin() uses this under the hood & rclpy.shutdown() will shut this executor down
global_executor = rclpy.get_global_executor()
global_executor.add_node(cam_stream_publisher)
global_executor.add_node(driving_server)
global_executor.spin()
```

Test `world.py` and `pilot.py`.

Modify `world.py` to keep track of an array for the world state.