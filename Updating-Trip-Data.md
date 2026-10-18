# Updating Trip Data

For ordinary changes, use **`trip-data.js`**.

## How to edit it on GitHub

1. Open the `orlando-2026` repository.
2. Click `trip-data.js`.
3. Click the pencil / **Edit** button.
4. Find the item you want to change.
5. Change only the value you need.
6. Keep the surrounding quotes, commas, brackets and braces intact.
7. Click **Commit changes**.
8. Wait briefly for GitHub Pages to update.
9. Refresh the web app.

## Change a park day

Example:

```js
{date:"2026-10-27", label:"Tue 27 Oct", title:"EPCOT 🌐", plan:"World Showcase, Frozen, Ratatouille, Spaceship Earth and a more relaxed Disney day.", extras:"Second Disney ticket day. Food & Wine Festival is running during the trip."},
```

You can safely change:

- `title`
- `plan`
- `extras`

For example, changing EPCOT to another park only requires editing those text values.

## Change travel dates

At the top of `trip-data.js`:

```js
trip: {
  name: "Orlando 2026 🌴",
  startDate: "2026-10-24",
  endDate: "2026-11-05",
  displayDates: "24 October – 5 November 2026",
  nights: 12
},
```

If you change the trip dates, also add/remove/update itinerary rows so the day list matches.

## Change flights

In the `flights` section, locate the relevant flight number and edit fields such as:

```js
{flight:"UA311", airline:"United", aircraft:"Boeing 757-200", from:"DUB", depart:"08:50", to:"IAD", arrive:"11:50", detail:"Duration 8h · Seats 30A, 30B, 30C"}
```

Common edits:

- `depart`
- `arrive`
- `aircraft`
- seat numbers inside `detail`
- connection wording

## Change ticket notes

Ticket cards are in the `tickets` section.

Example:

```js
{title:"Disney 3-Day Base Ticket", icon:"🏰", url:"https://disneyworld.disney.go.com/", note:"3 park days within 26–30 Oct 2026 — Animal Kingdom, EPCOT and Magic Kingdom. One park per day; no Park Hopper."},
```

You can update the `note` or `url` without touching the rest of the app.

## Important syntax tips

Do not remove:

- quotation marks `" "`
- commas between items
- curly braces `{ }`
- square brackets `[ ]`

If GitHub highlights a syntax error after an edit, undo the last change and compare it with the nearby lines.
