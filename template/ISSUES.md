# ISSUES

This file contains the issues of this repository.
Its format is at https://issues.mprlab.com/issues-md-format.md.

## BugFixes

- [ ] [B001] (P1) Restore the session after a page reload.
  Goal:
  A signed-in user stays signed in after a reload.

  Requirements:
  - Read the session before the first render.
  - Show the sign-in page for an expired session.

  Validation:
  - The session tests pass.


## Improvements

- [ ] [I001] (P2) {B001} Show the time of the last sign-in.
  Goal:
  A user can see an unexpected sign-in.

  Validation:
  - The account page shows the time and the time zone.


## Maintenance

- [ ] [M001R] Update the dependencies.
  Do this work each month. Record the date and the result here.


## Features

- [ ] [F001] {B001} Let a user close other sessions.


## Planning
*do not implement yet*

- [ ] [P001] Decide if the product needs single sign-on
