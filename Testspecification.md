# Testspecification

## Intention

The intention of this document is to give an overview of the applications test-cases. The document also shows the result of the tests.

## What is being tested and how?

The front-end application of Expense-tracker is tested manually to confirm fullfillment of functional-requirements.

## Test-matrix

|   Test-case   |   Result        |   Comment   |
|---------------|:---------------:|:------------|
|     1.1       | :white-check:   |   ...       |
|     2.1       | :white-check:   |   ...       |

## Test-Cases

<details>

<summary>

### TC1.1 Add expense

</summary>

__Requirement/Issue:__ `As an end-user I want to be able to add expenses to a specific day` [#7](https://github.com/AnJson/expense-tracker/issues/7)

__Scenario:__ As an end-user I want to add an expense in the category `Bränsle` with a value of `1252` to todays day.

__Precondition:__ The startpage of the application is open in the browser. The current week is showing no expenses yet.

### Input

* I click the `Ny utgift`-button for todays day.
* I select the category `Bränsle` from the category list.
* I enter 1252 in the cost-field.
* I click the `Spara`-button.

### Output

The expense is listed in the current day with category and cost. The total cost for the day is displayed in the footer of the day and is the same as the expensecost just added. Also the weeks total is also set to 1252:-.

</details>

<details>

<summary>

### TC2.1 Weekly overview

</summary>

__Requirement/Issue:__ `As an end-user I want to be able to see an overview of expenses for a week` [#4](https://github.com/AnJson/expense-tracker/issues/4), `As an end-user I want to be able to see charts metadata` [#3](https://github.com/AnJson/expense-tracker/issues/3)

__Scenario:__ As an end-user I want to view this weeks overview illustrated by a bar-chart with metadata.

__Precondition:__ The startpage of the application is open in the browser. The current week has expenses in the categories `Bränsle` for a total of `1620` and `Restaurang` for a total of `1050`.

### Input

* I click the `Överblick`-button for the current week.

### Output

The expenses for the current week is hidden and the overview displays a bar-chart illustrating the expenses for the week. Below the chart is metadata showing which color in the chart represents which category, the expense-cost for the category and the percent of the total expense that each category is responsible for(Bränsle: 60.7%, Restaurang: 39.3%). Below the metadata it displays "Du har under veckan betalat i snitt 1335:-/kategori."

</details>
