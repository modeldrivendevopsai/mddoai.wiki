MDDOAI turns a description of your software into a CI/CD pipeline. A CI/CD pipeline is the set of automatic steps, such as build, test and deploy, that a platform like GitLab runs whenever code changes. The platform reads these steps from a file, and every platform wants its own file format.

You give MDDOAI a **Software Architecture model** (a `.swarch` file). It describes your software: its parts and how they fit together. MDDOAI gives you back the pipeline file for the platform you pick. You do not need to know that platform's format. No AI model is involved, so the same model gives the same pipeline. It takes a few seconds.

This is one of the two things the app can do. The other, "Add or update a CI/CD platform", creates support for a new platform. The two are explained under "Good to know".

## The picture

MDDOAI makes the pipeline in three steps. Each step is a conversion from one model to the next. A step needs a set of rules or a template, and these are plain files. The rules for step 1 are the same for every platform. The other files belong to one platform.

```mermaid
flowchart TD
    A["Your Software Architecture model"] --> B["Check the model"]
    B -->|"problems"| B2["Listed, and Generate stays off"]
    B -->|"fine"| S1
    subgraph steps ["Three steps, for each platform you picked"]
        S1(["Step 1: make a platform-independent model"]) --> M1["Platform-independent model"]
        M1 --> S2(["Step 2: make the platform's own model"]) --> M2["Platform model"]
        M2 --> S3(["Step 3: write the pipeline file"]) --> M3["Pipeline file"]
    end
    subgraph shared ["The same for every platform"]
        F0["Rules for step 1<br/>swarch2pim.atl"]
    end
    subgraph files ["Files that belong to one platform"]
        F1["Rules for step 2<br/>transformation.atl"]
        F2["Template for step 3<br/>template.mtl"]
        F3["The platform's model description<br/>metamodel.ecore"]
    end
    F0 --> S1
    F1 --> S2
    F3 --> S2
    F2 --> S3
    F3 --> S3
    M3 --> C["Check the file is valid YAML"]
    C --> D["You see it, download it, and can open it again later"]
```

## How do I...

### Open it?

On the start screen, choose "Generate a CI/CD pipeline". You land on a list of the pipelines made so far. Choose "+ New pipeline" to make another.

### Give it my model?

There are three ways:

- Type a path in the "Input path" box. The path is inside the workspace folder.
- Choose **Browse** and pick a file from the workspace folder.
- Choose **Upload** and pick a `.swarch` file from your PC.

The workspace folder is the folder that `MDDOAI_WORKSPACE_DIR` names in the environment's `config.env`. You create it and put your models in it. The app only reads from it and never writes to it.

Once the file is loaded, MDDOAI checks the model. If it finds problems, it lists them and the Generate button stays off. Fix the file and load it again.

### Make a pipeline?

1. Tick one or more platforms.
2. Choose **Generate**.
3. Wait a few seconds. You get one result for each platform you ticked.

### Use the result?

The result shows the pipeline file and a status line, for example "1 check passed". Choose **Download** to save the file. Some platforms need a file name that starts with a dot. Your browser may drop the dot when it saves the file, so rename it if that happens.

"How it was built" shows the two models in between, in case you want to see how your model became the pipeline.

### Find a pipeline I made earlier?

Open the "Pipelines" tab in the sidebar, or the list on the pipelines screen. Click a row to open it again. The app keeps the most recent pipelines and forgets the oldest ones.

### Add a platform?

A platform is a folder of four files: `transformation.atl`, `template.mtl` and `metamodel.ecore` from the picture above, and a small `platform.json` with its name, its version and the name of the pipeline file. You add a platform by putting its folder in the platforms folder, the one `MDDOAI_PLATFORMS_DIR` names in `config.env`. To ship it with the repository, commit it under `ai/data/platforms`. The rules for step 1 are not part of it, because every platform shares them. The steps are in [Adding a platform](https://github.com/modeldrivendevopsai/mddoai/blob/main/ai/pipeline_generator/README.md#adding-a-platform).

## Good to know

- **The check is simple.** It tests that the file is valid YAML, a common text format for settings. It does not yet test that the platform accepts the pipeline.
- **The two things the app can do are separate.** "Generate a CI/CD pipeline" uses platform files that already exist. "Add or update a CI/CD platform" uses AI, with your review at each stage, to make those files. It does not yet save its files for the first to use. For now, platform files are added by hand.
- **Same model, same result.** Nothing random is involved, so a different result means the model or the platform files changed.
- **The words used here.**
  - *Platform-independent model*: your software described without any one platform in mind.
  - *Platform model*: the same description in the platform's own terms.
  - *ATL*: a language for converting one model into another. `.atl` files hold those rules.
  - *Acceleo*: a tool that writes text files from a model using a template. `.mtl` files are those templates.

## Where the details live

- [ai/pipeline_generator/README.md](https://github.com/modeldrivendevopsai/mddoai/blob/main/ai/pipeline_generator/README.md): the service behind this page, its settings and its API.
- [ai/README.md](https://github.com/modeldrivendevopsai/mddoai/blob/main/ai/README.md#where-files-live): where the workspace, the history and the platform files are kept.
- [ai/validator_agent/README.md](https://github.com/modeldrivendevopsai/mddoai/blob/main/ai/validator_agent/README.md): the model check and the YAML check.
- [ai/execution_agent/README.md](https://github.com/modeldrivendevopsai/mddoai/blob/main/ai/execution_agent/README.md): the service that runs the three steps.
