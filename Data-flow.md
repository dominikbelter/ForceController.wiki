The correct data flow in a single move is presented on a sequence diagram below.

![Sequence diagram](https://dl.dropboxusercontent.com/u/63976400/sequenceDiagram.jpg)

In order to _move the platform_, the method **movePlatform** of the object **Robot** must be called, with a reference to the desired position of type **Mat34**. The object Robot has to call each of its **Leg** objects **inverseKinematic** method, which in turn compute the inverse kinematics for each servo. The returned data is then fed to the **Board** that controls the servos via the **setPosition** method. Most of the implementation is hidden on the lower levels. The code below demonstrates the uppermost level.

    std::vector<float_type> destinationConfiguration = robot->movePlatform(destinationMatrix);
    board->setPosition(destinationConfiguration);

