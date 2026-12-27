# Design principles

What a D3 Cloud screen should do for the person using it. They come from building Parsec, and they guide version 2 of
this system (D-092). Each has the rule, where it came from, and a question to ask of any screen.

**If you keep only one:** the first screen says what to do next, and can say why.

These guide judgment. The gates (`check:tokens`, `check:usage`, axe) still decide what can merge, and
[`DECISIONS.md`](DECISIONS.md) still holds the exact values. Where a v1 decision disagrees with a principle, the v1
decision stands until a new entry changes it.

## 1. Answer the question, then show the data

Organize screens around what the person needs to decide or do, not around how the system stores things. Charts and
tables sit behind the answer.

- **In Parsec:** Today opens with one card for the next thing to do at the printer. Stats asks "are prints coming out
  right?" and opens the charts from there.
- **Ask:** what question does this screen answer, and is the answer visible without a click?

## 2. Build the main action around the real habit

The most prominent button is what people actually do, even when another feature is more impressive. The other way stays
available in a menu.

- **In Parsec:** prints are checked and started in Bambu Studio, so downloading the 3MF is the main action and sending
  from Parsec is in the menu.
- **Ask:** what did the person do the last five times they were here?

## 3. Interrupt only for what the app can't know

A window that demands an answer is for facts only a person has. Always offer a way to put it off. If an action can be
undone, do it without asking.

- **In Parsec:** the check after a print can't be missed, but it has "Ask me in an hour". Marking a spool empty doesn't
  ask.
- **Ask:** could the app work this out itself, or let the person undo it?

## 4. Automation explains itself

When the app decides something, it can say why in plain words. When a change would redo a lot, show the result beside
the current one and wait for a yes.

- **In Parsec:** a waiting plate says which projects are ahead of it and why. A new plan is shown next to the old one
  before it's kept.
- **Ask:** if this result surprised someone, could they find the reason here?

## 5. Settle what wins before adding a setting

Give each setting the narrowest scope that works, and decide what it beats and what beats it. A broad choice, like the
order of projects, wins over a narrow one.

- **In Parsec:** color per printer began as one setting for the whole printer, moved into each project, then stopped
  overriding project order.
- **Ask:** which existing setting could this contradict, and which one wins?

## 6. Keep it calm

- Pages hold still while they load and refresh.
- Dark by default, with a light theme. Both use neutral gray, with no blue tint.
- One format for times, one name for each thing, and names people would say aloud: "Plate 4", not #0004.
- Empty and error states say what happened and what to do next.

**Ask:** does anything move, change name or change style without a reason?

## 7. Draw it whole, then test it with messy data

Compare options for the main flows and settle every screen before a redesign is built. List what the old screens could
do, so nothing gets lost. Then run real, awkward data through the main flow before polishing around it.

- **In Parsec:** the redesign shipped as one release with that list checked by a test. Real printing still found what
  mockups couldn't: nozzle reach, wrong STL sizes, and long part names that broke the plate check.
- **Ask:** what's the ugliest real input this will get, and has it been through?
