# Agentic Software Forge

The words a Kasten and its agents use for the author's knowledge and for the work across
the author's repositories.

## The Kasten

**Kasten**:
The author's personal knowledge repository, where sessions start and from which the agent
reaches every other repository. One per world: private, work.
_Avoid_: Home Repo, vault, notes repo

**Template (ASF)**:
The Agentic Software Forge: the shared, public part that every Kasten takes in and hands
changes back to.
_Avoid_: dotfiles, base, upstream

**Area**:
A content domain of a Kasten with its own notes and hub.
_Avoid_: folder, section, category

**Hub**:
The index note of an area or of the learnings.
_Avoid_: index, overview, MOC

**Learning**:
A claim, in the author's own words, that stays true after the project it came from is
deleted.
_Avoid_: insight, lesson, takeaway

**Memory**:
A fact about the author or their way of working that holds across repositories and that
no written rule already states.
_Avoid_: preference, note

## The work

**Registry**:
The list of repositories a Kasten points into: each one's name, remote and item prefix.
_Avoid_: repo list, pointers

**Item**:
A unit of work in a repository's backlog, also its design record: an epic or a story.
_Avoid_: issue, ticket

**Epic**:
An item too big for one run of the closed loop. It consists of stories and is never built itself.
_Avoid_: feature, project

**Story**:
An item that is built and delivered as a whole and accepted with one UAT. It belongs to at most
one epic.
_Avoid_: substory

**Task**:
A step inside a story, with tests of its own. It is not an item and is not delivered alone.
_Avoid_: subtask, ticket

**Ready**:
The state of an item that is refined and approved by the author, and not yet started.
_Avoid_: ready to rock, groomed, triaged

**Board**:
The author's ordered view of what comes next and what is in progress, across repositories.
_Avoid_: kanban, queue, todo list

**Card**:
An item's place on the board.
_Avoid_: entry

**Logbook**:
The append-only chronicle of work started, noted and finished across repositories.
_Avoid_: journal, diary, changelog

**Closed loop**:
The run that takes one item from the board to a change proven by the gate.
_Avoid_: pipeline, autopilot

**Story loop**:
The closed loop as it runs for one story: a task loop for each task, the final review, the gate,
the delivery.
_Avoid_: outer loop, big loop

**Task loop**:
The part of a story loop that builds one task: tester, implementer, reviewer.
_Avoid_: inner loop, small loop

**Gate**:
The check whose success decides that a change is green: one command, or the CI where
the checks cannot run locally.
_Avoid_: CI, check, test run

**Task gate**:
A faster command a repository can name for its task loops. It gives feedback; only the gate
decides about a delivery.
_Avoid_: quick gate, unit gate
