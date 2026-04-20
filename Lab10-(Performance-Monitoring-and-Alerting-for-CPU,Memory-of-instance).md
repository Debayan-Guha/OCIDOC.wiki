# Alarm vs Event in OCI

| Feature        | Alarm (Based on Numbers)                                                                 | Event (Based on Actions)                                                                 |
|---------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| Definition    | An alarm watches metrics (numbers) over a period of time. It only triggers when a specific "limit" or "threshold" is crossed. | An event is a point-in-time notification that something specific happened or changed. It doesn't care about percentages or time; it just cares that an action occurred. |
| How it thinks | "Is the CPU higher than 80% for more than 5 minutes?"                                    | "Did a user just click 'Delete' on a server?" or "Did a backup just finish?"             |
| The State     | It has a state (OK, Firing, or Reset). It stays "ON" as long as the problem exists.      | It’s a one-time message. It happens once and it's over.                                  |
| Example       | Your server is running too hot (High CPU).                                               | Someone created a new VCN, or a server was turned off.                                   |

***Summary:*** **Use an Alarm to monitor health (is it working well?). Use an Event to monitor activity (what did someone do?).**

---
