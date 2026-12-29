# What's new in spotGO

Each release of spotGO, newest first. The browser version and the desktop app pick up a new release by themselves
the next time they open online. When a release also needs a new desktop app, its entry says so.

<!--
How to add a release (read by .github/workflows/publish.yml and tools/release_notes.py):
- Add changes under "## Unreleased" as they merge, in plain words a show's lighting team would use.
- When you bump APP_VERSION for a release, rename "## Unreleased" to "## <version> (<Month day, year>)"
  and start a new empty "## Unreleased" above it. Publish refuses to run without a section for the version.
- Group a release's lines under "### New", "### Improved" and "### Fixed" (leave out any that are empty).
-->

## Unreleased

## 0.41.1 (December 28, 2026)

### Fixed
- The operator card no longer cuts off long names or values: the type gets smaller to fit, on phones and iPads.

### Improved
- Operator screens read from the top: what you are doing now, then the card for the next cue, then the one after.

## 0.41.0 (December 27, 2026)

### New
- Two intensities for robospots: type `50/100` and the spot operator is told 50% while Eos is set to 100%. Operator
  screens and printed sheets show the first number; Eos push and compare use the second. One number still sets both.

### Improved
- Dropping an Eos file on a show typed by hand now offers Compare, matching cues by their numbers.

### Fixed
- The arrows on Back and Next, the cue inspector and a few other buttons no longer show as emoji on iPhone and iPad.

## 0.40.5 (December 26, 2026)

### Improved
- spotGO no longer pings the console every few seconds, so the Eos log stays clean. It still notices a lost
  connection and reconnects. Comes with desktop app 2.2.7.

## 0.40.4 (December 23, 2026)

### Improved
- Typing values into the cue sheet, or filling in a touch card, now works out the action for you, as the command line
  does: changing the level, character, size or color reworks it, as does a time going to
  or from zero (on the command line too).

### Fixed
- Printing from the iPad app fits as many cue rows on a page as the desktop app again.
- Printing from the desktop and iPad apps no longer shaves the right-hand border of the sheet.

## 0.40.3 (December 23, 2026)

### Fixed
- Printing from the iPad app: the footer should now stay on the page it belongs to, not land on the next one.

## 0.40.2 (December 23, 2026)

### Improved
- On a tablet, the **Script** tab has one row of buttons above the page, so more of the script fits. Loading another PDF,
  the first script page, **Re-guess**, **Accept ≥ 80%** and **Columns** are under the ⚙ button.

## 0.40.1 (December 23, 2026)

### Fixed
- In shared editing, a card or cue someone has open with **Touch** now shows their outline and name, as typing does.
- With **Touch**, a tap outside a pop-over now only closes it. It no longer also opens the field underneath.
- In the iPad app (from its next TestFlight build), the Edit PIN prompt no longer squeezes the whole app up when the
  keyboard opens.

## 0.40.0 (December 23, 2026)

### New
- **Touch entry for tablets.** A **Touch** switch beside Show and Edit. With it on, tap a spot card or a cue number and it
  opens large, with buttons for action, character, intensity, size, color frame, time and location, and a keypad for cue
  numbers. Tap outside it to save, or press **Discard**. It starts on for tablets and off for computers.

## 0.39.3 (December 22, 2026)

Comes with desktop app 2.2.6. The Mac app is now signed and notarized by Apple, so it opens without the "unidentified developer" warning.

### Improved

- **The Script tab reads script PDFs the same way the Characters page does.** A PDF opened in the Script tab is read with the same reader as "Suggest from script", so the words and cue positions match.

### Fixed

- **The Eos and Share switches redraw right away when you turn them off.** They used to keep showing On until something else on the page changed.

## 0.39.2 (December 21, 2026)

### Fixed

- **Done in Show setup closes the pop-over on the Script tab.** With the experimental Script tab showing, changing something in Show setup and pressing Done left the pop-over on screen while the app treated it as closed, so none of its buttons worked until you clicked around. It now closes.

## 0.39.1 (December 21, 2026)

### Fixed

- **Done in Show setup works after you edit a field.** Pressing Tab from a field you had just changed (a spot, scene, color or action) could leave the focus nowhere, so Done and the other buttons seemed dead until you clicked around. The focus now stays where Tab sent it. On a long show Done also redrew the cue sheet twice and now redraws it once.

