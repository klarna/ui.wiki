> Please feel free to ignore these conventions if they get in your way. These are just "best effort" suggestions

- Put the base CSS class name in a `const` on the top of the file, after the imports
- Keep components stateless (controlled). If possible, write components that are simply functions instead of using ES6 Classes or `React.createClass`

## Complex components

- Put the `Main` component as the first one in the file
- Add a fully qualified `displayName` to the individual components (such as `Checklist.Item` to the `Item` component in the Checklist)
- Do not namespace the individual components with camel case (name the function/class `Item`, not `ChecklistItem`) since this is redundant