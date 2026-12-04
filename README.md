# Tether

A tiny, always-on-top to-do list for you Mac. Tether lives on your screen as a small orb that shows how many tasks you have left. Click it and it opens into a checklist. Finish a task, and (if you want) it can be logged to a Notion database for you. 

## Description
I am really forgetful when it comes to tasks or different things I remember that I want to do in the near future. Then, later, when i remember I wanted to do something, i can never remember what it was. So I was trying to figure out a way to make an app for MacOS that always stays on top like a picture-in-picture window, example a youtube video. So I did some research and found that Electron actually allows that with such simple add-ons to the creation of the "window" / app. 
I wanted to keep it simple so I just made it a little todo list that sits on your screen but obviously we don't want it open all the time, covering things on our screen. So I thought to make it just a small orb showing the number of tasks left to do, and when clicked, it would expand and show all your tasks. You can also drag it around the screen and plop it wherever you want to. But you have to be careful because if you have stage manager turned on, it will not be able to plop down on the stage manager apps row on the left. 
I also found out that I can make the app have a tray icon - the app icon on the top menu bar beside the time on MacOS. I added some of the basic options in there - Reset position of orb, toggling if you want the app to open when you login to MacBook, a button to open Settings inside the expanded orb, and a button to Quit the app. 
The to do list logic was simple to make and making the app became easy after watching a few videos. Then came the time for persistence. I chose to use Zustand and local JSON to store all the tasks into a JSON file on your computer in the app data file. But this file only stores the not completed tasks and the completed tasks that have not been deleted. The app has a feature where you can delete the tasks so the list doesn't get long but that also deletes it from the json file. Thats when I got the idea to add an optional sync to notion. 
I did a lot of research. Notion sync takes a few setup steps, which I explain below. Adding OAuth would make it much simpler, and that's on my future plans list.. The steps are down below. You can go to the try icon and then settings to open a little input space inside the orb where you can paste the required codes and connect your app to a database in notion. Everytime you click on the sync button, it syncs the completed tasks to notion. This way, even if you delete the tasks in your app, they are backed up and saved in Notion! It only saved the completed tasks because I thought that was the best route to keep it clean. 
I also added one more small quirk the moment I found out about it on researching more into Electron. It is adding keyboard shortcuts. I chose to use the letter **T** because of the app name. 
And thats it! I had a lot of fun since this was my very first electron app and I hope to make a bunch more since they are so fun to make! I hope you enjoy it too!