## 0.39.0 (December 21, 2026)

### New

- **Suggest characters from the script.** On the Characters page, "Suggest from script" reads a script (a PDF or a text file) and lists the names that speak, with how many occurrences each has. The frequent ones are ticked, the rare ones are not, and names already in your list are left out. Reading a PDF needs an internet connection; a text version works offline.
- **Script (experimental).** Turn it on in Tools > Experimental features. A Script tab shows your script PDF with each spot cue in the margin. spotGO reads the script's words and guesses where each pick up and fade out falls (an entrance in the stage directions, or a character's first or last line), shows how sure it is, and lets you drag any cue to the right word. Cues stay tied to the words, so a reprinted or lightly revised script still lines up. You can also click the script to add a cue row where the cue belongs, with the character filled in when you click a name. Off by default; nothing changes until you switch it on.

### Fixed

- **Typing a cue number on a new row and pressing Tab now goes to the next field.** It used to jump up to the view buttons at the top of the page.
- **Dragging a spot card whose action is empty works again.** A card with no action typed in it can be picked up and moved like any other.

## 0.38.0 (December 17, 2026)

### Fixed

- **Leaving a host no longer says the show is still shared.** The show name now reads "(no longer shared)", so nobody thinks edits are still going to the host.
- **A computer that was away from a shared show no longer overwrites the host's edits when it comes back.** Before, a computer that dropped off and returned could put its old copy of the show over what the host had changed. Now only what that computer changed while away is sent back. If it changed something the host also changed, it asks which to keep, and the host sees a note that changes were added.
- **Joining a host never throws away your open show without asking.** If the show open on your computer has unsaved changes, you can save it as a copy, discard it, or not join. After leaving a host and joining again, you choose whether to add your changes, save them as a copy, or discard them, and adding them needs edit access on the host.

## 0.37.0 (December 17, 2026)

Desktop app 2.2.5 (Mac and Windows). The Windows installer is now signed.

### Improved

- **The Windows desktop app installer is now signed.** Windows shows who published it, and SmartScreen is less likely to warn when you install.

### Fixed

- **Label all cues no longer creates cues.** Spots with no card in a cue get no label, and if the console asks to create a cue, spotGO declines and skips it instead of confirming. Other pushes are unchanged. The push summary says how many cues were skipped.

## 0.36.0 (December 16, 2026)

Desktop app 2.2.4 (Mac and Windows). The desktop app needs this update for operator screens to work again.

### Improved

- **Importing an Eos show file now fills in Eos sync setup.** The cue list you import from becomes the Default (main) cue list, and each spot taken from its own cue list gets that list.

### Fixed

- **Set up spot cue lists on Eos now also turns on OOS sync for the main list.** It sends "Cue N / Execute OOS_Sync Enable" for the main (primary) cue list as well as for each spot list.
- **Reading cues from Eos follows your primary cue list.** Compare cues with Eos, the live changes and deletes from the console, and the operator screens now use the Default cue list from Eos sync setup, not always cue list 1.
- **Operator screens show the cues again.** A phone, iPad or browser operator screen on a host stopped updating, and sat on "No helper" or an empty card, while editing computers worked fine. The operator page now loads and follows the show and the console as before.

## 0.35.1 (December 16, 2026)

Desktop app 2.2.3 (Mac and Windows).

### Improved

- **The desktop app checks for updates as it opens.** A short "checking for updates" screen shows on launch, and the newest spotGO page opens straight away once the check is done. The desktop app also now includes the helper that lets operator screens on a host say Live spotGO.

### Fixed

- **Spot cue list setup now sends the OOS sync command the way Eos writes it.** The command is "Execute OOS_Sync Enable" (with an underscore), matching what the Eos console records.

## 0.35.0 (December 16, 2026)

Desktop app 2.2.2 (Mac and Windows).

### Fixed

- **An operator screen on a host always says Live spotGO.** A phone, iPad or other computer connected to a spotGO host gets its cues from the host, so it no longer switches to Live Eos when the console is the one moving. Live Eos shows only on the computer that is connected to the console itself. This needs the helper from the next release for the label to follow; older helpers keep the old wording.
- **Setting up spot cue lists on Eos no longer records a cue.** Creating a list now types just the list (for example "Cue 11 /") instead of also typing a cue 1 into it, and the main list fires each spot list with its own command instead of joining them with a plus. The preview shows the new commands.
- **The desktop app no longer skips a new version it just downloaded.** When a new version finished downloading while the app was opening, the app wrongly decided it had failed to start, went back to the older version and ignored the new one for a day. This needs desktop app 2.2.2.

