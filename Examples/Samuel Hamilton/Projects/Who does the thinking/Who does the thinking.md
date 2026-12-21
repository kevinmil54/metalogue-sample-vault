---
type: project
project: who-does-the-thinking
output-type: paper
category: [Paper]
status: Active
synthesis: ["[[Synthesis - thinking with ai]]"]
draft: ""
created: 2027-02-05
tags: [project]
example: true
---

> [!example] Example notes
> Samuel Hamilton is a made-up ML 101 student (the name comes from the farmer and inventor in Steinbeck's *East of Eden*). His notes show what the system looks like a few weeks into the course. Delete the `Examples` folder whenever you like.

Metalogue: [[Who does the thinking - metalogue]]

%% project: a short word, the same on every note you want collected here, for example final-project. synthesis: links to your synthesis notes. draft: a link to your draft note. Links in properties need quotes, like "[[Note title]]". %%

## What this is for

- A 1,500-word essay for the ML 101 course blog, due February 17
- Readers: other students who use AI for coursework and haven't thought about it much

## Central claim

AI doesn't simply make students think less. It moves the thinking to checking, and that part is easy to skip, so how you use it matters more than whether you use it.

## Outline

1. Opening: the afternoon I checked an AI summary against the paper
	- [[Checking AI output is thinking work even when it doesn't feel like it]]
2. The worry, and what the evidence actually shows
	- [[Heavy AI users report less critical thinking, and offloading carries much of the link]]
	- [[Over-reliance means taking AI output without questioning it]]
3. Thinking moved, not removed
	- [[With AI the work moves from doing the task to checking and steering it]]
	- [[Trusting the AI goes with thinking less critically, trusting yourself with thinking more]]
4. But easier isn't as good
	- [[Less mental effort with ChatGPT came with weaker arguments]]
	- [[AI story ideas made each story better and the stories more alike]]
5. What to do: decide first, then ask
	- [[Deciding before seeing the AI's answer cuts over-reliance, but people like it less]]
	- [[AI can amplify thinking or stand in for it, depending on how it is used]]

## Notes I'm drawing on

- [[Synthesis - thinking with ai]]

## To check

- Is the Gerlich sample students, or adults of all ages?
- Page number for the "enabler rather than substitute" point in Jose et al.

## Tasks

- [x] Outline from the synthesis note
- [ ] Draft sections 1 to 3
- [ ] Draft sections 4 and 5
- [ ] Ask a classmate to read it

## Draft

Other notes in this project:

```dataview
TABLE type AS "Type", status AS "Status"
FROM ""
WHERE project = this.project AND file.name != this.file.name
SORT type ASC, file.name ASC
```

## Source material

Permanent notes that link to this note but are not linked here yet:

```dataview
LIST WITHOUT ID link(file.path, default(title, file.name))
FROM ""
WHERE contains(tags, "permanent-note") AND contains(file.outlinks, this.file.link) AND !contains(this.file.outlinks, file.link)
SORT file.name ASC
```

Synthesis notes (from the `synthesis` property):

```dataview
LIST
FROM ""
WHERE type = "synthesis" AND contains(this.synthesis, file.link)
```