## Features
- **Floating orb** that stays above every other window, including full-screen apps, and follows you across Spaces
- **Click to expand** into a checklist with add, complete and delete
- **Draggable** by the orb or the panel header, and it will never open off the edge of your screen
- **Task count** on the orb (tasks you haven't finished yet)
- **Panel resizes** to fit your list, and scrolls when the list is long
- **Saved locally**, so your tasks are still there after you quit or restart
- **Menu bar icon** with reset position, open at login, settings and quit.
- **Keyboard shortcuts** to jump straight to adding a task
- **Optional Notion sync** that logs the tasks you complete (off by default)

## Technologies used
- Electron
- HTML
- CSS
- JavaScript
- Zustand
- Local JSON storage
- Notion

## Known limitations

- **macOS only.** Tether was built and tested on a Mac with Apple Silicon. Windows and Linux are untested.
- **Unsigned app.** macOS asks you to right-click and choose Open the first time, and it may ask for Keychain access again after you rebuild.
- **Cmd+T is global.** While Tether is running, it takes priority over other apps' own Cmd+T (like "new tab" in a browser).
- **Stage Manager.** The orb can't be placed over the Stage Manager strip on the left side of the screen.
- **The orb doesn't remember where you left it.** After you quit or restart, it comes back at its default spot. Use **Reset Position** in the menu bar if you lose it.
- **Notion setup is manual.** You need to create a token, copy a data source ID and use the exact column names. OAuth is planned to simplify this.
- **Notion sync is one-way and one-time.** A completed task is sent once. Un-checking or deleting it later doesn't change or remove its Notion row, and syncing only runs while Tether is open.

## Future plans
- add OAuth to make app accessible to all users to make notion sync integrations simpler

## How to set up Locally
Follow these steps in order. Each step says what you should see when it worked.

### Prerequisites
- A Mac - macOS only for now
- Node.js - a current LTS, 22 or newer
- Git
- ``` dist/mac-arm64/ ```

### Install
#### 1. Get the code
 
```bash
git clone https://github.com/YOUR-USERNAME/tether.git
cd tether
npm install
```
 
#### 2. Try it without installing (optional)
 
```bash
npm run dev
```
 
This opens Tether in development mode. Quit it from the menu bar icon when you're done.
 
#### 3. Build the app
 
```bash
npm run build
npx electron-builder --mac
```
 
When it finishes, look in the `dist/` folder:
 
- `tether-<version>.dmg` is an installer. Open it and drag Tether into your **Applications** folder.
- `dist/mac-arm64/tether.app` is the app itself, if you'd rather copy it over by hand.
If the build seems to hang at the "signing" step, see [Troubleshooting](#troubleshooting).
 
#### 4. Open it the first time
 
Tether isn't signed with an Apple Developer ID, so macOS may refuse to open it the first time. Right-click **tether** in Applications, choose **Open**, and confirm. If macOS says the app is "damaged", run this once and try again:
 
```bash
xattr -cr /Applications/tether.app
```

### Using Tether
| What | How |
| --- | --- |
| Open or close the list | Click the number on the orb. Click **X** in the panel to collapse it. |
| Move it | Drag the orb, or drag the panel by its header. |
| Add a task | Type in the box and press Enter or **+**. |
| Complete or delete | Use the checkbox or the trash icon on a task. |
| Add a task from anywhere | Press **Cmd+T**. Tether opens and puts the cursor in the add box. |
| Bring Tether to the front | Press **Cmd+Option+T**. |
| Lost the orb off-screen? | Menu bar icon, **Reset Position**. |
| Start Tether when you log in | Menu bar icon, **Open at Login** (only works in the installed app, not in `npm run dev`). |
 
**A note on Cmd+T:** it is registered system-wide while Tether is running, so it takes priority over other apps' own Cmd+T (like "new tab" in a browser). Quit Tether from the menu bar icon to get that shortcut back.

### Notion Sync (Optional)
Tether can log every task you complete to a Notion database, one row per task. It's off until you connect it, and it only ever sends **completed** tasks. Unfinished tasks stay on your Mac.
 
#### 1. Make a database in Notion
 
Create a table database with exactly these three properties. The names and types must match:
 
| Property name | Type |
| --- | --- |
| `Name` | Title (every database has one by default) |
| `Completed` | Checkbox |
| `Date` | Date |
 
#### 2. Get a Notion token
 
Create a Notion API token that is allowed to read and write content. Notion's own guide to creating integrations and tokens is at [developers.notion.com](https://developers.notion.com). If you use an integration (not a personal token), remember to share your database with it, or Notion will say it can't find the database.
 
Treat the token like a password. Don't paste it into files in this project, and never commit it.
 
#### 3. Find the data source ID
 
In Notion, open your database, click the **...** menu, choose **Manage data sources**, and copy the **data source ID**. This is different from the ID in the page's URL.
 
#### 4. Connect in Tether
 
1. Click the menu bar icon, then **Settings…**
2. Paste the token and the data source ID, then press **Connect**.
3. If something is wrong (a bad token, wrong ID, or a missing column), Tether tells you what to fix.
Once connected, a **Sync** button appears at the top of the panel. To turn it off, open Settings and choose **Disconnect**.

### How syncing works
- Tether syncs **when it launches**, **every hour** while it's running, and whenever you press **Sync**.
- Each completed task is sent once. Tether remembers which ones are already in Notion, so pressing Sync twice won't create duplicates.
- The `Date` column is the day you completed the task, in your local time zone.
- If you're offline, nothing is lost. The tasks wait and are sent on the next sync.
- If Notion rejects your token (for example, it expired), Tether shows a message and asks you to reconnect in Settings.
macOS will ask for permission to use "tether Safe Storage" in your Keychain the first time you connect. That's where your token is kept, encrypted. Choose **Always Allow**. Because the app isn't signed, macOS may ask again after you rebuild it.

### Where your data lives
Everything is stored in `~/Library/Application Support/tether/`:
 
- `tasks.json` is your task list
- `notion.json` is your Notion connection, with the token encrypted
- `tasks.corrupt<timestamp>.json` only appears if your task file was ever damaged. Tether saves a copy before starting fresh.
To remove Tether completely, quit it, delete it from Applications, and delete that folder. If you used Notion sync, you can also revoke the token in Notion.

## Troubleshooting

**The build hangs at "signing".** macOS may be waiting on a hidden Keychain prompt. Press Ctrl+C and run:

```bash
CSC_IDENTITY_AUTO_DISCOVERY=false npx electron-builder --mac
```

**"Tether is damaged and can't be opened."** Run `xattr -cr /Applications/tether.app` and open it again.

**Open at Login is greyed out.** It only works in the installed app, not in `npm run dev`.

## Project scripts
```bash
npm run dev                      # run in development mode
npm run build                    # compile the app
npx electron-builder --mac       # package it into dist/
```
