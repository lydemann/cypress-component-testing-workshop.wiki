First, we will set up Cypress Component testing.

Hint: if you got lost, you can always check out the corresponding branch for the lab. If you want to start over, you can reset it by typing executing git reset --hard origin/exercise-00

# Nx basics

This video will explain the basics of the NX monorepo:

https://www.loom.com/share/b6e33d87575a4600b71a104c1f902e2c

# Exercise

We will do this with Nx for our todo-app-feature lib using the command:

`nx generate @nrwl/angular:cypress-component-configuration --project=todo-app-feature --build-target=todo-app:build`

This video will walk you through the setup:

https://www.loom.com/share/93ce3bc355bf44b6b14f94dadbebfe0e

## project.json config

After the setup your project.json for todo-app-feature lib should have this:

<details><summary>Solution</summary><blockquote>

```
	"component-test": {
			"executor": "@nrwl/cypress:cypress",
			"options": {
				"cypressConfig": "libs/todo-app/feature/cypress.config.ts",
				"testingType": "component",
				"devServerTarget": "todo-app:build",
				"tsConfig": "libs/todo-app/feature/tsconfig.cy.json",
				"skipServe": true
			}
		}
```

</blockquote></details>

## Run it

Run the tests for todo-app.component.cy.ts with:

`nx run todo-app-feature:component-test --watch`