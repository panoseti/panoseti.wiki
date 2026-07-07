# Configuration Wizard (`pseti cfg edit`)

The `pseti cfg edit` command is a powerful, terminal-based interactive configuration wizard. It handles loading, editing, and validating the core JSON configuration files (`data_config.json`, `obs_config.json`, `daq_config.json`, `quabo_info.json`, etc.) that govern the PANOSETI control plane. 

Instead of manual JSON editing which is prone to syntax errors and schema violations, the wizard provides a schema-aware form interface directly driven by the underlying Pydantic models.

## Launching the Wizard
```bash
pseti cfg edit
```

## Workspace and File Management

When you launch the wizard, it automatically resolves your configuration directory (respecting the `PSETI_CONFIG` environment variable override if set). 

It presents a list of known configuration file types, indicating their current state:
* **Standalone File**: A regular JSON file.
* **Valid Symlink**: The config points to a template, and the target exists.
* **Broken Symlink**: The config points to a non-existent file.
* **Missing**: The file does not exist yet.

Selecting a file drops you into an Action Menu where you can:
* Edit the file directly
* Create a file from scratch
* Copy a template from a known directory or custom path
* Replace a standalone file with a symlink to a template

### Rolling Backups
To protect against accidental data loss, the wizard utilizes an automatic four-stage **rolling backup buffer**. Whenever you replace, break, or save over an existing file (including symlinks), the system will:
1. Cascade any existing `.bak-cfg-X` files upwards (e.g. `1` becomes `2`, `2` becomes `3`, up to `4`).
2. Copy the current file out to `.bak-cfg-1`.

This provides a persistent undo history of your last 4 edits straight on your filesystem. 

## Editing Interface
<img width="100%" height="auto" alt="pseti cfg edit - selected config" src="https://github.com/user-attachments/assets/9da73c89-eb4d-4cf3-9218-2f1418840299" />
Once you select a file to edit, the wizard parses the existing JSON and drops you into an interactive editor form. 

### Core Features

* **Schema Awareness**: The UI dynamically builds itself using the Pydantic classes in `config_file.py`. Scalar fields are listed as standard choices, while nested lists and sub-dictionaries are automatically unpacked into interactive sub-menus.
* **In-Memory Drafts**: Edits you make are held in memory. *Your actual JSON file is never mutated until you hit Save.*
* **Validation on Demand**: You can hit `v` to run Pydantic's full validation engine over your current draft. This allows you to aggressively validate your changes mid-edit. 
* **Previewing Changes**: Hitting `p` displays a full syntax-highlighted render of what your JSON will look like when saved. 

### Keyboard Shortcuts
<img width="100%" height="auto" alt="pseti cfg edit - data_config" src="https://github.com/user-attachments/assets/44ccae5b-dd55-41c5-951d-155977ade07c" />

The wizard is optimized for speed using numeric and alphabetic hotkeys. **You do not need to use the arrow keys.**

For file management menus, actions map to intuitive letter keys (e.g. `[e]` for Edit, `[q]` for Back/Quit). 

For the actual configuration fields, Questionary automatically assigns numbered and lettered hotkeys down the page (`1) pe_threshold`, `2) gain`, etc.). You simply type the number to immediately jump into editing that field. 

Global Hotkeys available while editing a config:
* **`v`**: Validate the current draft.
* **`p`**: Preview the current JSON draft.
* **`s`**: Save changes and return to the main menu.
* **`d`**: Discard all current edits and drop back to the main menu.
* **`q`**: Quit the wizard entirely (prompts for confirmation).

### Custom / Extra Fields
By default, the wizard handles statically-defined fields. However, some configuration models (like `data_config.json`) permit extra arbitrary fields for custom run modes (`extra = 'allow'`). 

The wizard supports adding and editing these dynamic fields on the fly:
* You can hit `a` to dynamically add new custom keys.
* Existing custom blocks can be traversed, edited recursively, or deleted entirely from the UI. 
