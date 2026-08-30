---
editor-width: 100
banner: "[[your_banner_image.png]]"
cssclasses:
  - hide-properties
  - dashboard
---
```dataviewjs
const kanbanName = "Kanban"; 

let container = dv.el("div", "", { cls: "breadcrumbs-wrapper" });
let btn = document.createElement("button");
btn.textContent = "Apri Kanban";
btn.className = "ready elegant-btn"; 
btn.style.cursor = "pointer";

btn.onclick = () => {
    app.workspace.openLinkText(kanbanName, "", true);
};

container.appendChild(btn);
```

<div style="height: 10px;"></div>

```dataviewjs
// === MINI STATISTICHE VAULT ===
let container = dv.el("div", "", { cls: "vault-stats" });
container.style.display = "flex";
container.style.justifyContent = "center";
container.style.gap = "30px";
container.style.flexWrap = "wrap";
container.style.fontSize = "0.95em";
container.style.opacity = "0.85";
container.style.margin = "10px 0 20px 0";
container.style.fontFamily = "var(--font-monospace)";

// --- Numero totale di note ---
let totalNotes = dv.pages().length;

// --- Task completati oggi ---
// Conta i checkbox completati (- [x]) nelle note modificate oggi
const today = new Date();
today.setHours(0, 0, 0, 0);

let tasksCompletedToday = 0;
for (let page of dv.pages()) {
    let mtime = page.file.mtime;
    if (mtime && mtime.toJSDate) {
        let mdate = mtime.toJSDate();
        mdate.setHours(0, 0, 0, 0);
        if (mdate.getTime() === today.getTime()) {
            let completedTasks = page.file.tasks.where(t => t.completed);
            tasksCompletedToday += completedTasks.length;
        }
    }
}

// --- Streak di giorni consecutivi con almeno una modifica ---
let modDates = new Set();
for (let page of dv.pages()) {
    let mtime = page.file.mtime;
    if (mtime && mtime.toJSDate) {
        let d = mtime.toJSDate();
        d.setHours(0, 0, 0, 0);
        modDates.add(d.getTime());
    }
}

let streak = 0;
let cursor = new Date();
cursor.setHours(0, 0, 0, 0);

while (modDates.has(cursor.getTime())) {
    streak++;
    cursor.setDate(cursor.getDate() - 1);
}

// --- Costruzione delle statistiche ---
function makeStat(icon, value, label) {
    let stat = document.createElement("div");
    stat.style.display = "flex";
    stat.style.alignItems = "center";
    stat.style.gap = "6px";

    let text = document.createElement("span");
    text.innerHTML = `${icon} <b>${value}</b> ${label}`;
    stat.appendChild(text);
    return stat;
}

container.appendChild(makeStat("📝", totalNotes, "note"));
container.appendChild(makeStat("🔥", streak, streak === 1 ? "giorno di streak" : "giorni di streak"));
```
<div style="margin-top: -40px;"></div>


```search-bar
show recent files
```

<div style="height: 10px;"></div>

