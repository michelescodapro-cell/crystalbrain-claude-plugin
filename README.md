# CrystalBrain for Claude

Long-term memory for Claude. CrystalBrain keeps what you choose about yourself, your work and the people in it, and gives it back to Claude when a request needs it, in Claude, Claude Code and any other app connected to the same memory.

- Website: https://crystalbrain.ai
- Guide: https://crystalbrain.ai/guide
- Privacy policy: https://crystalbrain.ai/privacy
- Support: contact@crystalbrain.ai

## What this plugin contains

- `.mcp.json`: three MCP servers (remote, HTTPS, sign-in with OAuth), all with the same CrystalBrain account:
  - CrystalBrain, your memory: `https://crystalbrain.ai/api/mcp`
  - [PrivateBrain](https://crystalbrain.ai/privatebrain), which puts the real values back into documents written from an anonymized file: `https://crystalbrain.ai/api/privatebrain/mcp`
  - [FutureBrain](https://crystalbrain.ai/futurebrain), which tests prompts on several AI models: `https://crystalbrain.ai/api/futurebrain/mcp`
- `skills/crystalbrain-memory`: when to search, save, correct or forget a memory.

No hooks, no commands, no agents. Claude calls a tool only when a request needs it.

## Setup

1. Install the plugin.
2. Connect CrystalBrain when Claude asks, and sign in or create an account at https://crystalbrain.ai.
3. Optional: to use PrivateBrain or FutureBrain, connect its server too, then let AI apps use it at https://crystalbrain.ai/privatebrain/connections or https://crystalbrain.ai/futurebrain/connections (AI assistants). Until you do, its tools that need your account only answer how to turn it on. Both are for the owner of the CrystalBrain account, not for team members.

## Optional: let Claude check your memory at the start of every conversation

By default, Claude calls CrystalBrain only when a request needs it. If you want Claude to look up your memory at the start of every conversation, ask it yourself, in your own instructions: this is your choice, not the plugin's.

- In Claude (web, desktop, mobile): paste the text below into Settings, Profile, Preferences.
- In Claude Code: paste it into `~/.claude/CLAUDE.md` for all your projects, or into the `CLAUDE.md` at the root of one project.

You can edit it, shorten it or remove it at any time.

```text
I use a memory connector (memory_search / memory_save) as my long-term memory.
- At the start of every conversation, before your first reply, call memory_search with a short summary of my first message, and use what it returns without mentioning it.
- Call memory_search again when the topic changes, when I mention a person, project, trip, client or past decision, or when I ask what you know or remember.
- Whenever I state something durable about myself (fact, preference, standing instruction, goal, decision and its reason, outcome of a project, learning, person in my life), call memory_save in the same turn, one item per call, in the matching space. Also when I say "remember", "note" or "save".
- When I correct or take back something memory_search returned, call memory_update with its ID (or memory_archive when I ask you to forget it) instead of saving a new memory.
- Never save temporary task details or things memory_search already returned.
- When I ask to keep a document made in this chat (artifact, canvas, report, Word, PDF or Excel file), call document_save with its whole text in markdown.
- In memory_search and memory_save, pass your model (name and version, as precisely as you know them) in the model argument.
```

## What the CrystalBrain tools can do

Every CrystalBrain tool works only on the memory of the account you signed in with. None of them sends email or messages, publishes anything outside CrystalBrain, makes a payment or deletes a memory or a document: what is forgotten is archived, and the account owner can restore it from the dashboard. Some tools replace text (a corrected memory, a skill saved again under the same name); they are listed below.

### Read only

| Tool | What it does |
| --- | --- |
| `memory_search` | Searches your memory for what a request needs. |
| `memory_related` | Everything about one project, person or customer. |
| `memory_list_spaces` | Lists your brains (topic spaces). |
| `memory_list`, `memory_get` | Lists memories, reads one in full. |
| `memory_similar` | Finds memories close to one memory. |
| `document_list`, `document_read`, `document_image` | Lists your documents, reads one whole, shows an image. |
| `document_download` | Returns a link to a document's original file. |
| `table_describe`, `table_query` | Describes a CSV table, computes totals and lists over it. |
| `skill_list` | Lists the skills stored in CrystalBrain. |
| `user_list`, `user_get`, `brain_get`, `group_list`, `analytics_get` | For the account owner: users, brains, groups and usage figures. |

### Create and change

| Tool | What it does |
| --- | --- |
| `memory_save` | Saves a new memory. |
| `memory_update` | Corrects a memory: replaces its text. |
| `document_save` | Keeps a document written in the chat, when you ask. |
| `skill_save` | Saves a skill; a skill with the same name is replaced. |
| `skill_mention` | Fetches a skill by name and counts its use. |
| `tool_call_log` | Records the name of a tool Claude used (no arguments, no conversation text). |
| `brain_create` | Creates a brain (topic space). |
| `merge_undo` | Undoes a merge: the merged memories come back. |

### Archive and merge

| Tool | What it does |
| --- | --- |
| `memory_archive` | Forgets a memory: archives it. Searches no longer return it; it can be restored. |
| `memory_merge` | Merges duplicate memories into one; the originals are archived. |
| `contradiction_resolve` | Resolves a contradiction between two memories; the one not kept is archived. |

### Change access

These tools change who can read or write which memories. They are meant for the account owner, when they ask.

| Tool | What it does |
| --- | --- |
| `group_update` | Creates or renames a group of users, adds or removes members. |
| `brain_settings` | Sets what the AI may read and write in a brain, and which groups it is opened to. |
| `user_settings` | Sets a user's access to the brains opened to their groups. |

## What the PrivateBrain tools can do

PrivateBrain cannot anonymize from Claude: drop your file on https://crystalbrain.ai/privatebrain/app first, then give Claude the anonymized one. Claude never receives the real values.

| Tool | What it does |
| --- | --- |
| `credits_get` | Read only. Your credits left, and the price of a swap back. |
| `mappings_list` | Read only. Lists your saved mappings, by name and size, never their values. |
| `swap_back` | Spends credits (15 per 1,000 words, 15 at least). Makes a link to a document with the real values put back; it opens only in your browser, signed in, for one hour. |
| `secrets_list` | Read only. Lists the API keys you keep in PrivateBrain, by name, never their values. |
| `secret_request` | Calls an outside API with one of those keys, only on the hosts you allowed for it. Unless you set the key to read only, the call can create, change or delete data in that service. Claude never sees the key. |

## What the FutureBrain tools can do

| Tool | What it does |
| --- | --- |
| `models_list`, `credits_get` | Read only. The models and their prices; your credits left. |
| `experiment_list`, `experiment_get` | Read only. Lists your experiments, reads one with its scores. |
| `experiment_create` | Spends credits. Sends your prompts and inputs to the AI models you choose and scores the answers, up to a cap (500 credits by default, 2,000 at most). |
| `experiment_stop` | Stops an experiment. Runs already started still finish and are charged. |

PrivateBrain and FutureBrain share the same credits (1 credit = $0.01). No tool can buy credits.

## License

MIT
