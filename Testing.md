To test our game we used a combination of white box testing, and automated unit tests. 

## White box testing
We did a lot of testing ourselves, doing run throughs of the game, navigating through menus and attempting to do unexpected behaviours to check that the code was robust. We did these tests individually as it meant that there was more chance of people finding issues if everyone checked everything. Ideally we would also have liked to have used some black box testing, but due to the time constraints of the project we were unfortunately unable to do this.

## Unit Tests
There are 22 unit tests in total (all using the python built in unit test library), ranging across the following test classes:
* TestAlienObject
* TestPlayerObjects
* TestLaserObject
* TestFailScreen
* TestGameScreen
* TestPauseScreen
* TestPositionScreen
* TestSettingsScreen
* TestStartScreen
* TestSuccessScreen

#### GitHub workflow
One of the first things we did was set up a GitHub workflow to run these tests every time a PR is made, this way we could easily ensure that changes made in a PR did not break existing entity implementations. The workflow scanned for all tests in the `tests/` directory and so new tests did not require editing of the workflow file. The workflow we created is below:
```yaml
name: PR Checks

on: 
  pull_request:
  push:
    branches:
      - main

jobs:
  tests:
    name: Unit Tests
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v3
        with:
          python-version: "3.13"

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          python -m pip install -r requirements.txt

      - name: Run tests
        run: python -m unittest discover -s ./tests -t .
```

#### UITests
Many of the tests classes involve testing interactive elements of the game's UI. This meant there was a lot of repeated code in setting up the app environment, switching screens, clicking buttons and updating states. To consolidate this logic the `UITester` class was created. This class was a child of the `unittest.TestCase` class and allowed child classes to be instantiated from it, making use of the following methods:
* `click_button(pos: Position) -> None`
* `click_key(key: int) -> None`

These methods click a ui button at a given position, and simulate a keyboard key press respectively. There is also an `update_screen()` method which runs a full screen and sprite refresh, allowing any events to be picked up and handled. This update method is also called at the end of the `click_button()` and `click_key()` methods.

#### Running the tests
The tests can either be run by executing the following command in the root of the project:
```shell
python -m unittest discover -s ./tests -t .
```
Or they can be run on a GitHub code runner in the [Actions](https://github.com/Addy010/Pygame-Space-Invaders/actions) tab.