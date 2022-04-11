Step 1: Cut the connector from the end of the battery pack and strip back the wires for soldering

![image0(9)](https://user-images.githubusercontent.com/99063461/162650055-c47e698b-bad8-46d8-b9a9-08c4c993a221.jpeg)

Step 2: Solder two connecting wires to both the ground and power wires (a total of four wires)

![image1(4)](https://user-images.githubusercontent.com/99063461/162650057-4416ec8a-5644-4a01-96cd-914389ddbef4.jpeg)

Step 3: Connect a male-to-female connector wire to the power pin of each motor and one of the soldered ground wires to the other pin

![image2(3)](https://user-images.githubusercontent.com/99063461/162650049-a477c9d8-4471-4e8b-b469-f65dae45505d.jpeg)

Step 4: Place the relay shield onto the Arduino. Connect one of the soldered power wires to the center com of each relay and the male end of each motor power pin wire to the normally open com of each relay

![image3(2)](https://user-images.githubusercontent.com/99063461/162650051-720b05cc-3388-4c4f-8610-d618209c0685.jpeg)

Step 6: Use the resistors and push buttons to build a simple control pad on the breadboard (use the 5V and GND pins on the Arduino)

![image4(2)](https://user-images.githubusercontent.com/99063461/162650053-63fba570-dea0-4556-9f36-b1d5db65ef90.jpeg)

Step 7: Attach the output wires of the control pad to the control pins corresponding to your relays (pins 4 and 5 in my case)

![image5(1)](https://user-images.githubusercontent.com/99063461/162650054-26c4c359-cc46-4a11-9fcf-24cee316cc58.jpeg)

And that's it! Each relay is tied to a specific pin on the shield. This means that by using the button system to pass the Arduino's 5V to the corresponding pin, we can control each motor without any programming. To ensure that your project is working properly, you can see a demo of my project here: https://youtube.com/shorts/wyTqpUuQKzU?feature=share