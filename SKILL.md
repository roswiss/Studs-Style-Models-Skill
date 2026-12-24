---
name: blender-stud-style
description: Create, revise, or review 3D models in Blender from a user's description or visual references in classic Roblox stud style (Studs Style, Stud-Stil, Noppenstil). Use for props, creatures, characters, vehicles, machines, architecture, terrain, and complete scenes with bold block forms and square studs printed into the surface texture. Works without a specific game, asset library, or plugin.
---

# Blender Stud Style

**Let the brief determine what to build. Let the style determine how to build it.** Shape the silhouette with a few large, deliberately placed solids per feature. Draw the small square studs in a flat, repeating UV texture. A long beam stays one beam even when it shows twenty studs.

## Interpret the request

- Follow the user's subject, quantities, proportions, colors, function, pose, mood, scale, and exclusions. Treat explicit choices as constraints. Use the defaults below only for gaps.
- Identify the two or three traits that make this particular design recognizable at a glance. Preserve those traits when simplifying a curve, mechanism, face, or costume.
- If references are supplied, distinguish the subject reference from the style reference. Read the proportions, depth, construction, and color relationships. Build original geometry and materials. Leave screenshot backgrounds, text, and interface elements out unless requested.
- When a detail is unspecified, make a coherent choice and proceed. Ask only when a missing decision materially affects fit, function, or the requested deliverable. For an isolated object, omit unrelated scenery, labels, characters, and bases.
- For a modeling request, build the editable asset in Blender when available. For a design brief or review, stay within that scope. If Blender is unavailable, provide a runnable Blender Python script when useful and identify anything you could not verify.

## Build the silhouette

1. Establish the unit scale, front, ground plane, intended viewing distance, and any required contact points. Use a temporary scale guide when fit matters.
2. Block out the dominant volume in a neutral material. Inspect the silhouette from the intended camera and a second angle. Keep the characteristic gaps visible, such as the opening of a handle, the space under a vehicle, or the gap between ears.
3. Add secondary masses that change the outline, explain the construction, support motion, or mark a material boundary. Vary width, depth, and height independently. Use offsets and overhangs where the design calls for them. Preserve intentional symmetry.
4. Use long rotated beams for diagonals, broad wedges for slopes, and a few clean facets for curves. Keep round parts recognizably round when their function or the brief requires it. Avoid voxel fills, rows of tiny cubes, stair-stepped diagonals, and merged meshes that retain a voxel outline.
5. Keep broad faces flat. Use a small bevel only where a light edge improves readability. Seat joints and supports deliberately. Remove coincident exposed faces, unintended gaps, floating attachments, and shading artifacts.
6. Keep the source editable. Group parts by function, name them clearly, and put moving pieces on separate objects with origins at their real hinges, axles, or joints. Reuse mesh data for identical parts where appropriate.

### Adapt the construction to the subject

| Subject | Construction decisions |
| --- | --- |
| Props and tools | Make the grip, working end, and balance legible. Size the handle opening for the intended hand. Keep the mounting point usable. |
| Machines and vehicles | Show how the body is supported and where power or motion goes. Leave clearance around wheels, rotors, tracks, and opening panels. Test a moving part at both extremes. |
| Animals and characters | Start with the line of action, head, torso, and weight-bearing limbs. Preserve species-specific anatomy and the requested expression. Use shape and pose to distinguish characters. Keep eyes, pupils, highlights, and small mouth shapes clean. |
| Buildings | Establish scale with an entrance, floor heights, and roof span. Recess openings, give roofs a real overhang, and use broad trim to separate materials. Build the visible back and sides. |
| Plants and terrain | Use a few branching beams, overlapping canopy plates, or broad offset terraces. Vary the outline and leave open ground. Carry the material around the sides and under exposed ledges. |
| Complete scenes | Give the place a recognizable landmark, an approach, readable middle ground, and a backdrop. Group details near focal points, leave quiet areas, and preserve circulation and sight lines. Check every intended approach, including below for suspended structures. |

These are examples of construction choices. Invent the appropriate structure for any other subject. For a series, keep common scale, material response, and design cues. Change the silhouette, proportions, or mechanism between distinct designs. Use color-only changes when the user asks for skins.

## Color and surface

Choose a dominant color per material, a slightly lighter exposed face when useful, and a restrained accent for the focus. Keep dark edges distinguishable and leave highlight room on pale surfaces. Use a satin or matte response for painted blocks. A Principled BSDF roughness around 0.65–0.85 is a useful starting range. Respect requested finishes such as glass, metal, or water.

Apply the square pattern to exposed block surfaces, including backs, sides, and visible undersides. Keep fine facial features, transparent panes, lettering, polished lenses, and tiny details legible. A faint large checker pattern can help communicate scale on expansive ground or walls. It is optional.

**Studs are a surface treatment.** Keep the outer contour straight. Avoid meshes, array modifiers, booleans, displacement, and geometry nodes for individual studs. The pattern should read clearly nearby and recede at normal viewing distance.

### Create the tile without external files

