<img width="256" height="256" alt="fluid_adapter" src="https://github.com/user-attachments/assets/7c11c9a5-e692-4062-b4fd-241f66a6c60f" />

# The basics

Machines in NTM don't work with other mods, but you already know this. For example, I can't use Thermal Dynamics fluiducts to extract inside water from this tank

<img width="744" height="488" alt="2025-09-13_14 30 05" src="https://github.com/user-attachments/assets/31ee82a3-55b0-4fa3-afb7-53834b91a1f1" />

Let's place a Fluid Adapter in front of the tank

<img width="744" height="488" alt="2025-09-13_14 30 59" src="https://github.com/user-attachments/assets/064aab89-df39-48b3-84c6-3926cb3fc107" />

Then we need to connect it to the tank: SHIFT + RIGHT-CLICK on the output side.

This will set the input on the opposite side

<img width="744" height="488" alt="2025-09-13_14 31 50" src="https://github.com/user-attachments/assets/116a5f66-115f-454b-92db-0fc20d0ec169" />

Now you can use the adapter as a direct connection to the tank that works with Forge fluids

<img width="744" height="488" alt="2025-09-13_14 32 21" src="https://github.com/user-attachments/assets/0fdcb875-7eaf-4de1-a390-70cdc6abef41" />

# The adapter's GUI
When you open the GUI you see how much fluid is store in the connected tank

<img width="744" height="488" alt="2025-09-14_13 19 38" src="https://github.com/user-attachments/assets/efeb559f-6d3d-4293-abea-b10063481fdd" />

Hovering on the tank shows you the exact amount.

## Tank memory setting

Let's talk about the button with the bucket icon that you see on the right side of the GUI.

<img width="744" height="229" alt="image" src="https://github.com/user-attachments/assets/b80fb750-e7c4-4a44-9f8f-45144d97eda5" />

This button changes how the adapter behaves when it drains the last drop of fluid from the connected tank:
- The empty bucket means "the tank will forget its fluid identifier when it becomes empty"
- The full bucket means "the tank will keep its fluid identifier when it becomes empty" (this is the default behavior in NTM)

You can use the empty bucket when you need to change the stored fluid without manually resetting the fluid identifier inside the tank:

![empty_tank](https://github.com/user-attachments/assets/8555066e-d7e1-499e-83f0-06993855afd5)

## Selecting the machine's tank

Sometimes you may want to use the adapter on a machine that has more than one tank

<img width="744" height="488" alt="Screenshot from 2025-09-14 13-50-44" src="https://github.com/user-attachments/assets/84cb9493-d93f-4453-96e6-845893cbc299" />

The left and right arrow in the adapter's GUI let you select the tank of the connected machine

![cycle_tanks](https://github.com/user-attachments/assets/9f410df1-239a-44c9-a536-0224fe6fab5d)

The adapter will use the task that you selected.


