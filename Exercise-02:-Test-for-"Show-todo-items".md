We will be using the best practices and SIFERS to create a test for showing the TODO items.

Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing git reset --hard origin/exercise-01

# Exercise

## Test setup

We will need to do some test setup to ease our testing for the coming test cases.

## Wrapper component

We want to render our component in a wrapper component so it is routed as it would in the real app.
Also, rendering in a wrapper allows us to set values for dependencies before our component is rendered.

At the top of the test file, we create a component called: `WrapperComponent` which contains a router-outlet to render our component.

<details><summary>Solution</summary><blockquote>

```
	public static createTodoItem() {
		cy.get('[data-test=todo-title]').type('Some name');
		cy.get('[data-test=todo-description]').type('Some description');
		cy.get('[data-test=todo-duedate]').type('2019-10-10');

		cy.get('[data-test=create-todo-submit]').click();

		cy.get('[data-test=todo-item]').should('have.length', 6);
	}
```

</blockquote></details>


<details><summary>Solution</summary><blockquote>

```
	@Component({
		selector: 'app-wrapper-component',
		template: '<router-outlet></router-outlet>',
	})
	class WrapperComponent {
		constructor(translateService: TranslateService) {
			(window as any).config = config;

			translateService.addLangs(['en']);
			translateService.setDefaultLang('en');
		}
	}

```

</blockquote>
</details>

## Setting up the SIFERS setup

A SIFERS setup functions purpose is:
1. Simplify the setup for the test cases
2. Render the component and set up the needed dependencies
3. Allow for configuration of the component before it is initialized
4. Return dependencies needed for the test cases


Now we will create a function called `setup` which:

1. Takes a todo list as an argument (which it will use to set the TodoListResourcesService `getTodos` response)
2. Renders component using `mount` from Cypress
3. Imports `RouterTestingModule` (with appRoutes), AppModule, and TranslateModule (with custom loader to set translations)
4. Injects ngZone and navigates to using `router.navigate([''])`

<details><summary>Solution</summary><blockquote>

```
class CustomLoader implements TranslateLoader {
	getTranslation(lang: string): Observable<any> {
		return of(transactions);
	}
}

	const setup = (initTodoItems: TodoItem[] = []) => {
		return mount(WrapperComponent, {
			imports: [
				RouterTestingModule.withRoutes([...appRoutes]),
				AppModule,
				TranslateModule.forRoot({
					loader: {
						provide: TranslateLoader,
						useClass: CustomLoader,
					},
				}),
			],
		}).then(
			async ({
				fixture: {
					debugElement: { injector },
				},
			}) => {
				const ngZone = injector.get(NgZone);
				const router = injector.get(Router);
				const todoListResourceService = injector.get(TodoListResourcesService);

				// or mock service worker
				todoListResourceService.getTodos = () => {
					return of(initTodoItems);
				};

				await ngZone.run(() => router.navigate(['']));

				return {
					ngZone,
					router,
					injector,
				};
			},
		);
	};

```

## Writing the "Show todo item test"

Go to the `todo-list.component.cy.ts` file and create the test for the test: "should show todo item".

Remember we want to interact and assert only with the edges of the system, so we will need to do some mocking of the TodoListResourcesService.

1. We will make sure we can pass the initial todo list to the setup function to render the component with that value.
2. We will assert the component contains the todo list


<details><summary>Solution</summary><blockquote>

```
	it('should show todo item', () => {
		const title = 'Item to show';
		const description = 'This item should be shown';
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
		});
	});
```
