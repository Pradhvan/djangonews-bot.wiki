Quick reference guide for all bot commands and how to use them


Command | Description
-- | --
[!profile](https://github.com/Pradhvan/djangonews-bot/wiki/%F0%9F%A4%96-Know-your-bot#-profile) | Set your name, handle, reminder time, and timezone
[!volunteer](https://github.com/Pradhvan/djangonews-bot/wiki/%F0%9F%A4%96-Know-your-bot#-volunteering) | View available dates and sign up
[!unvolunteer](https://github.com/Pradhvan/djangonews-bot/wiki/%F0%9F%A4%96-Know-your-bot#-volunteering) | Cancel your assigned date
[!report](https://github.com/Pradhvan/djangonews-bot/wiki/%F0%9F%A4%96-Know-your-bot#-reporting-commands) | Post formatted summary in the channel
[!report md](https://github.com/Pradhvan/djangonews-bot/wiki/%F0%9F%A4%96-Know-your-bot#-reporting-commands) | Generate Markdown version of the summary with attribution
[!help](https://github.com/Pradhvan/djangonews-bot/wiki/%F0%9F%A4%96-Know-your-bot#-help) | List all available commands



### 🎓 Profile
First, set up your profile. This is essential for getting reminders and proper attribution in reports.

##### _Command:_ `!profile`

Action: Opens a modal where you can set or update your:

- Volunteer Name: The name displayed in report template.
- Social Handle: Your Twitter or LinkedIn URL or website for report template.
- Reminder Time: When you want reminders (in 24-hour HH:MM format).
- Timezone: After setting your profile, use the Update Timezone button to select your local timezone. This could be useful if you don't want the bot to remind you off hours on discord, by default all reminders go out in UTC. 

### 📅 Volunteering

##### _Command:_ `!volunteer`
Action: Shows available dates. Select one from the dropdown to volunteer.

##### _Command:_ `!unvolunteer`
Action: Shows your currently assigned dates. Select one to cancel your assignment.

### 📝 Reporting Commands
Generate the weekly Django PR summary with these commands.

##### _Command:_ `!report`
Action: Posts a formatted summary of the week's merged PRs directly into the Discord channel.

##### _Command:_ `!report md`
Action: Generates the same summary but in a copy-paste-friendly Markdown format. If your profile is set up, it automatically includes your name and social link as the author.

##### _Command:_ !createplaceholder
Action: Creates a placeholder message for the upcoming weekly summary.

_Can only triggered by authorized user._

### 🤖 Help

##### _Command:_ `!help`
Action: Gives you a list of commands that the bot recognizes.


### 🤖 Automated Reminders

The bot automatically sends reminders for your assigned volunteer dates in the placeholder that the bot creates. Please make sure your profile's Reminder Time and Timezone are set correctly to not get reminders on off hours, the default timezone is UTC.

### ✨ Tips & Tricks

* Bot only reply with command starting with `!` and gives no response on anything else. 
* Get Auto-Attribution: Fill out your Volunteer Name and Social Handle in !profile to be automatically credited in the !report md output.
* Correct Time: Always ensure both your Reminder Time and Timezone are correct to receive reminders at the right time.