# Which part of the app does Wardell run?

Two cafe customers can order the same cupcake without sharing a cart. Two visitors to a Todo list should never see each other’s work. Both apps use Wardell, but the code responsible for keeping their data separate lives in different places.

## Choose the smallest useful change

| Starting point | First step | How to check your work |
|---|---|---|
| I need a new API | Generate the [notes starter](../starter/README.md). Follow the submitted title into the model. | Repeat a title. Expect 409 and one stored copy. |
| I have a Kofu frontend | Try the [full-stack starter](../starter/kofu/README.md) with a shared application factory. | Read the first note before submitting a second one. |
| I already have a server | Mount the existing handler and keep its body parser. Follow [Todo](todo.md). | Check Wardell readiness, then perform a real write and reload. |
| I want Wardell to own the data | Move one business rule into a model and its controller. See [Goat Cafe](../spec/goat-cafe/README.md). | Change the menu price. The paid receipt should keep the original quote. |

## What the 99 projects show

A video profile and a ride dispatch board should not need the same database schema. They do need a server that can deliver a page, accept an action and return the next view.

The compatibility run builds each numbered project from 01 through 99. It checks the Wardell listener and exercises the project in Chromium. Each project keeps its original Kofu routes, actions and storage. A green result means that workflow worked through the Wardell host. It says nothing about how a rewrite of that project’s data layer would behave.

## Three deeper checks

- [Todo](todo.md) keeps Kofu’s actions and MongoDB repository. Change a task, restart the host and check whose browser can still see it.
- [Goat Cafe](acceptance.md) runs Wardell controllers and models against memory, SQLite, MongoDB and PostgreSQL. In the open cart, three cupcakes at 95 cents each total $2.85. A separate test pays for five burgers. When the menu price changes, that receipt must still show $29.75. Try writing the same price-change test for the cupcakes.
- [Mamba Cookout](cookout.md) tests both paths. One run mounts the existing application. Another moves the social graph into a Wardell app. Following a person should update two lists without creating two relationships.

## Pick a test before you migrate

Write down one action a visitor can take, one change that should survive a reload and one thing another visitor must never see. Run the same check against the original app and the new host. If a page opens but a save fails, start with the [request checklist](diagnostics.md) before replacing a model.
