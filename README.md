# Agent Skills

This repository contains specialized "skills" for agentic AI assistants. Each skill is a collection of instructions, scripts, and resources that extend the capabilities of the assistant for specific tasks.

## Available Skills

| Skill Name                                                                | Description                                                   |
| :------------------------------------------------------------------------ | :------------------------------------------------------------ |
| [supabase-edge-functions-config](supabase-edge-functions-config/SKILL.md) | Configures TypeScript and ESLint for Supabase Edge Functions. |

## How to Use

When you encounter a task that aligns with one of these skills, the assistant will:

1.  Read the `SKILL.md` file in the relevant skill directory.
2.  Follow the instructions provided within that skill to complete the task.

## Structure

Each skill is contained within its own directory and MUST include:

- `SKILL.md`: The main instruction file with metadata and implementation details.
- `scripts/`: (Optional) Helper scripts and utilities.
- `templates/`: (Optional) Configuration templates or boilerplates.
- `resources/`: (Optional) Additional assets or documentation.

## Contributing

To add a new skill:

1.  Create a new directory named after the skill.
2.  Add a `SKILL.md` file with the required metadata (name, description).
3.  Add any necessary supporting files (scripts, templates, etc.).
4.  Update this `README.md` to include the new skill in the "Available Skills" table.
