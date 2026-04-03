---

tags: daily-note

---
<%*
var lastDateCheck;
// Recursively find last daily note that was created
// Because sometimes I skip a daily note
async function lastNoteChecker (lastNumber) {
  let lastDateCheck = tp.date.now("YYYY-MM-DD", -lastNumber);
  let year = tp.date.now("YYYY", -lastNumber);
  let month = tp.date.now("MM", -lastNumber);
  let day = tp.date.now("DD", -lastNumber);
  let filePath = `daily-notes/${year}/${month}/${day}/${lastDateCheck}.md`;
  let fileExists = await tp.file.exists(filePath);
  if (fileExists) {
    return lastDateCheck;
  }
  // Only check last 50 days
  if (lastNumber > 50) {
    return 0;
  }
  else {
    lastNumber = lastNumber + 1
    return lastNoteChecker(lastNumber)
  }
}
let lastDate = lastNoteChecker(1);
%>
## Standup Report

![](<% lastDate %>.md#Notes)

---
## Notes

### Today's intent


### Meetings

- 

### What actually happened


## To Do

- [ ] 

### Recent

#### Project
```dataview

TASK FROM "1. Projects"

WHERE file.mtime >= (this.file.day - dur("1 months"))

AND file.name != dateformat(this.file.day, "yyyy-MM-dd")

AND !checked

AND text != ""

GROUP BY file.link

SORT file.ctime ASC

```

#### Daily
```dataview

TASK FROM "daily-notes"

WHERE file.mtime >= (this.file.day - dur("1 months"))

AND file.name != dateformat(this.file.day, "yyyy-MM-dd")

AND !checked

AND text != ""

GROUP BY file.link

SORT file.ctime ASC

```

---

### Notes created today

```dataview

  

List FROM ""

WHERE file.cday = this.file.day

AND file.name != dateformat(this.file.day, "yyyy-MM-dd")

SORT file.ctime asc

  

```

### Notes touched today

```dataview

  

List FROM ""

WHERE file.mday = this.file.day

AND file.cday != this.file.day

AND file.name != dateformat(this.file.day, "yyyy-MM-dd")

SORT file.mtime asc

  

```