## 0.34.0 (December 16, 2026)

### New

- **Set up spot cue lists on Eos from Tools.** Tools › Set Up Spot Cue Lists on Eos… creates the cue list for each spot. In the desktop app the menu item needs a newer desktop app; in the browser it is already there.

### Improved

- **The operator screen says who you are following.** The status reads Live Eos when it follows the console and Live spotGO when it follows a spotGO caller.
- **A spot alone on its own cue list sends its cue time to Eos.**
- **Setup text no longer asks you to turn on OSC RX and OSC TX.** Only the OSC TCP Format setting is listed.

### Fixed

- **Command line: Full and Out end the level command.** Typing F or O after a level no longer carries on into the next part.

## 0.33.0 (December 16, 2026)

### Improved

- **Master sheet uses the spotGO three-column layout.** Spot headers sit above their columns, matching the cue sheet.

### Fixed

- **Eos sync setup keeps focus when you tab out of a field.**

## 0.32.0 (December 15, 2026)

Comes with desktop app 2.2.1. The New, Open, Save and Save As shortcut fix needs it.

### Improved

- **Dragging a classic cue card shows the spot card.** The drag picture is the spot card, held at the pointer.
- **Go to cue works all the time.** Cmd+G (Ctrl+G on Windows) or Tools › Go to cue… no longer needs Virtual GO. With Virtual GO off it jumps the sheet to the cue you type, like Jump to LQ; with it on, the cue still goes live.

### Fixed

- **Share and Join host are back on Windows.** The desktop app on Windows was hiding the Share and Join host switches in the connection panel.
- **New, Open, Save and Save As shortcuts work in the desktop app.**

## 0.31.0 (December 15, 2026)

Comes with desktop app 2.2.0. Open recent and the unsaved-changes check on close need it.

### New

- **The spotGO logo prints at the foot of every sheet.** It sits under the date and show title, small enough to leave the cue rows alone, and it can't be turned off. **Print sheets › Footer logo** moves it left, center or right.

- **File > Open recent.** The File menu lists the last 10 shows you opened or saved. In the desktop app it works on every
  computer; in Chrome and Edge the browser asks once to let spotGO back into the file. Clear recent list empties it.

### Improved

- **Unsaved changes are checked when you close.** The desktop app asks before closing the window or quitting with
  unsaved changes. On iPhone and iPad, where a page can't ask, the recovery copy is now saved the moment you switch apps
  or leave, so a show you didn't save comes back with Recover.
- **Dragging a spot card shows just the card.** The drag picture is the spot card, not the whole cue row.
- **Less clutter in the connection panel.** The "Uses the helper on this computer" line is gone.

### Fixed

- **Printed sheets show the same action icons as the cue rows.** Print and print preview now use the icon picked in Show setup > Actions (or the automatic one) exactly as it appears on screen.

## 0.30.0 (December 12, 2026)

### Improved

- **Cue card dropdowns work with the keyboard.** The Action, Character, Color, Size and Scene lists are now drawn by spotGO,
  readable in light and dark. Arrow to an option and press Enter to take it (Enter does not commit the card until you press
  it again), or press Tab to take it and move on.
- **Move around after committing a card.** After Enter, the card stays selected: arrow keys move between cards and cues,
  Enter or F2 starts typing again, and Escape goes back to the card.
- **Command line:** the first arrow press on a blank entry lands on the first option, and Tab takes it, even when it is the
  only one.

### Fixed

- Clicking another card while editing one now starts editing it right away. It used to take two clicks.
- Printed standby cards now show the color, size, level, time and location of the cue they stand by for, in grey like
  other tracked values. Only the character printed before.
- The field dropdown list was filled with white in light mode, so the options could not be read.

## 0.29.0 (December 13, 2026)

### New

