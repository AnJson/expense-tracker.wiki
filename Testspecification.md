# Testspecification

## Intention

The intention of this document is to give an overview of the applications test-cases. The document also shows the result of the tests.

## What is being tested and how?

The front-end application of Expense-tracker is tested manually to confirm fullfillment of functional-requirements.

## Test-matrix

|   Test-case   |   Result        |   Comment   |
|---------------|:---------------:|:------------|
|     1.1       |     ...         |   ...       |
|     2.1       |     ...         |   ...       |
|     3.1       |     ...         |   ...       |

## Test-Cases

<details>

<summary>

### TC1.1 Add expense

</summary>

__Scenario:__ As an end-user I want to add an expense in the category `fuel` with a value of `1252` to todays day.

__Precondition:__ The startpage of the application is open in the browser. The current day is showing no expenses yet.

### Input

* I click the `Add`-icon for todays day.
* I select the category `fuel` from the category list.
* I enter 1252 in the cost-field.
* I click the `Save`-button.

### Output

The expense is listed in the current day with category and cost. The total cost for the day is displayed in the footer of the day and is the same as the expensecost just added.

</details>

<details>

<summary>

### TC2.1 Weekly overview

</summary>

__Scenario:__ As an end-user I want to view this weeks overview illustrated by charts with metadata.

__Precondition:__ The startpage of the application is open in the browser. The current week has expenses in the categories `fuel` for a total of `1620`, `groceries` for a total of `1050` and `restaurant` for a total of 460.

### Input

* I click the `Overview`-button for the current week.

### Output

The expenses for the current week is hidden and the overview displays a piechart illustrating the expenses for the week. Below the chart is metadata showing which color in the chart represents which category, the expensecost for the category and the percent of the total expense that each category is responsible for(fuel: 51.8%, groceries: 33.4%, restaurant: 14.7%).

</details>

<details>

<summary>

### TC3.1 Add custom category

</summary>

__Scenario:__ As an end-user I want to add a new category when adding an expense.

__Precondition:__ Same as TC1.1.

### Input

* I click the `Add`-icon for todays day.
* I click the `New`-button to create a new category.
* I enter `Hobbies` in the textinput.
* I click the `Save`-button.
* I enter 2500 in the cost-field.
* I click the `Save`-button to save the expense.

### Output

The expense is listed in the current day with custom category named `Hobbies` and a cost of 2500SEK.

</details>

