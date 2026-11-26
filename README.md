# Accessibility training playground

A small fake application for practising accessibility checks, used in the
Accessibility Champions training. Live at
<https://sushmi21.github.io/accessibility-training-playground/>.

It exists in two versions that look the same:

- `accessible/`: the reference. Native HTML first, ARIA only where it adds something.
- `broken/`: the same screens with deliberate accessibility bugs, for self-exploration and demos.

Both are generated from one template, `src/template.html`, so they stay visually
identical. Edit the template, then run:

```sh
python3 build.py
```

The site root forwards to the accessible version, which opens on its Home page:
the primer and reading list, with links to the seeded version and to
`documentation/index.html`, where the session plans and missions live. Those
pages and `documentation/answers.html` are plain HTML and are not generated.

The playground covers name, role and state (WCAG 4.1.2), ARIA overriding native
semantics, text alternatives, keyboard access, bypass blocks (2.4.1), page titles
(2.4.2), focus order (2.4.3), focus visibility (2.4.7) and status messages (4.1.3).
The Settings page adds page structure: headings and landmarks (1.3.1, 2.4.6), link
purpose (2.4.4) and language of parts (3.1.2).
The Monitoring page is a design handed over for implementation review: the seeded
version is the handoff as received, the accessible version the revised proposal
after design review. It covers text contrast (1.4.3), content that moves on its
own (2.2.2), reflow (1.4.10), a text alternative for a chart (1.1.1), error
identification and suggestion (3.3.1, 3.3.3) and status messages (4.1.3), plus
the questions a reviewer has to ask when the design leaves states unspecified.
A second batch of panels, loaded on demand from the same page, adds only
design-level problems: timing (2.2.1), content that updates on its own (2.2.2),
use of colour (1.4.1), non-text contrast (1.4.11), images of text (1.4.5),
sensory characteristics (1.3.3), controls that appear only on hover (2.4.7),
target size (2.5.8), labels and error messages (3.3.2, 3.3.1), dragging
movements (2.5.7) and unnecessary complexity.

The Components page shows every control pattern from the keyboard interaction
cheat sheet, grouped the way the ARIA Authoring Practices Guide groups them,
with an info button at the bottom right of each card whose tooltip lists the
keys the control answers to. The accessible version is the reference here:
native HTML wherever an element exists (checkboxes styled as chips, radio
buttons styled as cards, `details` for the disclosure and the accordion,
`select` for the listbox and the select-only combobox, `input type="range"`,
`type="number"` and `type="date"`, `dialog` and the `popover` attribute), and
the ARIA pattern where there is none or where the native popup cannot be
styled (tabs, toolbar, tree view, grid, menubar, menu button, tooltip, and the
editable combobox with list autocomplete instead of a `datalist`). It covers keyboard
operation (2.1.1), no keyboard trap (2.1.2), focus order (2.4.3), focus visible
(2.4.7), on focus and on input (3.2.1, 3.2.2) and content on hover or focus
(1.4.13). The tree view appears twice: single-select, where Enter selects a
node, and multi-select (accessible version only, `aria-multiselectable`),
where Space adds a node to the selection or removes it and Enter only opens or
closes it, following the APG's recommended selection model.

The Forms page is a workshop registration form, used in Session 6. Both
versions follow the same pattern as the product: Register stays disabled until
the form is valid, errors appear when a changed field loses focus, and the
server can still reject a valid form (a "Training controls" box beside the form
simulates an email that is already registered and a network error; the box is
hidden for now; in the accessible version `taken@example.com` still triggers
the first, while the seeded version simply registers it). The
accessible version is the reference: visible labels, `fieldset` and `legend`
for the groups and for the phone number in two parts, `required`, hints and
errors linked with `aria-describedby`, `aria-invalid`, `autocomplete`, an
`aria-disabled` Register button with a visible reason that shows every error
and moves the focus to the first one when pressed, server errors at the field
or in a message that takes the focus while the form keeps its data, and a
confirmation that takes the focus after a successful submit. It covers info and
relationships (1.3.1), identify input purpose (1.3.5), label in name (2.5.3),
labels or instructions (3.3.2), error identification and suggestion (3.3.1,
3.3.3), use of colour (1.4.1), on input (3.2.2), focus not obscured (2.4.11)
and redundant entry (3.3.7).

The New agent form (`#/agents/new`, reached by URL because the New agent
button stays disabled) is checked on submit only and shows an error summary,
built the same way in both versions as the Session 6 example: a box headed
"There is a problem" takes the focus and lists every error as a link that moves
the focus to its field, each field shows its own error with `aria-invalid`, and
the accessible version adds "Error:" to the page title. Required fields carry a
red asterisk, hidden from screen readers because the fields have `required`,
and a line above the form explains it. Agent name has a placeholder and the
hint "Agent name should be a minimum of 3 characters." (linked with
`aria-describedby`), and a name shorter than 3 characters after trimming is an
error. A successful submit stays on the page: a green "Agent created" banner
with a link to the new agent takes the focus and the form is hidden, as on the
Forms page; its Create another agent button brings back an empty form and
moves the focus to Agent name. The accessible version starts the page title
with "Success: Agent created". The fields, the switch and Create agent are
built the same, correct way in both versions.

The Dynamic content page is a profile form in which five things change while
the keyboard focus stays where it is, used in Session 7: a session clock at
the top of the form, a searchable select that counts its matches, a text field
that counts the characters left, a toast that confirms the save, and a
connection that drops on its own two and a half minutes after the page opens
and comes back ten seconds later. The accessible version is the reference, and
it is the one participants analyse. Every element that carries a message is in
the page from the start, and the page shows each way to make a live region:
`aria-live="polite"` on the two counts (with `aria-atomic="true"` on the
character count, where only the number changes), `role="status"` on the toast, the
restored connection and the clock's minute message, `aria-live="assertive"` on
the warning in the last 30 seconds of the session, and `role="alert"` on the
lost connection. Nothing is read more often than it helps. The count of
matches is a visually hidden message, because people who see the list do not
need it, and it is written only after the user stops typing. The character count on
screen follows every keystroke and is hidden from screen readers; a visually
hidden copy next to it is the live region and is written only after the user
stops typing. The clock, which changes every second, is not a live region
either; a visually hidden message next to it says the time once a minute. In the last 30 seconds the clock turns red and a visible
warning interrupts; Stay signed in restarts the clock. In the seeded version
the clock line itself is a live region with `aria-live="polite"` and
`aria-atomic="true"`, so it is read every second, and it has no minute
message. Its warning is not a live region, and neither are the count of
matches and the toast. The visible character count is itself the live region,
without `aria-atomic`, so it is read at every keystroke, as a bare number. The
lost and restored connection are announced correctly in both versions. It covers
status messages (4.1.3).

`documentation/answers.html` lists the seeded bugs of the pages whose sessions
have been held, with the WCAG criterion and the right way for each, so people
can check their own findings. Pages for sessions still to come are left out
until their session has run.
