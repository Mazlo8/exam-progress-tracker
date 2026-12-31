# Exam progress tracker

A one-page tracker for four exams in the 3rd semester at TU Hamburg: Numerical Mathematics I, Mathematics III, Engineering Mechanics III and Thermodynamics. It shows how much is finished, the days left, a weekly study plan and what to do next. Every rating starts at 0.

## Start

1. Press **Code**, then **Download ZIP**, and unzip it.
2. Double-click `index.html`. It opens in your browser. There is nothing to install.

Keep `index.html`, `emblem.jpg` and `thumb.jpg` in the same folder.

## Fill it in

The page has no input fields. You change the text in `index.html`:

1. Open `index.html` in a text editor (Notepad works).
2. Change only the part between `/* DATA` and `/* END DATA */`.
3. Save, then reload the page in the browser.

If you use an AI assistant, you can give it the file and say what you studied. The comments in the file explain the format.

### Rate a section

The two numbers after the date are the **status** and the **rating**:

```js
["3","Linear systems","7–10 Jan",0,0,"Gaussian elimination ...",""]   // not started
["3","Linear systems","7–10 Jan",1,2,"Gaussian elimination ...",""]   // in progress, rating 2
```

| Status | Meaning | | Rating | Meaning |
|---|---|---|---|---|
| 0 | not started | | 0 | not started |
| 1 | in progress | | 1 | seen it |
| 2 | done | | 2 | works with help |
| | | | 3 | mostly right alone |
| | | | 4 | right alone |
| | | | 5 | exam-ready within the time |

### Add a skill, a result or a next task

Each subject has these three lists:

```js
skills:[["Newton interpolation",3,"Watch the signs."]],
results:[["Old exam, problem 2","10 Jan 2027",8,14,"Forgot the units."]],
next:["Splines","One old exam problem alone"]
```

### Change the plan

- `start`: the first day of your plan. Set it to the day you begin, or the days before it turn red.
- `exam`: the exam date of a subject.
- `normal`: your usual week, from Sunday to Saturday.
- `special`: single days that differ. This is also where you mark a day as finished:

```js
const special={"2027-01-05":["work 10–15",[["mech","Mech 3","done"],["ma","Analysis","50% finished"]]]};
```

Green means finished, yellow means partly finished, red means the day is over and nothing was marked.

## Check before you rely on it

The exam dates (9 February, 15 February, 4 March and 15 March 2027) are not confirmed. Check them with the examination office. The study hours and topic dates are only a suggestion.
