# Chat themes

Each Interactor has one theme with two modes, `light` and `dark`. Use the exact
token names from the current schema. If the connected API does not expose
`theme`, tell the owner before attempting a change.

## Edit an existing theme

1. Run `interactor-agent schemas patch` and `interactor-agent interactors get <id>`.
   Read `interactor.theme` in the response. It includes the effective defaults.
2. Put only the requested changes in a root patch. Omitted tokens and modes
   keep their current values. For a full redesign, you can send both modes in
   the same request. Keep unrelated configuration out of the patch.
3. Save the patch as `theme.json` and run
   `interactor-agent interactors patch <id> --file ./theme.json`.
4. Read the Interactor again and compare the changed tokens with the requested
   values. For visual review, check both modes in the actual chat. Distinguish
   saved values from what you verified on screen.

For example, to change just the assistant's link color in both modes, use
a patch like this after checking the message backgrounds.

```json
{
  "theme": {
    "light": { "interactorAssistantMessageForegroundLink": "#1749A4" },
    "dark": { "interactorAssistantMessageForegroundLink": "#9DC5FF" }
  }
}
```

## Create with a theme

Use `interactor-agent schemas full` to build a complete `theme` with every
token in both modes. Include it alongside `name`, `type` and `modules` to use
that theme at creation. Omit it for automatic generation, then patch specific
tokens if needed.

## Design choices

Use the business's existing colors and choose legible foregrounds for each
background. Check links inside message bubbles, menu and button states, and
input placeholders. Use nonempty CSS strings appropriate to each token.
