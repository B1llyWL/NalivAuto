<h1 align="center">Naliv Auto Bot</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Aiogram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Aiogram">
  <img src="https://img.shields.io/badge/Telegram%20Bot-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram Bot">
  <img src="https://img.shields.io/badge/pythonanywhere-FFD700?style=for-the-badge&logo=pythonanywhere&logoColor=black" alt="pythonanywhere.com">
  <img src="https://img.shields.io/badge/cronjob-DC382D?style=for-the-badge&logo=cronjob&logoColor=white" alt="cron-job.org">
</p>

<p align="center">
  <b>Naliv Auto</b> — Telegram bot for automating a logistician's tasks. <br>
 The system helps with interacting with drivers by automating the tasks of a logistics coordinator.
</p>

<p align="center">
  <!-- Telegram Bot Link -->
  <a href="https://t.me/nalivauto_bot" target="_blank">
    <img src="https://img.shields.io/badge/Open%20in-Telegram-26A5E4?style=for-the-badge&logo=telegram" alt="Open in Telegram">
  </a>
</p>

---

<h2>📸 Screenshot</h2>
<details>
<summary>Broadcast</summary>
<div style="display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px;">
  <img width="782" height="699" alt="image" src="https://github.com/user-attachments/assets/7fc7cfa5-bbae-4cf7-92a5-710fe3e320d0" />
<img width="758" height="655" alt="image" src="https://github.com/user-attachments/assets/abe5f4c4-3c3a-47eb-8df3-02cab26cd187" />
</div> </details>
<details>
<summary>Tasks</summary>
<img width="802" height="700" alt="image" src="https://github.com/user-attachments/assets/58dcd1d1-c082-4501-a9f4-4ca4a178d687" />
</div>
</details>
<details>
<summary>Routes</summary>
<div style="display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px;">
 <img width="784" height="693" alt="image" src="https://github.com/user-attachments/assets/4542ae24-6a6e-4c74-8c55-727bb396100d" />
  <img width="753" height="697" alt="image" src="https://github.com/user-attachments/assets/64444e7c-a3e8-4e29-bdbb-28376fe39aae" />
  <img width="788" height="584" alt="image" src="https://github.com/user-attachments/assets/fa2120f9-22e3-4e17-8de2-154ac48c4ac9" />
  </div>
  </details>
  <details>
<summary>Others</summary>
<div style="display: flex; flex-wrap: wrap; gap: 10px; margin-top: 10px;">
  <img width="751" height="566" alt="image" src="https://github.com/user-attachments/assets/2a75e50d-82c0-40ab-8a84-0d52423257ea" />
<img width="772" height="585" alt="image" src="https://github.com/user-attachments/assets/75a5757a-12fb-404c-9008-5901f1892e7b" />
<img width="767" height="340" alt="image" src="https://github.com/user-attachments/assets/a2f7798d-6c78-405d-bfff-23ebb44bd305" />
</div>  </details>
    <details>
    <summary>Bot</summary>
    <img width="643" height="169" alt="image" src="https://github.com/user-attachments/assets/bd25acb3-fa60-46bf-955d-efd3f3fd6e83" />
    <img width="730" height="656" alt="image" src="https://github.com/user-attachments/assets/d41b88ca-0dc1-471d-8317-7bc6aa580200" />
<img width="632" height="720" alt="image" src="https://github.com/user-attachments/assets/5806aa9c-7f05-4e16-bd73-6db9a5ed61b1" />
<img width="686" height="663" alt="image" src="https://github.com/user-attachments/assets/c1d3e7ec-451a-4a18-843b-6e1bc646d92a" />
<img width="694" height="815" alt="image" src="https://github.com/user-attachments/assets/e2b03342-665f-4952-a513-5d7660836e09" />
<img width="607" height="748" alt="image" src="https://github.com/user-attachments/assets/d16ae116-a6fa-4114-872e-5e1ff57ec0fb" />
</div>
</details>


<h2>🤖 Bot Commands & Features</h2>

<ul style="display:inline-block; text-align:left;">
  <li><code>/start</code> – welcome message and main menu</li>
  <li><code>/info</code> – about the bot and the reminder</li>
  <li><code>/help</code> – logistics commands</li>
  <li><code>/ask</code> – ask the driver a question (manually)</li>
  <li><code>/who</code> – select a role within the group (so that the driver remembers the driver as a driver)
  (manually)</li>
  <li><code>/groups</code> – list of connected groups</li>
  <li><code>/driver</code> – assign a driver: VEHICLE @user (manually)</li> 
  <li><code>/broadcast</code> – mailing: HH:MM text (UTC +3)</li>
  <li><code>/delroute</code> – delete a flight by number</li>
  <li><code>/routes</code> – list of routes</li>
  <li><code>/route</code> – trip: date:time:vehicle:route:offset</li>
</ul>
<p>*By "manual," it is meant that these actions already take place automatically, without the need for commands.</p>

<h2>🚀 How to Use</h2>

<p>
  1. Open Telegram and search for <code>@nalivauto_bot</code>.<br>
  2. Start the bot with <code>/start</code>.<br>
  3. Use the menu commands.
</p>

<h2>⚙️ Installation (for developers)</h2>

<p>
  <i>Want to run your own instance?</i>
</p>

<pre style="background:#f6f8fa; padding:15px; border-radius:8px; max-width:800px; margin:0 auto;"><code># 1. Clone the repository
git clone https://github.com/yourusername/nalivauto-bot.git
cd nalivauto-bot

# 2. Install dependencies
pip install -r requirements.txt

# 3. Create a .env file with your bot token
echo "BOT_TOKEN=your_telegram_bot_token" > .env

# 4. Run the bot
python bot.py</code></pre>