- **Standby action.** Give a spot a Standby card on the cue where you want to call the standby, pick Standby in the action
  list or type K on the command line. The card looks forward to that spot's next spot cue (skipping color changes) and
  shows its character, location, color, size, level and time in teal italics as a reference: nothing is recorded or
  pushed to Eos, and it follows if that cue is edited, moved or deleted. When the cue the standby sits on goes, the spot
  operator's screen goes to Standby for that cue, the same Standby it shows today. Standby cards print by default
  (Print sheets › Standby cards turns it off), and Space GO stops on them. Operator screens on a desktop app host need
  desktop 2.1.2.
- **User manual.** Help › User manual opens a manual that covers building a cue sheet, the operator screens, Eos sync
  and printing. It also describes the Standby action and the iPad cue list.

### Improved

- **Cue list on iPad.** On an iPad held sideways, the operator screen shows the whole cue list beside the card, with the
  Standby and live cues marked.

## 0.28.0 (December 12, 2026)

### New

- **What's new window.** After spotGO updates itself, a window lists what changed since the version you last used. Close it
  with Got it, and open it again any time from Help › What's new.
- **See who is editing where.** In shared editing, the card or cue field someone else is typing in gets an outline in
  their color with their name on the corner, on every screen. It clears when they leave the field or disconnect. It only
  warns: nothing is locked, and the later edit still wins. It does not show in print or on operator screens. Hosts on
  the desktop app need the next desktop release for this.
- **The live cue shows on joined computers.** A computer joined to a host now marks the live and next cue and offers
  Jump to live cue from the host's console, without turning on Eos itself, and a screen that joins late sees the live
  cue right away. Hosts on the desktop app need the next desktop release for the late-joiner part.

### Improved

- **The Clean sheet layout is now called spotGO.** Print sheets, the layout builder and the help text use the new name. Shows and layouts you already saved keep working. New shows start on the Classic layout.
- **Command line suggestions.** Tab takes the suggestion you arrowed to on a blank entry, and Enter keeps exactly what
  you typed.

## 0.27.1 (December 12, 2026)

### Improved

- **Resize the LQ column.** Drag the right edge of the LQ heading to make it wider or narrower, and double-click to
  reset it, as with the spot columns.
- **Spot frames are filled with their color.** The color frames at the top of each spot column now show their color,
  so they read at a glance.
- **Narrower classic cards.** The spotON classic card starts at a width closer to the original, and keeps its own saved
  column widths, separate from the compact card.

### Fixed

- **Dragging a spot column follows the mouse.** Columns now keep exactly the width you set, so the edge stays under
  the pointer, and typing in a field no longer changes a column's width, on either card layout.
- **Classic cards had a double border.** The thin cell lines around each card are gone, so the card border is the
  only line, as in Spot On.
- **Enter in the command line stays on the row.** It commits the change and stays where you are, so you can make
  several changes to one cue in a row. Use the arrow keys to move to another cue.
- **Jump to live cue stays hidden without Eos.** Turning on Space GO no longer shows it when there is no console
  connected.

## 0.27.0 (December 12, 2026)

### New

- **Terms of use on first run.** The first time spotGO opens on a device it shows a short "provided as is, no warranty, use
  at your own risk" notice with an Accept button, and asks again if the wording changes. Help › Terms of use… shows it
  again any time.

- **Join Discord from the Help menu.** Help › Join Discord opens the spotGO Discord invite in your browser, where you
  can ask questions, share ideas and hear about new releases. Desktop apps from before this release copy the link
  instead, for you to paste into a browser.

- **spotON classic cue cards.** Each spot entry on the cue sheet now has the fields where Spot On puts them: action, level
  and icon across the top, the character beside the location, then color, size and time, with the note across the bottom.
  Open Display options and pick Compact under Cue card layout to keep the tighter card. It is saved on each device, not
  in the show.

### Improved

- **Color change bars print at the first chance to change.** On Clean and custom sheets, a spot's color change bar now
  prints right after the last cue in the old color, such as the cue the spot goes out in, so the operator can change
  color while the spot is dark. Before, it printed right before the cue that uses the new color. A change with no cues
  in between prints where it did. Each spot's first color now prints at the top of the sheet, before the first cue.

- **Spot cards only where a spot has a cue.** On the cue sheet, a spot that is off or only tracking no longer shows a
  card, so you can see at a glance where cues are placed. Click or tab into the empty space and the card comes up to
  type into; hovering outlines it so it still looks clickable.

