# Anthropic courses

General repository for notes and playground for courses from [Anthropic Courses](https://anthropic.skilljar.com/).

## Claude Code in Action

### Tools

List of Claude Code tools:

- Agent - Launch a subagent to handle a task
- Bash - Run a shell command
- Edit - Edit a file
- Glob - find files based upon a pattern
- Grep - Search the contents of a file
- LS - List files and directories
- MultiEdit - Make several edits at the same time
- NotebookEdit - Write to a cell in a Jupyter notebook
- NotebookRead - Read a cell
- Read - Read a file
- TodoRead - Read one of the created to-do's
- TodoWrite - Update the list of to-do's
- WebFetch - Fetch from a URL
- WebSearch - Search the web
- Write - Write to a file

It is possible to add new tools by adding MCP server, eg. open a browser by Playwright MCP or create comments, commits, PRs by GitHub MCP

### Adding Context

Run `/init` to let Claude analyze the repo and create CLAUDE.md - markdown file that containes some of it's observations and can be enriched by general guidance.

There are multiple CLAUDE.md files:

- CLADUE.md - generated with `/init`, commited to source control and shared with other engineers,
- CLAUDE.local.md - not shared, contains personal instructions and customizations for Claude,
- `~/.claude/CLAUDE.md` - used with all project on machine, instructions to follow on all projects, 

Inside `claude code` use `#` to put us in memory mode. Allows to edit one of the CLAUDE.md files intelligently.

We can mention the file by `@` to automatically include in request to Claude. It can be use to mention files in CLAUDE.md.

### Making changes

To boost claude intelligence use:

1) plan mode - enable with `shift+tab`, Claude will do some thorough exploration and planning before writing any code.
1) enable thinking - allows Claude to reason about more challanging problems: `Think`, `Think more`, `Think a lot`, `Think longer`, `Ultrathink`.

Planning and thinking can be used together, just enable plan mode and tell him to ultrathink about it.
When to use thinking and when planning? Planning is best for:

- Task requireing broad understanding of your codebase,
- Multi-step implementations,
- Changes that affect multiple files or components,

Thinking mode is best for:

- Complex logic problem,
- Debugging difficult issues,
- Algorythimic challenges,

It's difference betweend looking wide and deep.

### Controlling the context.

Claude might have a context cluttered with many unnecessary messages. It is good to remove them, so it can focus on the actual task.
To rewind prvious messages press `Esc` twice and move to some point in time.

`/compact` - compact current knowledge, maintaine it before moving to next task.
`/clear` - start from scratch to start completely different, unrelated task.

### Custom commands

When in Claude Code we can use forward slash to list deafult commands. We can add custom command to automate often tasks.

In `.claude/commands/` create `audit.md` file which will be the name of command. Just type whatever you want Claude to do, restart Claude Code and type `/audit` - basically shortcut to prompt.
Commands can takes arguments via `$ARGUMENTS` variable, eg. `Write tests for: $ARGUMENTS`.

### MCP servers with Claude Code

We can add tools and capabilities by adding MCP server, eg. playwright for browser control.

From terminal: `claude mcp add playwright npx @playwright/mcp@latest` where after the name of MCP is the command to start the process. Then we can open Claude and ask him to open browser at localhost:3000.

Claude will ask for permission, to grant permanent permission we can go to `.claude/settings.local.json` and under `permissions.allow` add `mcp__playwright`.

### Github integration

To start integration with github type `/create-github-app` inside Claude Code and then install Claude app in Github. It will create a PR that allows Claude to:
1) Be mentioned by `@claude` and have a job assigned,
2) Review pull requests,

To allow MCP in github actions we need to specify particular tools, not the entire MCP server, eg. `mcp__playwright__browser_click`.

### Hooks

Hooks are defined in `settings.json` or `settings.local.json` in Claude settings directories or by typing `/hooks` command.
First level is when hook should be run then there is a matcher to the tool and then the actual command to run. Different matchers can be separated by `|`

To block Claude from performing tool call simply return an error from the process in PreToolUse hook. In PostToolUse we can eg. ask Claude for some summary or run the formatter.
