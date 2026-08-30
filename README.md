# Obsidian-Homepage

A customizable, widget-based homepage for Obsidian — built for tracking exams, grades, recent notes, and study progress at a glance.

![Homepage preview](./homepage-preview.gif)

## Features

- 📌 Quick-access **Kanban** board button
- 🔍 Recent files grid
- 📚 **Upcoming exams** tracker with a countdown progress bar
- 🎓 **Grade average** calculator (arithmetic and weighted, based on CFU)
- 📊 **Note contribution** heatmap (GitHub-style activity graph)
- 🐉 A daily **Pokémon** companion that changes based on the day of the week

## Plugins used

| Plugin | Purpose |
|---|---|
| [Kanban](https://github.com/mgmeyers/obsidian-kanban) | Creates markdown-backed Kanban boards for task and project management |
| [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | Query and render data from notes using DQL or JavaScript, powering dynamic widgets like exam deadlines and grade averages |
| [Home Tab](https://github.com/olrenso/obsidian-home-tab) | Displays a customizable recent files grid on the homepage |
| [Homepage](https://github.com/mirnovov/obsidian-homepage) | Automatically opens a chosen note as the startup page of the vault |
| [Simple Banner](https://github.com/danieltomasz/obsidian-simple-banner) | Adds a banner image and enlarged clock/date display at the top of a note |
| [Contribution Graph](https://github.com/vran-dev/obsidian-tracker) | Renders a GitHub-style heatmap showing note activity over time |

## Setup

### 1. Copy the homepage file into your vault

Download [`Homepage.md`](./Homepage.md) from this repository and place it anywhere in your Obsidian vault (for example, in the vault root).

### 2. Install the required plugins

In Obsidian, go to **Settings → Community plugins → Browse**, then search for and install each plugin listed in the table above:

- Kanban
- Dataview
- Home Tab
- Homepage
- Simple Banner
- Contribution Graph

After installing, enable each plugin from **Settings → Community plugins**.

### 3. Add the banner image

Place your own banner image in the vault (e.g. `homepage_banner.png`) and update the `banner` property in the frontmatter of `Homepage.md` to point to it:

```yaml
banner: "[[your_banner_image.png]]"
```

### 4. Enable the CSS snippet

1. Copy [`startpage.css`](./startpage.css) into your vault's `.obsidian/snippets/` folder (create the folder if it doesn't exist).
2. Go to **Settings → Appearance → CSS snippets**.
3. Click the refresh icon if the snippet doesn't appear.
4. Toggle it **on**.

### 5. Set the page as your startup homepage

1. Go to **Settings → Homepage** (the plugin's settings tab).
2. Set the homepage file to the note you copied in step 1.
3. Restart Obsidian, or open the note manually — it will now load automatically on startup.

### 6. (Optional) Set up the exam template

If you want to use the exam-tracking widgets, create a Templater template with the following frontmatter for each exam note:

```yaml
---
tipo: esame
data: 2026-09-15
cfu: 9
voto:
---
```

Leave `voto` empty until you've taken the exam — the homepage will automatically move it from "upcoming exams" to your grade average once a grade is added.

## Customization

- **Pokémon of the day**: edit the `pokemonByDay` array in the relevant `dataviewjs` block to choose your own sprites.
- **Exam countdown window**: the progress bar assumes a 45-day countdown window; change the `45` value in the script to adjust sensitivity.
- **Colors and borders**: tweak `startpage.css` to match your own theme.

## License

Feel free to fork, adapt, and reuse this setup for your own vault.