Use a seamless neutral tile with four cells per axis. Center one softly squared stud in each cell, about 64% of its width. Give the stud a quiet face, a narrow light rim along its upper and right edges, and a short dark rim along the opposite edges. Keep the cell boundary flat. Use the same light convention across the asset.

The optional Blender Python helper below creates the packed grayscale tile and maps planar parts. Run it once in Blender's Python environment. It requires only bundled modules. Reuse the returned image across materials. Call the UV helper on new, flat-sided mesh objects with scale applied. It writes only the named UV layer. Use a new layer name when preserving an existing map.

```python
import bpy
from math import hypot
from mathutils import Vector


def stud_tile():
    size, cell = 512, 128
    image = bpy.data.images.new("Square Studs 4x4", width=size, height=size, alpha=False)
    image.colorspace_settings.name = "Non-Color"
    pixels = []
    for j in range(cell):
        row = []
        for i in range(cell):
            x = (i + 0.5) / cell - 0.5
            y = (j + 0.5) / cell - 0.5
            a, b = abs(x) - 0.27, abs(y) - 0.27
            d = hypot(max(a, 0), max(b, 0)) + min(max(a, b), 0) - 0.05
            rim = max(0.0, 1.0 - abs(d) / 0.055)
            light = max(-1.0, min(1.0, (x + y) / 0.22))
            face = min(1.0, max(0.0, -d / 0.04))
            value = 0.5 + 0.035 * face + 0.38 * rim * light
            row.extend((value, value, value, 1.0))
        pixels.extend(row * (size // cell))
    image.pixels.foreach_set(pixels * (size // cell))
    image.update()
    image.pack()
    return image


def stud_uv(obj, pitch, layer_name="Studs"):
    if pitch <= 0:
        raise ValueError("Stud spacing must be positive")
    mesh = obj.data
    mesh.update()
    layer = mesh.uv_layers.get(layer_name) or mesh.uv_layers.new(name=layer_name)
    span = 4.0 * pitch
    for face in mesh.polygons:
        n = face.normal.normalized()
        up = Vector((0, 0, 1)) if abs(n.z) < 0.95 else Vector((0, 1, 0))
        u = up.cross(n).normalized()
        v = n.cross(u).normalized()
        for index in face.loop_indices:
            p = mesh.vertices[mesh.loops[index].vertex_index].co
            layer.data[index].uv = (p.dot(u) / span, p.dot(v) / span)
    mesh.update()
    return layer
```

1. Call `tile = stud_tile()` once. For each suitable mesh object `part`, call `stud_uv(part, pitch=0.5)` with the spacing you chose.
2. Add a **UV Map** node and select the **Studs** layer in its dropdown. Connect its UV output to the Vector input of an **Image Texture** node. Select the packed **Square Studs 4x4** image and set the extension to **Repeat**.
3. Feed the material's base color into A and the image's Color output into B of a **Mix Color** node set to **Overlay**. Start with a factor of 0.15–0.25. Connect the result to **Principled BSDF → Base Color**.
4. Adjust the contrast in the intended lighting. Use a tinted near-white or near-black when a pure extreme hides the pattern.

## Keep the grid square

A unit of length and the visual spacing of the studs are independent. Pick a center-to-center spacing based on the asset's size and viewing distance. Keep it consistent across related parts.

- For a tile with `N` studs per side and spacing `p`, one UV repeat spans `N × p` model units. A face of width `W` and height `H` needs UV spans `W / (N × p)` and `H / (N × p)`.
- With four studs per side and spacing 2, a 16 × 4 face spans 2 × 0.5 UV tiles and displays 8 × 2 stud intervals. Doubling the length doubles the repeats along that axis.
- For aligned panels that should read as one continuous surface, use a common origin for the UV coordinates or offset the islands to match at seams. On curved shells, unwrap a continuous strip with its seam out of view and map the end caps separately.
- Check nonuniform scaling, mirrored pieces, and linked duplicates. A scaled instance may need its own mesh and UVs. Preserve rig transforms when adjusting texel density. Keep the grid attached to moving parts.

## Review and deliver

- **Shape check.** Hide the texture and review a small preview. Compare the silhouette, proportions, count, and distinguishing features against the user's brief. If the object reads as a pile of cubes, consolidate neighboring pieces.
- **Material check.** Inspect a close three-quarter view and the least visible side. Look for stretched studs, inconsistent spacing, reversed normals, seams, clipping, and flicker. Reduce tile contrast or increase spacing if the grid shimmers at distance.
- **Use check.** Verify the dimensions, ground contact, clearances, and pivots relevant to the request. For environments, inspect the main route at viewer height and from above. Keep preview lighting, optional effects, scale guides, and collision proxies separate from the visible asset.
- **Handoff.** Preserve existing work. Save the editable source in the requested location and pack generated textures. Show a material preview from the intended angle and a second view that reveals depth when possible. State any important assumptions and unverified checks.
- **Export only when requested.** If the destination cannot reproduce the shader, bake the final color to a separate non-overlapping UV set or provide an equivalent supported material. Reopen the export in the target viewer and check size, orientation, pivots, and texture scale when available. Keep publishing and uploads separate from modeling.
