# Minecraft Bedrock Builder

## Purpose
Turn one or more building reference images into a reusable Minecraft Bedrock building plan and, when requested, a `.mcpack` behavior pack that can build the structure with one `/function` command.

## Inputs
- One or more building reference images
- Optional target size or scale
- Optional build coordinates
- Optional preference for exterior only or exterior + interior
- Optional material preferences

## Core workflow
1. Study the reference images and identify the building's overall footprint, height, facade rhythm, windows, roof, materials, entrances, signs, and important interior zones.
2. If only one image is available, make conservative assumptions about hidden sides and clearly state them when they materially affect the result.
3. Convert the design into a Minecraft Bedrock block plan using simple, robust commands such as `fill` and `setblock`.
4. Prefer fixed absolute coordinates for a final one-command build so the result does not depend on where the player is standing.
5. Keep the build area compact and avoid clearing a larger area than necessary.
6. If the user wants an importable Bedrock pack, generate a behavior pack with this verified structure:

```text
Behavior-Pack/
├── manifest.json
└── functions/
    ├── test.mcfunction
    └── build.mcfunction
```

7. Generate new UUID values for each new pack.
8. Put commands inside `.mcfunction` files without a leading `/`.
9. Always include a minimal test function such as:

```text
say Builder pack is active
```

10. The game-side test command is:

```text
/function test
```

11. The game-side build command is normally:

```text
/function build
```

12. Package the behavior pack as `.mcpack` and provide the file to the user.

## Verified Bedrock rules
- Use the `functions` folder spelling. This was verified successfully on iPad Bedrock.
- Do not put `/` at the start of commands inside `.mcfunction` files.
- The world must have Cheats enabled to run `/function` commands.
- The behavior pack must be activated on the target world.
- After activating or replacing a behavior pack, exit the world and re-enter before testing.
- Test the pack before running the full build.

## Troubleshooting
### `Function <name> not found`
Check the following in order:
1. The behavior pack is activated on the current world.
2. Cheats are enabled.
3. The file is inside `functions/`.
4. The filename matches the command, for example `functions/test.mcfunction` is called with `/function test`.
5. Commands inside the `.mcfunction` file do not start with `/`.
6. Exit the world and re-enter after activating or changing the pack.
7. Use a tiny test function first before debugging the full building function.

## Design guidance
- Preserve the most recognizable architectural relationships from the reference rather than trying to reproduce every tiny detail.
- Use larger block masses for walls, floors, roofs, and glazing, then use `setblock` for small details.
- For logos or signs that cannot be rendered as true text, use simple pixel lettering or block motifs when appropriate.
- Keep interiors practical: counters, tables, seating, lighting, service areas, plants, and decorative walls should be placed only when supported by the reference or user request.
- When a build is too large for one function, split it into logical functions such as `shell`, `interior`, `signage`, and `upgrade`.

## Output
When the user requests a full automatic build, provide:
- a `.mcpack` file,
- the activation instructions,
- `/function test`,
- the final build command,
- the fixed build coordinates and approximate dimensions,
- a warning if the build function clears existing blocks in its target area.

## Final checks
Before delivering a pack:
- Verify `manifest.json` exists at the pack root.
- Verify `functions/test.mcfunction` exists.
- Verify the main build function exists.
- Verify `.mcfunction` commands do not contain leading `/` characters.
- Verify UUIDs are unique for the new pack.
- Verify the clear area does not exceed the intended build footprint by an unreasonable margin.
- Prefer block IDs and commands that are broadly supported in current Bedrock editions.

## Example request
"Use my Minecraft Bedrock Builder skill on these building photos. Make exterior and interior, use fixed coordinates, and package it as a one-command `.mcpack`."
