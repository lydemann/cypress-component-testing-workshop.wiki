In this exercise, we will write a test for "should create todo item".

Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing git reset --hard origin/exercise-02.

# Exercise

Go to the `todo-list.component.cy.ts` file and write a new test case with the name "should create todo item".

The flow should be:
1) Init component with empty todo list
2) Fill in the form for creating todo item (check add-todo-reactive-forms.component.html)
3) Assert that the todo item exist using `.contains`

<details><summary>Solution</summary><blockquote>

```

	it('should create todo item', () => {
		setup().then(({}) => {
			const title = 'Some title';
			cy.get('[data-test=todo-title]').type(title);
			const description = 'Some description';
			cy.get('[data-test=todo-description]').type(description);
			const dueDate = new Date().toLocaleDateString('en-US');
			cy.get('[data-test=todo-duedate]').type(dueDate);
			cy.get('[data-test=create-todo-submit]').click();

			cy.get('[data-test=todo-item]').contains(title);
			cy.get('[data-test=todo-item]').contains(description);
			const formattedDueDate = formatDate(dueDate, 'shortDate', 'en-US');
			cy.get('[data-test=todo-item]').contains(formattedDueDate);
		});
	});

```
</blockquote></details>

## Running the test

You should see a green test when running it with:

`nx run todo-app-feature:component-test --watch`