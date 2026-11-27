# Potty McFrothy: smart plant pot

An ESP32 plant pot that reads soil moisture and shows the plant's mood on a small screen. Designed with elderly users in mind, for a Design Innovation module.

![alt text](6073363071612165026-1.jpg) 
![alt text](6073363071612165027-1.jpg) 
![alt text](6073363071612165028-1.jpg)

## Parts

- ESP32 development board
- Capacitive soil moisture sensor
- 1.8-inch ST7735 TFT display
- 3D-printed enclosure, designed in Blender and printed on a Bambu A1 Mini

## Display wiring

| Display pin | ESP32 GPIO |
|-------------|------------|
| CS          | 16         |
| RST         | 2          |
| DC          | 4          |
| SCK         | 18         |
| MOSI        | 23         |

Moisture sensor signal pin: [GPIO number from your final code]

## Sensor calibration

| Condition | Raw reading |
|-----------|-------------|
| Dry       | about 3410  |
| Wet       | about 1629  |


## Case study

- **Problem:** My previous plant almost died of root rot, which I assume was because I accidentally overwatered it, so I started this to avoid doing that again. Through surveys and research for the module, it grew into an idea for supporting elderly people's mental health.
- **Constraint:** The ESP32 spans nearly the full width of the breadboard, which limited pin access. All the electronics also had to fit inside the pot.
- **What I tested:** How the pot reacts to wet and dry soil.
- **What failed:** This was my first time 3D printing, and it was much harder than I expected. Fitting the electronics inside was a new challenge. I also haven't worked out how to deliver a daily message from loved ones, which is meant to help with loneliness. A Telegram bot is one idea.
- **What I changed:** To make it easier for elderly users to read, I added colors and faces instead of showing only a percentage. A green happy face means no water is needed, and a red sad face means the plant needs water.
- **What happened:** The code works as expected, but the overall design can still be improved.
- **What is next:** Improve the design and add the message prompt.