```dataviewjs
let row = document.createElement("div");
row.className = "exam-stats-row";
row.style.display = "flex";
row.style.flexWrap = "wrap";
row.style.gap = "16px";
row.style.alignItems = "stretch";
row.style.width = "100%";
row.style.marginLeft = "0";
row.style.marginRight = "0";
row.style.boxSizing = "border-box";

// ---------- COLONNA 1: PROSSIMI ESAMI ----------
let examCol = document.createElement("div");
examCol.style.flex = "1 1 calc(50% - 8px)";
examCol.style.minWidth = "260px";
examCol.style.maxWidth = "100%";
examCol.style.boxSizing = "border-box";
examCol.style.padding = "12px";
examCol.style.border = "1px solid var(--background-modifier-border)";
examCol.style.borderRadius = "10px";

let examTitle = document.createElement("div");
examTitle.textContent = "📚 Prossimi esami";
examTitle.style.fontWeight = "bold";
examTitle.style.marginBottom = "10px";
examCol.appendChild(examTitle);

const today = new Date();

let allExamPages = dv.pages()
    .where(p => p.tipo && p.tipo.toString().toLowerCase() === "esame" && p.data);

let upcomingExams = allExamPages
    .where(p => p.voto === undefined || p.voto === null)
    .array()
    .map(p => {
        let examDate = new Date(p.data);
        let diffDays = Math.ceil((examDate - today) / (1000 * 60 * 60 * 24));
        return { file: p.file, diffDays };
    })
    .filter(e => e.diffDays >= 0)
    .sort((a, b) => a.diffDays - b.diffDays);

if (upcomingExams.length === 0) {
    let empty = document.createElement("div");
    empty.textContent = "Nessun esame in programma";
    empty.style.opacity = "0.6";
    empty.style.fontSize = "13px";
    examCol.appendChild(empty);
} else {
    for (let exam of upcomingExams) {
        let item = document.createElement("div");
        item.style.marginBottom = "12px";

        let labelEl = dv.el("div", exam.file.link);
        labelEl.style.fontSize = "13px";
        labelEl.style.marginBottom = "4px";
        item.appendChild(labelEl);

        let daysText = document.createElement("span");
        daysText.textContent = exam.diffDays === 0 ? " — oggi!" : ` — tra ${exam.diffDays} giorni`;
        daysText.style.fontSize = "12px";
        daysText.style.opacity = "0.7";
        labelEl.appendChild(daysText);

        let barBg = document.createElement("div");
        barBg.style.width = "100%";
        barBg.style.height = "8px";
        barBg.style.background = "var(--background-modifier-border)";
        barBg.style.borderRadius = "4px";
        barBg.style.overflow = "hidden";

        let percent = Math.min(100, Math.max(5, 100 - (exam.diffDays / 45) * 100));
        let barFill = document.createElement("div");
        barFill.style.width = `${percent}%`;
        barFill.style.height = "100%";
        let hue = 120 - (percent / 100) * 120;
        barFill.style.background = `hsl(${hue}, 70%, 45%)`;
        barFill.style.transition = "width 0.3s ease";

        barBg.appendChild(barFill);
        item.appendChild(barBg);
        examCol.appendChild(item);
    }
}

// ---------- COLONNA 2: MEDIA VOTI ----------
let gradeCol = document.createElement("div");
gradeCol.style.flex = "1 1 calc(50% - 8px)";
gradeCol.style.minWidth = "260px";
gradeCol.style.maxWidth = "100%";
gradeCol.style.boxSizing = "border-box";
gradeCol.style.padding = "12px";
gradeCol.style.border = "1px solid var(--background-modifier-border)";
gradeCol.style.borderRadius = "10px";

let gradeTitle = document.createElement("div");
gradeTitle.textContent = "🎓 Media voti";
gradeTitle.style.fontWeight = "bold";
gradeTitle.style.marginBottom = "10px";
gradeCol.appendChild(gradeTitle);

let doneExams = allExamPages
    .where(p => p.voto !== undefined && p.voto !== null && p.cfu !== undefined && p.cfu !== null)
    .array();

if (doneExams.length === 0) {
    let empty = document.createElement("div");
    empty.textContent = "Nessun esame registrato";
    empty.style.opacity = "0.6";
    empty.style.fontSize = "13px";
    gradeCol.appendChild(empty);
} else {
    let totalVoti = 0;
    let totalCfu = 0;
    let weightedSum = 0;

    for (let e of doneExams) {
        totalVoti += Number(e.voto);
        totalCfu += Number(e.cfu);
        weightedSum += Number(e.voto) * Number(e.cfu);
    }

    let mediaAritmetica = (totalVoti / doneExams.length).toFixed(2);
    let mediaPonderata = (weightedSum / totalCfu).toFixed(2);

    function makeStatLine(label, value) {
        let line = document.createElement("div");
        line.style.fontSize = "14px";
        line.style.marginBottom = "8px";
        line.innerHTML = `${label}: <b>${value}</b>`;
        return line;
    }

    gradeCol.appendChild(makeStatLine("Media aritmetica", mediaAritmetica));
    gradeCol.appendChild(makeStatLine("Media ponderata", mediaPonderata));
    gradeCol.appendChild(makeStatLine("Esami sostenuti", doneExams.length));
    gradeCol.appendChild(makeStatLine("CFU totali", totalCfu));
}

row.appendChild(examCol);
row.appendChild(gradeCol);
dv.container.appendChild(row);
```

<div style="height: 35px;"></div>


```contributionGraph
title: Note Contributions
graphType: month-track
dateRangeValue: 1
dateRangeType: LATEST_MONTH
startOfWeek: 0
showCellRuleIndicators: true
titleStyle:
  textAlign: center
  fontSize: 15px
  fontWeight: normal
dataSource:
  type: PAGE
  value: ""
  dateField:
    type: FILE_MTIME
  filters: []
  countField:
    type: DEFAULT
fillTheScreen: false
enableMainContainerShadow: false
cellStyleRules: []

```


```dataviewjs
// === POKEMON PET DEL GIORNO ===
// Personalizza pure questi 7 nomi (uno per ogni giorno, 0=Domenica ... 6=Sabato)
const pokemonByDay = [
    "gengar",     // Domenica
    "pikachu",    // Lunedì
    "charizard",  // Martedì
    "lucario",    // Mercoledì
    "greninja",   // Giovedì
    "umbreon",    // Venerdì
    "darkrai"     // Sabato
];

const dayIndex = new Date().getDay();
const pokemonName = pokemonByDay[dayIndex];

let petContainer = dv.el("div", "");
petContainer.style.position = "fixed";
petContainer.style.bottom = "30px";
petContainer.style.right = "40px";
petContainer.style.zIndex = "100";
petContainer.style.pointerEvents = "none"; 

let pet = document.createElement("img");
pet.src = `https://play.pokemonshowdown.com/sprites/ani/${pokemonName}.gif`;
pet.style.width = "120px"; 

petContainer.appendChild(pet);
```
