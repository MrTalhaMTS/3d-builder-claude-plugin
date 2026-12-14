---
name: build-3d-website
description: Use when the user wants to make, adapt, follow or publish a 3D website with 3D Builder, for example "make me a 3D site for my bakery", "show me the free 3D templates", "is my build finished" or "publish it". Covers choosing a template, starting a project, following the build and publishing.
---

# Building a 3D website with 3D Builder

3D Builder makes scroll-driven 3D websites. Everything here goes through the `3d-builder` MCP server, which acts as the signed-in person's own account. Their plan and credits apply.

## Workflow

1. **Look at the account first** with `get_account` when credits or premium templates matter. A free plan has 30 credits once and can use the four free templates. Paid plans (Starter, Pro, Studio) open every template.
2. **Choose a template** with `list_templates` (filter by `group` or `access`). Show the person a few options with their names, one-line descriptions and `liveDemo` links, and let them pick. Do not pick a premium template for a person on the free plan.
3. **Start the project.**
   - Use `create_project_from_template` for a template. Without brand details it is instant and costs no credits. With `brand_name`, `website_url`, `notes`, `colors` or `instruction` the AI adapts it and uses credits.
   - Use `create_project` only when no template fits. A full build costs the most credits.
   - Say what will use credits and wait for a yes before any call that uses them.
4. **Follow the build.** Builds run in the background. Call `get_project` with `wait_seconds` set to 25 and repeat until `running` is false. Report the `openInBuilder` link so the person can see it.
5. **Change it** with `send_message`. Use `mode: "plan"` when the person wants to hear what would change first. Only one build runs per project at a time.
6. **Publish** only when asked. Check the name with `check_site_address`, tell the person the exact address (`https://<name>.3dbuilder.dev`), and call `publish_site` with `confirm: true` only after they agree. Then use `get_site_status` until the site is live and give them the link.

## Rules

- Never invent template ids, project ids or addresses. Use values the tools returned.
- If a tool says a template is premium, explain that it needs a paid plan, name the four free templates, and offer one of them. Do not try to get around it.
- Quote credits as credits, not dollars.
- If a call fails, tell the person what the error said in plain words.