- **Lighter console search.** While the Eos window is open, spotGO now asks the network for consoles far less often:
  once per network instead of also over VPN links, every 10 seconds instead of every 3 once a console is found, and
  Nomad on the same computer gets one request instead of two and shows up once instead of twice. Needs the next desktop app.

- **Keys for editing a spot entry.** On the cue sheet, Escape now cancels an edit and puts the old value back. Enter
  saves and stops editing, so a one-off change no longer opens the same field on the next cue. Tab and Shift+Tab save
  and move between fields. To fill down a column, Cmd+Enter (Ctrl+Enter on Windows) saves and opens the same field on
  the next cue, adding a cue at the end of the sheet; with Shift it goes to the cue above.

- **New reticle icons.** The app, document and browser tab icons now use the reticle O. The desktop apps pick the new icon up with the next desktop release.

### Fixed

- **Cue sheet on older Macs.** The desktop app for OS X 10.11 to macOS 10.14 draws the cue sheet correctly again, and the
  highlights in settings and the connection pill use plain colors there. Nothing changes on other computers. This is
  the last desktop app for those Macs (desktop 1.0.5); macOS 10.15 and later use the current desktop app.

## 0.26.1 (December 10, 2026)

### New

- **Go to cue in Virtual GO.** While Virtual GO is on, Cmd+G (Ctrl+G on Windows) or Tools › Go to cue… asks for a cue
  number, as on the console, and makes that cue live on the sheet and on operator screens. Space then fires the next
  spot cue after it. Leave the number empty to go to the selected cue.

### Improved

- **Re-follow Eos after a virtual GO.** When Virtual GO or Go to cue takes the sheet away from the cue the console says
  is live, the Jump to live cue button turns into **Re-follow Eos** (also in Tools). It puts the console's cue back live
  on the sheet and operator screens. A GO from the console still takes over on its own. Jump to live cue now also shows
  when Virtual GO is on without Eos.

### Fixed

- **Cues recorded or deleted on the console are picked up again.** Eos names the cues after a newly recorded cue, and
  the cue after a deleted one, as a range (for example "8-10"). spotGO took any range as "changed in many places" and
  offered Compare instead. It now reads the cues in the range. A cue deleted on the console is now also removed from
  the sheet: Eos answers a cue that is gone in a way spotGO did not recognise.
- **Printed pages keep their footer.** In the desktop app on a Mac, a full page could print a little longer than
  planned, so its footer and page number fell off the bottom of the paper. Pages now leave a little room spare.
- **The first page of each sheet no longer runs off the paper.** The show logo could still be loading when the app
  cut the sheets into pages, so the page with the header was planned too short. Print now waits for the logo first.

## 0.26.0 (December 10, 2026)

Comes with desktop app 2.0.3.

### New

- **Use the host's console from a joined computer.** A computer that joined a host can now run Compare cues with Eos,
  Read palette labels, Compare as we run and Check cue through the host's Eos connection. Pushes to Eos from a joined
  computer are sent to the host, which checks them against your preview and writes them itself, one push at a time.
  The host sees a banner naming who asked and can stop the push. A new **Editors can push to Eos** switch on the host
  (next to Lock everyone to Show) turns this off. Desktop app hosts need desktop app 2.0.3 for this.
- **Virtual GO.** Turn it on with Alt+G, Tools › Virtual GO, or the Space GO button above the cue sheet. Space then
  fires the next cue that has a spot action: the cue sheet marks it live and operator screens play their GO and the
  next Standby, as if the console had fired it. A real GO from the console takes over again.
- **Cues recorded or deleted on the console show up on their own.** While connected, spotGO picks up cues recorded
  or deleted on the console from the console's own change notices, without polling (Eos menu › Pick up cues recorded
  or deleted on the console).
- **GAM gel swatches.** Type a GAM number (`G250`, `GAM 250`, `GamColor 250`) and its swatch fills in, the same as
  Rosco and Lee numbers.
- **Style your print layouts.** The layout editor has a new Style section: font, cell borders (none, around the
  table, or every cell), the lines between cues (weight, solid, dashed or dotted, and color), rounded corners, the
  colors of scene, song and act bars and of the edit highlight, and an option to fill the color cell with the gel
  color. Existing layouts keep their look.
