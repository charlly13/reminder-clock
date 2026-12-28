# Medicine reminder clock

[Open the interactive demo](https://nicole-matanguihan.endearingbull2.chatgpt.site/reminder-clock/)

My original senior high capstone paired an Arduino with a mobile interface. This reconstruction demonstrates the scheduling logic with simulated time. It is not a medical device or a real alarm.

## Run locally

Open `index.html` in a modern browser. The HTML, CSS and JavaScript use no third-party services. The state lives in memory and resets on refresh.

## Check the workflow

Start at 08:00. Set the reminder to 08:03, advance five minutes and check that the clock stops at the alert. Acknowledge it. Set an earlier time and jump to verify the next day. Reset to restore the original schedule.
