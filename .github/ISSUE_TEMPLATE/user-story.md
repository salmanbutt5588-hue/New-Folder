Scenario: Create a new task on the Kanban board
  Given I am on the Kanban board page
  And I can see the "Add Task" or "+" button
  When I click the "Add Task" button
  And I enter a task title and optional description
  And I click "Save"
  Then a new task card should appear in the "To Do" or "Backlog" column
  And the task should display the title I entered

Scenario: Validate required task title
  Given I am creating a new task
  When I try to save the task without entering a title
  Then I should see an error message telling me that the title is required
  And the task should not be created
