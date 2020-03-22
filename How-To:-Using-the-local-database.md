# If you're starting with a fresh fork...
1. Install datomic (its directory does not need to be inside orcpub)
1. Open a cmd prompt
1. In the datomic directory run `bin\transactor config\samples\free-transactor-template.properties` (via cmd or bat)
1. **leave open**

## ["REPL Prompt"]
1. Open a second cmd prompt
1. `cd` to the orcpub repo
1. run `lein repl`
1. run `(start-server)`
1. run `(init-database)` (Only needed on a new/fresh database)
1. **leave open**

## ["Figwheel Prompt"]
1. Open a *third* cmd prompt
1. `cd` to the orcpub repo
1. run `lein figwheel`

### Verifying/activating a new account/user
1. In your browser, with your local site, use the signup page to create an account
1. Using the **[REPL Prompt]** . . .
   1. run `(verify-new-user "<username>")` (Parentheses are needed, `<username>` is what ever you named your account)