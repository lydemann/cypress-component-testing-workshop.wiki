In this exercise, we will create the test for delete todo item.

Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing git reset --hard origin/exercise-04.

# Exercise

Go to the file `todo-list.component.cy.ts` and create a new test case: "should delete todo item".

The flow should be:

1. Init the test with a todo list with an item
2. Assert item is shown
3. Click delete for the item (using selector `[data-test="delete-button"]`)
4. Assert that the todo item is gone

<details><summary>Solution</summary><blockquote>

```
	it('should delete todo item', () => {
		const title = 'Item to delete';
		const description = 'This item should be deleted';
		setup([
			{
				title,
				description,
			} as TodoItem,
		]).then(({}) => {
			cy.get('[data-test=todo-item]').contains(title);
			cy.get('[data-test=todo-item]').contains(description);

			cy.get('[data-test=todo-item]')
				.get('[data-test="delete-button"]')
				.click();

			cy.get('[data-test=todo-item]').should('not.exist');
		});
	});
```
</blockquote> </details>

## Running the test

You should see a green test when running it with:

`nx run todo-app-feature:component-test --watch`