- **Page numbers.** A Page number block for headers and footers shows "Page 2 of 5", "Page 2" or "2 / 5", counted
  for each sheet.
- **Fold away the cue inspector.** The bar between the cue sheet and the inspector folds it out of the way and opens
  it again. Each computer remembers its choice.

### Improved

- **The live cue shows as soon as you connect.** Connecting to Eos in the middle of a show now marks the live and
  pending cues right away, instead of waiting for the next GO.
- **Gentler on big cue lists.** Compare cues with Eos asks the console for a few cues at a time, and Read palette
  labels do the same, so a list of thousands of cues no longer arrives at the console all at once. A slow console still finishes the read.
- **Quieter console discovery.** spotGO only looks for consoles on the network while the Eos panel or the console IP
  box is open.
- **Eos 3.3.9 and later.** The helper connects on the newer OSC port (3038) and falls back to 3037 for older
  consoles on its own.
- **Operator screens.** The Standby tag pulses amber again.
- **Master sheets.** A color change on a master sheet is one bar per cue, over each changing spot's own columns,
  instead of a stack of full-width bars.

### Fixed

- Layout editor: holding a Width arrow no longer crashes the editor, and dragging columns or blocks shows the
  change at once instead of after the next click.
- Classic and Classic (Pattak) footers no longer print "SPOT ON".

### Removed

- Save as HTML is gone from Print sheets. If printing is blocked inside an embedded page, spotGO now says to open
  it in its own browser tab.

## 0.25.1 (December 9, 2026)

### New

- A spot on its own Eos cue list with no cue part now gets its cue labeled on that list, from the same template as
  part labels.

## 0.25.0 (December 9, 2026)

Comes with desktop app 2.0.2.

### New

- **Find consoles on the network.** While the Eos panel or the console IP box is open, every Eos console and Nomad
  that answers shows as a button with its name and IP. Click it to connect, with no address to type. The console
  answers when Setup › Network › Interface › Visible to remotes is on.

### Improved

- **Compare cues with Eos** (was Insert cue rows from Eos) now also cleans up after cues deleted on the console. An
  empty row for a deleted cue is removed. A row that still has spot cards stays, with a red box and X over the cue
  number, until the cards are moved. If more than half of the sheet's console cues seem to be missing, spotGO asks
  before changing anything, and a read that times out never deletes.

## 0.24.2 (December 9, 2026)

### Improved

- Show setup opens, closes and switches sections much faster on big shows.

## 0.24.1 (December 9, 2026)

Comes with desktop app 2.0.1.

### Fixed

- Mac app: printed sheets get their headers and footers on every page, and use the chosen paper size, orientation
  and margins.
- Mac app: dropping files on the window imports them again.

## 0.24.0 (December 9, 2026)

Comes with desktop app 2.0, a new desktop app with the spotGO helper built in.

### New

- **Desktop app 2.0.** The same spotGO in its own window, with no Node.js or Terminal window needed. It updates itself
  from signed releases: it finds a new version, asks, then installs and restarts.
- The Eos and Share switches now really turn the console connection and sharing off, not just what the window shows.
  The desktop app starts with both off, so nothing reaches the console or the network until you turn them on.
- On Windows, the installer adds a firewall rule for private and work networks so other computers can join without a
  prompt.

### Improved

- **Delete empty cue rows** removes every row with no spot cards, even if it has a cue number, label, page or notes.
  Undo brings them back.
- The debug log names the desktop app's web view and its version.

## 0.23.0 (December 9, 2026)

### Improved

- **spotONgo is now spotGO.** Show files save as `.spotgo`. Older `.spoton` files still open, and the first Save asks
  for a new `.spotgo` file instead of writing over the old one.

## 0.22.0 (December 8, 2026)

### New

- **Find shows nearby.** Every computer running the helper (the desktop app or Start spotGO) shows up in Join host,
  so joining another computer needs no address. Phones and iPads still use the QR code or address.
- **Debug log.** Help › Debug log keeps a record of what spotGO sent and received, for support. Copy or save it from
  the dialog.

### Improved

- The Eos helper is now called the spotGO helper, since it also shares the show and serves operator screens.

## 0.21.2 (December 8, 2026)

### Fixed

- Levels from 1% to 9% pushed to Eos are sent as `01` to `09`. Eos read `At 8` as 80%.

