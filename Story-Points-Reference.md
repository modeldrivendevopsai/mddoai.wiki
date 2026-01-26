# Story Points Estimation Standard (MDDOAI Research Team)

## Contents
1. [Purpose](#1-purpose)
2. [Story Point Scale](#2-story-point-scale)
3. [Reference Task for 1 Story Point (1 SP)](#3-reference-task-for-1-story-point-1-sp)
   - [Objective Scope Information](#31-objective-scope-information)
   - [Steps Included in the 1 SP Reference Task](#32-steps-included-in-the-1-sp-reference-task)
   - [Completion Criteria for 1 SP](#33-completion-criteria-for-1-sp)
4. [Task Splitting Rule](#4-task-splitting-rule)
5. [Team Agreement and Use](#5-team-agreement-and-use)
6. [Summary](#6-summary)

---

## 1. Purpose

This document explains how Story Points are used in the MDDOAI research team. The goal is to keep estimation consistent between team members. It also helps to plan tasks in a clear and fair way. Story Points are not the same as hours. They represent effort in a relative way. Effort includes complexity, uncertainty, and implementation work.

## 2. Story Point Scale

The team uses only these values:
- **0.5 SP**
- **1 SP**
- **2 SP**

No story point value above 2 SP is allowed. If a task looks bigger than 2 SP, it must be divided into smaller tasks. This rule keeps tasks small and easier to deliver.

## 3. Reference Task for 1 Story Point (1 SP)

1 Story Point (1 SP) is defined as the following reference task:

> **"MDDOAI: Develop GitLab PSM → GitLab CI/CD code generation using Acceleo"**

This reference task is the baseline for estimation. All other tasks must be compared with this reference.

### 3.1 Objective Scope Information

This reference task is based on the GitLab PSM metamodel. The GitLab PSM metamodel contains 20 classes. The root element for generation is the Pipeline class. The output contains a single generated YAML file. This information is included to keep the reference clear and measurable. It also reduces subjective interpretation.

### 3.2 Steps Included in the 1 SP Reference Task

The 1 SP reference task includes these steps:
- Open the Acceleo project in Eclipse.
- Add around 20 model-to-code rules in the MTL file, based on the GitLab PSM metamodel.
- Generate the `.gitlab-ci.yml` file from the Pipeline model.
- Check that stages, jobs, and scripts are generated correctly.
- Fix small formatting issues if needed.
- Fix generation issues and run again.

Repeat until the output works as expected. Small fixes are included here. For example, indentation correction or missing YAML keys.

### 3.3 Completion Criteria for 1 SP

The task is completed when:
- The generator runs without errors.
- The `.gitlab-ci.yml` file is created successfully.
- The file contains stages and at least one job.
- Each generated job contains a valid script section.
- The YAML is correctly formatted and readable.

## 4. Task Splitting Rule

Tasks above 2 Story Points are not allowed. If a task looks bigger than 2 SP, it must be split.

A task should be divided when:
- It contains multiple independent features.
- It mixes metamodel changes and generator changes.
- It has many unknown or unclear requirements.
- It is too hard to verify in one delivery.
- It would take too long without clear checkpoints.

Splitting helps in planning. It also reduces risk and confusion.

## 5. Team Agreement and Use

This document is an agreed standard for the MDDOAI team. Every team member should follow it for all tickets and tasks. If anyone disagrees, they should compare again with the 1 SP reference task. The goal is consistent and fair estimation. It is not meant to predict exact time. This document can be updated in the future. Updates must be discussed and agreed by the team.

## 6. Summary

- The story point scale is: **0.5, 1, 2**.
- The 1 SP baseline is the **GitLab PSM to YAML generation task using Acceleo**.
- The GitLab PSM metamodel contains **20 classes**.
- Any task bigger than **2 SP must be split**.
- Story points represent **relative effort, not hours**.