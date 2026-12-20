# PaperRoute

PaperRoute is an experimental macOS utility I built to make it easier to save documents to 1Password.

I wanted to explore how I could use the [1Password JavaScript SDK](https://github.com/1Password/onepassword-sdk-js) to reduce the friction required to archive files, using Touch ID with the 1Password desktop app for authentication.

I built PaperRoute for personal use. You're welcome to try it out, but it's still in development and hasn't undergone an independent security review.

<p align="left">
  <img src="docs/demo-dark.gif" width="350" alt="PaperRoute connecting to 1Password, receiving a file from Finder, and saving it to a vault, in dark mode">
</p>

This is an independent project and is not affiliated with, endorsed by, or supported by 1Password.

> **Version 0.1**. PaperRoute works end to end, but development is in progress. Issues and feedback are welcome.

## What's included

- **A menu-bar app.** A paper-plane icon in the menu bar, no Dock icon. Press **Control-Option-P** to open a small utility where you can drop a document, choose a title and vault, then save it in 1Password. Or drop a file directly on the menu-bar icon to start the process.
- **A Finder Quick Action.** Right-click a file > **Quick Actions** > **Save to 1Password with PaperRoute**, and the utility opens with the file loaded. 
- **Optional clean-up.** A checkbox moves the original file to the Trash once the document is safely in 1Password.

You approve each PaperRoute session in the 1Password desktop app. PaperRoute lists your vaults and checks item titles in the selected vault for duplicate documents.

After saving a document, PaperRoute reads it back from 1Password to verify that it matches the uploaded bytes. It doesn't retrieve the contents of other items in your vaults.

## Requirements

- **macOS** on Apple silicon (an Intel build can be made from source).
- **The 1Password desktop app**, with **Settings** > **Developer** > **Integrate with 1Password SDKs** turned on. 

## Step 1: Install PaperRoute

1. Download `PaperRoute-<version>-arm64.dmg` from the [latest release](https://github.com/libutcher/op-paper-route/releases/latest).
2. Open the file, then drag **PaperRoute** to **Applications**. 
3. (Optional) To save files from Finder, click the paper-plane icon in the top menu bar and choose **Install Finder Quick Action…**. The same menu item removes it again. 

Each release lists the file's SHA-256 checksum. To check your download, run `shasum -a 256` on it and compare.

PaperRoute isn't signed with an Apple Developer ID yet, so macOS may refuse the first time. If this happens, go to **System Settings → Privacy & Security**, find the message about PaperRoute, and choose **Open Anyway**. You only have to do this once.

To build the disk image yourself, see [Development](#development).

## Step 2: Enter your 1Password account name

When you first open PaperRoute, enter the name of the 1Password account where you want to file documents:

1. Open the 1Password desktop app and find your account name at the top of the left sidebar.
2. Enter that name in PaperRoute and select **Continue**. 
3. Approve the request in 1Password.

1Password controls how long approval lasts. When approval expires, PaperRoute prompts you again the next time it needs access.

To switch to a different account, navigate to the menu bar, select the paper-plane icon, then select **Choose Account…**. PaperRoute forgets the current account and prompts you to enter a new account name. 

## Step 3: Save a document

PaperRoute can currently save one document at a time. Support for multiple document upload is coming in a future update. Files are limited to 14MB. Saved documents are tagged `paper-route`.

If the vault already has a document with the same title saved in it, PaperRoute asks before saving another. 

You can choose to move the file to the Trash. PaperRoute only moves the file to the Trash after the document has been read back from 1Password and matched byte for byte, and only if the original file's size and modification time still match the values recorded before the save. PaperRoute remembers this setting for future use.

### From the app

1. Drop the document you want to upload into the app, or choose a file to save in 1Password.
2. Enter a name for the new item in 1Password, like `Dentist Receipt, March 2026`. PaperRoute uses the file name if left blank.
3. Choose the vault where you want to save the document.
4. (Optional) Select the checkbox "Move the original to the Trash after saving" if you want to delete the original file. 
5. Select **Save to 1Password**. A new item with the file will be added to the vault. 

### From Finder

After you [turn on the Finder Quick Action](#step-1-install-paperroute) from the PaperRoute menu-bar icon:

1. Open Finder and navigate to the file you want to save in 1Password. 
2. Right-click the file and select **Quick Actions** > **Save to 1Password with PaperRoute**.
3. The app will open with the file ready to upload. Enter a name for the 1Password item, choose a vault, and select **Save to 1Password**.

## Troubleshooting

- **If you don't see the Quick Action in the right-click menu.** New Quick Actions can start switched off. Turn it on in **System Settings** > **General** > **Login Items & Extensions** > **Extensions** > **Finder**.
- **If you see "Waiting for 1Password".** 1Password is showing you an approval prompt, or is locked. Unlock it or approve the request, and PaperRoute continues.
- **If you see "PaperRoute can't find the 1Password account … any more."** The account was renamed or signed out of 1Password. Check its name at the top of the 1Password sidebar and enter it again.

PaperRoute stores your account name, last-used vault ID, and Trash preference in `~/Library/Application Support/paper-route/settings.json`. No passwords, authentication tokens, or document contents are stored in this file.

## Design decisions

### Limit the authority of the interface

PaperRoute separates responsibility for uploading files across two processes:

- A renderer process that handles the file drop interface, controls, and status messages. The interface needs to be able to ask the utility to save a file to 1Password, but doesn't need to be able to reach 1Password or the filesystem.
- The main process that handles privileged operations, including communicating with 1Password, reading files, and moving files to the Trash.

A preload script runs in an isolated JavaScript context within the renderer process. It exposes a small set of functions under `window.paperRoute`, allowing the interface to request specific operations without giving it direct access to the underlying APIs.

When the user presses Save, the renderer makes a request like this:

```js
window.paperRoute.save({
  filePath: "/Users/lucy/Downloads/receipt.pdf",
  vaultId: "example-vault-id",
  title: "Receipt",
  allowDuplicate: false
})
```

The preload script forwards the request:

```js
save: (args) => ipcRenderer.invoke(CH.save, args),
```

Electron delivers the request to the main process and returns its reply through interprocess communication (IPC).

Before acting on a request, the main process checks that it comes from the expected page and validates its arguments. These checks can reject malformed requests, but can't establish that the user actually initiated the operation.

The 1Password software development kit (SDK) client stays in the main process. The renderer receives item details and the original's status, or an error it can act on.

The trade-off is additional implementation complexity. Each new privileged operation requires an agreed request format, a handler, and a way to communicate failures. In return, the interface doesn't need unrestricted access to the capabilities used to implement those operations.

### Treat filenames as data 

The interface treats filenames as plain text rather than HTML. 

The renderer displays the filename using:

```js
fileNameEl.textContent = name
```

### Verify the saved copy 

A successful creation response alone doesn't establish that the vault contains the intended file contents. PaperRoute verifies the saved data before treating the copy as complete.

After creating a Document, PaperRoute reads its contents back from 1Password and compares every byte with the in-memory copy of the local file.

If PaperRoute can't retrieve the contents, or if the bytes differ, it attempts to remove the newly created item and retains the original. If removal also fails, the error reports that the item needs manual cleanup.

Reading the contents back introduces an additional operation, but it allows PaperRoute to check the actual saved data rather than relying solely on the result of the creation request.

This verification establishes whether the vault contains the bytes PaperRoute intended to save. It doesn't establish whether those bytes still represent the current file on the Mac.

### Check the original file before removing it

Removing a file immediately after verifying its vault copy could result in data loss if the user edited the original during the save.

To avoid this, PaperRoute compares the file's size and modification time with the values recorded before the save before it moves the file to the Trash. It also checks the file size against the uploaded byte count.

If PaperRoute detects a change or can't retrieve the metadata, it retains the original.

These checks can detect changes to the file's size or modification time, but can't detect edits that preserve both values.

## Development

Building from source needs **Node 20 or later** (and macOS, for packaging and the Quick Action). `npm run dmg` builds the disk image into `out/`.

```sh
npm install
npm start              # build and run from source
npm test               # unit tests against an in-memory fake; never prompts
npm run typecheck
npm run build          # compile to dist/ (npm start does this too)
npm run package        # build out/PaperRoute-darwin-<arch>/PaperRoute.app
npm run dmg            # package, then build out/PaperRoute-<version>-<arch>.dmg
npm run demo           # re-record docs/demo-dark.gif from the built window
npm run render-icons   # re-render the menu-bar and app icons from assets/*.svg
npm run install-quick-action     # Quick Action for this source copy (the packaged app installs its own)
PAPER_ROUTE_USER_DATA=/tmp/pr-test npm start   # run with separate settings, e.g. to see the first-run screen
```

### Live test

The live test connects to the real 1Password app, prompts you for approval, creates a small document in the vault specified by `PAPER_ROUTE_TEST_VAULT` (default `PaperRouteTest`), and deletes it again. 

```sh
PAPER_ROUTE_LIVE=1 npm test
```

### Testing the core from the command line

A small CLI exercises the core library (`src/core/`) against the real 1Password app without the utility window, which is useful when changing the save logic or identifying an SDK behaviour.

```sh
export PAPER_ROUTE_ACCOUNT="<account name as shown in the 1Password sidebar>"

npm run vaults                                   # list vaults with their ids
npm run save -- ~/Downloads/receipt.pdf --vault PaperRouteTest
npm run save -- scan.pdf --vault "YOUR_VAULT_ID" --title "Dentist, March" --tag receipts
```

Replace `<account name as shown in the 1Password sidebar>` with your account name and `YOUR_VAULT_ID` with a vault ID. The first call prompts for approval in the 1Password app. If two vaults share a name, `--vault` must be the ID. A second document with the same title in the same vault is refused unless you pass `--allow-duplicate`. Every failure prints as one line with its error code, the same codes the window switches on.

If Electron starts and immediately exits with an error about `app` being undefined, `ELECTRON_RUN_AS_NODE` is set in your shell (VS Code's terminal sets it). `npm start` clears it. To run Electron manually, use `env -u ELECTRON_RUN_AS_NODE npx electron .`. The packaged app ignores the variable.

### Layout

- `src/core/` — everything that talks to 1Password, with no UI dependencies. `Session` owns the one long-lived SDK client; `saveDocument` reads a file, checks it fits, creates the item, reads it back and verifies the bytes; `listVaults` and `findVault`; `PaperRouteError` with a `code` the UI can switch on.
- `src/app/` — the Electron main process. `main.ts` sets up the menu-bar icon, shortcut and window; `handlers.ts` implements each request from the window; `account-names.ts` decides which spellings of an account name to try; `handoff.ts` takes files from Finder, the menu-bar icon and other launches; `quick-action.ts` builds the Finder Quick Action's workflow; `preload.cts` is the only bridge into the sandboxed window. Everything but `main.ts` and the preload is free of Electron imports, so it can be tested.
- `src/renderer/` — the window: a sandboxed page with no Node access.
- `src/shared/` — types, the window ↔ main-process API, and `window-logic.ts`: the window's decisions (when to offer Try Again, when a 1Password prompt is likely, how titles are filled in), kept out of the DOM code so they can be tested.
- `src/cli.ts` — the testing CLI, built on the core.
- `scripts/` — packaging (`package.mjs`, `make-dmg.mjs`), icon rendering, the development Quick Action installer, and the demo recorder (`demo/`).
- `assets/`, `build/`, `docs/` — icon sources and outputs, the entitlements, and the demo.

