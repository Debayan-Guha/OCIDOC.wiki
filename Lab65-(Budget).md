# steps

**step 1:-**

```txt
allow group St_practice1_group to manage usage-budgets in compartment St_practice1 where request.region = 'us-ashburn-1'
```
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/a083f71c-1fd9-4222-88c9-5951d781a048" />

**step 2:-**
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/cb395a4b-500b-4186-b1db-1c1ad32b1d2c" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/37b0d1ec-f46b-48bd-ab83-bcf206527b40" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/12a4ebb2-b05d-4825-9380-3f5db69d57f9" />

**1. Threshold Metric :-** This decides **what type of number** the alert should look at before triggering:
* **Actual Spend:** Measures the **real money you have already spent** so far during the budget period.
* **Forecast Spend:** Measures the **predicted amount you are projected to spend** by the end of the budget cycle, based on your current usage trends. *(This is helpful for catching high-spending trends before they actually happen).*

**2. Threshold Type :-** This defines **how you want to measure** the alert limit:
* **Percentage of Budget:** Triggers when spending hits a certain portion of your total budget (for example, **80%** of your total budget).
* **Absolute Amount:** Triggers when spending hits a specific fixed currency value (for example, exactly **$50** or **₹4,000** regardless of total budget size).

**3. Threshold % / Amount :-**
* **Threshold %:** If you selected "Percentage of Budget," you enter the number here (e.g., **50**, **80**, or **100**). 
* *Note:* If you selected "Absolute Amount," a field would appear to let you enter the exact currency value.

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/60144a7d-eef1-43b8-a8f1-23177c4f748a" />


**step 3:-** To update
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/c781ad92-0286-4952-b060-35a5f54042e1" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e21a6f24-05cb-467d-96ea-3ed02a7ea8cf" />
<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/41e1dd1a-0e69-428e-9fea-fe13df063b1b" />













