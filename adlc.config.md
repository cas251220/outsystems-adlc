# ADLC settings

Fill this in once. Agents read only the lines they need. No passwords or tokens here: you sign in through the connectors.
A line left as `(fill in)` makes the agent ask you once and offer to save your answer here.

## Application

- App type: traditional
  (one of: traditional, reactive, mobile. One repo serves one application, so one type.)
- Application name: (fill in)

## Jira

- Site: (fill in, for example yourcompany.atlassian.net)
- Project key: (fill in, for example MBS)
- Issue type, epic: Epic
- Issue type, story: Story
- Issue type, incident story: (fill in if it differs from Story, for example Bug)
- Issue type, sub task: Sub-task
- Sub task assignee: same as the parent Story
- Required fields on a sub task: (fill in, for example Component = X, Labels = y. Write `none` if there are none)

## Confluence

| Application | Application design page (link) | Database design page (link) |
|---|---|---|
| (fill in) | (fill in) | (fill in) |

## Testing

- Test roles and test users (names only, never passwords): (fill in, for example Manager = tst_manager)
- Test environment name: (fill in)
- Unit test mode: gherkin
  (one of: gherkin, gherkin + playwright. With playwright the design step also names a data-testid per widget a scenario touches.)
- Node available: ask
  (one of: ask, yes, no. `ask` makes the Playwright command ask you once and offer to save the answer.)

## Offline mode

- Connector available: yes
  (set to `no` when Jira and Confluence cannot be reached. The agent then writes the same content as text for you to paste, in `jira-subtasks.md` and `confluence-changes.md` of the story.)
