# Traffic Light Simulator

A C# Windows Forms simulation of a traffic light with a color-matched countdown. The signal starts automatically and cycles through red, orange, green, and orange before returning to red.

<p align="center">
  <img src="docs/traffic-light.gif" width="400" alt="Traffic light cycling through red, orange and green with a countdown below each light">
</p>

## How it works

The form hosts a reusable Windows Forms control called **ctrlTraficLight**. A timer ticks once per second. The control updates the countdown, switches the signal image, and raises an event when a new light turns on. The cycle continues without any prompts.

| Light | Starting count | Event |
| --- | ---: | --- |
| Red | 10 | RedLightOn |
| Orange | 5 | OrangeLightOn |
| Green | 6 | GreenLightOn |

Orange appears twice in each cycle. It follows red on the way to green and follows green on the way back to red.

## Run from source

1. On Windows, install Visual Studio with the **.NET desktop development** workload and the **.NET Framework 4.8 targeting pack**.
2. Select **Code > Download ZIP** and extract the archive, or clone the repository.
3. Open [trafic light Project.sln](trafic%20light%20Project.sln) in Visual Studio.
4. Press **Ctrl+F5** to build and run.

To change the starting counts, open **Form1** in the Windows Forms Designer, select the traffic light control, and edit **RedTime**, **OrangeTime**, and **GreenTime** in the Properties window.