## 0.21.1 (December 8, 2026)

### Improved

- Reading palette labels keeps going while the console answers, so long palette lists on a busy console finish.
- Palette number boxes open a list of the console's palettes that scrolls, filters as you type and works with the
  arrow keys.
- Eos push and label items are greyed out while the console isn't connected, and the right-click menu says why.
- Part labels default to spot, action, who, where and size.

## 0.21.0 (December 8, 2026)

### New

- A **- Frame** button in Followspots setup removes a spot's last color frame once it has more than six.

### Improved

- Eos sync uses OSC user 0 (the background user) by default.
- Pull cues from Eos is now **Insert cue rows from Eos**, and it is also in the Tools menu.
- A push sends every value typed on each spot card, so a block or console edit can't leave one out.
- Scenes from an Eos import stay in cue sheet order.

### Removed

- Follow the console's cue list. It didn't pick up new cues reliably on a real console and slowed pushes down.

## 0.20.0 (December 7, 2026)

### Improved

- Eos sync pushes are much faster, and a **Stop push** button (or Escape) stops one part way.

### Fixed

- Pull cues from Eos no longer stops after a few cues, and shows a spinner with how many cues have answered.
- Buttons no longer miss a click when the screen redraws while you press them.

## 0.19.1 (December 7, 2026)

### Fixed

- The desktop app's cue sheet loads again.

## 0.19.0 (December 7, 2026)

### New

- Eos sync can follow the console's cue list and add rows for newly recorded cues. (Removed again in 0.21.0.)

## 0.18.0 (December 7, 2026)

Comes with desktop app 1.0.4.

### New

- **Edit highlights.** Every value changed on the cue sheet gets a highlighter mark. Tools › Clear edit highlights
  clears them. Printed sheets can highlight edits or print only the edits, and Classic sheets check the entry's box
  in magenta.
- **Edit history.** Right-click a spot entry or cue and choose View edit history to see who changed what, and when.
  Set your name in Display options, or spotGO uses the computer's name.
- A **Show edit highlights** switch in Display options hides the marks on this device.

## 0.17.0 (December 7, 2026)

### New

- **Compare an Eos file with the show.** Drop an Eos file on a show that was imported from Eos to see every
  difference: levels, times, characters, colors, sizes, labels, scenes and deleted cues. Keep spotGO's value or take
  the console's, and print a checklist of changes to make on the console.
- Eos import reads each channel's own intensity time from show files and ASCII exports.

## 0.16.1 (December 7, 2026)

### Fixed

- Eos sync accepts OSC user 0.

## 0.16.0 (December 7, 2026)

### New

- Label cue parts on Eos from the cue sheet: right-click a spot cell, or use Tools › Label all cue parts on Eos.

### Improved

- Pushes answer the console's confirm prompt when adding a part to a cue.
- Compare as we run checks intensity only.
- Double-click a value on the command line to edit it again.
- Edit fields on the cue sheet no longer draw over their neighbours.

## 0.15.0 (December 7, 2026)

### New

- **Eos sync setup** in Tools, and push one spot, one cue or the whole show to Eos from the cue sheet or its
  right-click menu, with a preview first. Part labels come from a template.
- **Jump to live cue** button above the cue sheet while Eos is on.
- **Operator screens** lead with the action and what it changes (new color, character, size or level). When the cue
  goes, the card flashes green and a wipe runs over the fade time, then the next action comes up on standby.

### Improved

- A bare number typed as a level becomes a percentage (80 becomes 80%), and a bare time becomes seconds.
- The LQ column is narrower, with the full label on hover.

## 0.14.0 (December 7, 2026)

### New

- **Tools menu** with Delete empty cue rows and Eos sync. Show settings is renamed Show setup.
- **Action icons.** Pick an icon for each action in Show setup › Actions, or None for text only. It shows on the cue
  sheet, operator screens and printed sheets.

### Improved

- The note in a spot cell grows when you widen the column, and the color and size fields are wider.

## 0.13.0 (December 7, 2026)

### New

- Drag the edge of a spot heading to resize that column. Double-click the edge to reset it.
- Display options adds spot order, left to right or right to left.
- Reorder the Colors table with up and down arrows.

### Improved

