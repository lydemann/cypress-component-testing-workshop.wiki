In this exercise, we will create the test for update todo item.

Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing git reset --hard origin/exercise-03.

# Exercise

Go to the file `todo-list.component.cy.ts` and create a new test case: "should update todo item".

The flow should be:

1. Init the test with a todo list with an item
2. Assert item is shown
3. Click edit for the item (using selector `[data-test="edit-button"]`)
4. Edit the todo item in the form (see file `add-todo-reactive-forms.component.html`)
5. Submit by clicking `[data-test=create-todo-submit]`

<details><summary>Solution</summary><blockquote>

```
it('should update todo item', () => {
		const title = 'Item to edited';
		const description = 'This item should be edited';
		const dueDate = new Date().toLocaleDateString('en-US');
		setup([
			{
				id: '1',
				title,
				description,
				dueDate,
			} as TodoItem,
		]).then(({}) => {
			cy.get('[data-test=todo-item]').contains(title);
			cy.get('[data-test=todo-item]').contains(description);
			const formattedDueDate = formatDate(dueDate, 'shortDate', 'en-US');
			cy.get('[data-test=todo-item]').contains(formattedDueDate);

			cy.get('[data-test=todo-item]')

				.get('[data-test="edit-button"]')
				.click();
			const updatedTitle = 'Edited title';
			cy.get('[data-test=todo-title]').clear().type(updatedTitle);
			const updatedDescription = 'Edited description';
			cy.get('[data-test=todo-description]').clear().type(updatedDescription);
			const currentDate = new Date();
			const updatedDueDate = new Date(
				currentDate.setDate(currentDate.getDate() + 1),
			).toLocaleDateString('en-US');
			cy.get('[data-test=todo-duedate]').clear().type(updatedDueDate);

			cy.get('[data-test=create-todo-submit]').click();

			cy.get('[data-test=todo-item]').contains(updatedTitle);
			cy.get('[data-test=todo-item]').contains(updatedDescription);
			const updatedFormattedDueDate = formatDate(
				updatedDueDate,
				'shortDate',
				'en-US',
			);
			cy.get('[data-test=todo-item]').contains(updatedFormattedDueDate);
		});
	});
```
</blockquote></details>

## Running the test

You should see a green test when running it with:

`nx run todo-app-feature:component-test --watch`
