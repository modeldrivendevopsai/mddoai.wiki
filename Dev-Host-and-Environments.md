The team shares one virtual machine (VM) on Hetzner Cloud. It runs two copies of the app, called environments:

- **Dev** is a developer's own copy. You reach it from your PC through VS Code and an SSH tunnel. The only way into the VM is SSH, and only from addresses on a list.
- **Test** always runs the latest `main`, at **https://test1.mddoai.com**. Listed GitHub users open it in a browser after a GitHub login. The VM connects out to Cloudflare, so no extra port is opened for it.

The VM is created and changed from code, not by hand. We use Terraform, a tool that builds cloud machines from files.

## The environments at a glance

| | Dev | Test |
|---|---|---|
| Address | `localhost` in your browser, on the dev environment's UI port, while you are connected to the VM | https://test1.mddoai.com |
| Runs | The branch you check out in your clone on the VM | The newest commit of `main`, updated by itself |
| Who gets in | Anyone with SSH access: an address on the firewall list and an SSH key | GitHub users on the `GITHUB_USERS` list, after a GitHub login |
| Settings | `config.env` in the dev environment's folder on the VM | `config.env` in the Test folder on the VM |

## The picture

The architecture diagram has a [Dev Host (Hetzner) page](https://app.diagrams.net/#Hmodeldrivendevopsai%2Fmddoai%2Fdraw.io-diagrams%2FMDDOAI_Agentic_Architecture.drawio#%7B%22pageId%22%3A%22devhost-hetzner%22%7D). It shows the machine, the two environments and the path a visitor takes to Test.

## How do I...

### Get access to the VM?

Ask the person who runs Terraform. They add your public IP address to the firewall list and your SSH key to the `dev` user. The steps are in [Access control](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/vm/README.md#access-control) and under "Another developer" in [Day-to-day changes](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/vm/README.md#day-to-day-changes).

### Open the dev app?

1. Connect your PC to the VM:
   - If you run Terraform, run the [connect script](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/vm/connect/connect.ps1) from the repository root on Windows.
   - Otherwise, put the SSH config block that the Terraform owner sends you into your own `~/.ssh/config`.
2. Open the VM in VS Code with Remote-SSH.
3. While you are connected, open `localhost` in your browser, on the dev environment's UI port. The port is `UI_PORT` in the dev environment's `config.env`.

More in [Connecting your PC](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/vm/README.md#connecting-your-pc) and [Opening the app](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/vm/README.md#opening-the-app).

### Open Test?

Go to https://test1.mddoai.com in your browser. You need no SSH and no VS Code. You see a sign-in page, so log in with GitHub. You get in only if your exact GitHub username is on the list. To get on it, see "Let someone log in to Test?" below. The login steps are in the [Test environment README](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/environments/test/README.md#how-it-works).

### See what Test is running?

Test runs the newest commit of `main`. A timer on the VM checks for new commits every few minutes, builds them and restarts the app. Merging to `main` therefore updates Test by itself. The updater is [update.sh](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/vm/setup/files/test-updater/update.sh).

### Try a branch before it is merged?

Use Dev, not Test. On the VM, check out the branch in your clone, then start the dev environment from its folder, [infra/environments/dev](https://github.com/modeldrivendevopsai/mddoai/tree/main/infra/environments/dev):

```sh
docker compose up -d --build
```

### Let someone log in to Test?

Add their exact GitHub username to `GITHUB_USERS` in Test's `config.env` on the VM, then run `docker compose up -d` in the Test folder. The warnings are in the [Test environment README](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/environments/test/README.md#day-to-day). Read them first: a removed user can keep access for a while.

## Good to know

- **Merging to `main` deploys to the VM.** Anyone who can merge can run code on it, so reviews matter.
- **Runs and chats live in the app's memory.** A deploy or a restart clears them. See [chat_log.py](https://github.com/modeldrivendevopsai/mddoai/blob/main/ai/orchestrator/chat_log.py).
- **Settings and secrets are not in git.** Each environment keeps them in files that git ignores, on the machine that runs it. Only blank templates are committed.
- **Each environment names its own folders.** Its `config.env` has one setting for every folder the stack reads or keeps files in, such as the models, the platforms, the prompt configs and the generated pipelines. Dev and Test point at different folders, so they never share files. See [Where files live](https://github.com/modeldrivendevopsai/mddoai/blob/main/ai/README.md#where-files-live).
- **A branch must contain the environments folder.** A branch older than the `infra/environments` folder needs `main` merged into it before you can start it on Dev.
- **Your IP address changes.** SSH then times out. Run the connect script again, or ask the Terraform owner to update the list.
- **Dev and Test are separate.** Each has its own containers and data, because the Compose project is named after the folder.

## Where the details live

- [infra/README.md](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/README.md): how environments are built from templates.
- [infra/vm/README.md](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/vm/README.md): the VM, its firewall, the setup script, access and tearing down.
- [infra/environments/test/README.md](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/environments/test/README.md): how the Test login works and how to set it up.
- The code: [Terraform](https://github.com/modeldrivendevopsai/mddoai/tree/main/infra/vm/terraform), [setup stages](https://github.com/modeldrivendevopsai/mddoai/tree/main/infra/vm/setup/stages) and [environment templates](https://github.com/modeldrivendevopsai/mddoai/tree/main/infra/environments/templates).
- The plan grows in versions. The [Versions](https://github.com/modeldrivendevopsai/mddoai/blob/main/infra/vm/README.md#versions) section says which one is current.