- Imports start with the file picker and open over the cue sheet. Cancel leaves you where you were.
- The app uses the Cabin font everywhere, so it looks the same on every computer.
- Follow Eos and Share are independent: following the console no longer shares the show.

## 0.12.0 (December 7, 2026)

### New

- **File menu** with New, Open, Save, Save As, the Eos and FileMaker imports, and the FileMaker export.

### Fixed

- The command line shows changes in the cell as you type again.
- Up and Down arrows move between cells again.
- A click between fields keeps the spot entry open.

## 0.11.0 (December 7, 2026)

### Improved

- The command line shows each key as its full command name (Level, Time, Character...), like an Eos command line.
- Eos tracking colors is now called Highlight tracking values.
- Typing a gel number fills in its swatch only. The Description column is for your own name for the color.
- Switching to Show mode no longer turns on Follow Eos or sharing.

## 0.10.1 (December 6, 2026)

### New

- **Show / Edit switch** in the status bar (Cmd+E or Ctrl+E). Show locks the sheet against changes while following
  the console keeps going. The host can lock every other computer to Show.

### Improved

- Lighter type on the cue sheet, and clicking into a cell no longer changes its size.

## 0.10.0 (December 6, 2026)

### New

- **Show settings** opens over the cue sheet, with Production, Followspots, Characters, Color frames, Beam sizes,
  Scenes and songs, Actions and Eos sync.
- **Eos sync.** Map each spot to its channel and each character, color and size to a palette, push the selected cue,
  scene or whole show to Eos, and compare the console with the sheet as the show runs.
- Spot entries read as values, with tracked values in magenta and level changes in blue or green.
- A View pop-over with light, dark or auto, and the tracking colors switch.

## 0.9.0 (December 6, 2026)

### New

- **Print layout builder.** Print sheets › Customize starts your own layout from Clean or Classic: drag columns and
  header and footer pieces into place, stack fields, and set text size, spacing and paper, with a live preview.
  Layouts are saved with the show and can be exported.
- **Classic sheets rebuilt after Spot On**, plus Classic (Pattak).
- **Import straight from an Eos show file** (`.esf3d`), with no export needed.

## 0.8.0 (December 4, 2026)

### New

- **Show graphic** on printed sheets, set in Show setup or brought in from a FileMaker Spot On show.
- A QR code for the operator screen address in the Share panel.

### Fixed

- Long character names on printed sheets stay in their column.

## 0.7.0 (December 4, 2026)

### Improved

- Follow Eos, Share and Join host live in one connection pill at the top right that shows the connection at a
  glance.

## 0.6.0 (December 4, 2026)

### New

- Type a gel number (`R02`, `r2`, `L201`) in a spot's color frames, perm color or the Colors table and its swatch
  fills in.

## 0.5.0 (December 4, 2026)

### New

- Mark scenes as songs or act breaks. Their headings are colored on the cue sheet and printed sheets.
- **Jump to scene** scrolls the cue sheet to a scene's first cue.

## 0.4.0 (December 4, 2026)

### New

- **FileMaker Spot On import and export.** Open a show straight from its Spot On FileMaker files or their exports,
  and export Merge files that Spot On imports.

## 0.3.0 (December 4, 2026)

### New

- **Command line.** Press `~` to type cues like on Eos (`A 75 I 3 W nell L DSR`). Leave the action off and it is
  worked out from what changed.

## 0.2.8 (December 3, 2026)

### Fixed

- Operator screens and shared editing work with large shows.

## 0.2.7 (December 3, 2026)

### Fixed

- Edit PIN, Join host and the console IP work in the desktop app.

## 0.2.6 (December 3, 2026)

Comes with desktop app 1.0.2.

### New

- Share the show without following Eos, and host from the desktop app.

## 0.2.5 (December 3, 2026)

### New

- **Shared editing.** Other computers open the host's address, see the show live and can edit it, optionally behind
  an edit PIN.

## 0.2.4 (December 3, 2026)

Comes with desktop app 1.0.1.

### New

- New logo and app icons.

## 0.2.3 (December 3, 2026)

### New

- The Mac and Windows desktop app, and a light and dark appearance.

## 0.2.0 (December 2, 2026)

The first release: a followspot cue sheet with Eos import, live Eos follow, operator screens, print layouts and an app
that updates itself.
