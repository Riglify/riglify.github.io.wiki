# 🚀 Welcome to the Riglify Wiki!

**Riglify** is an open-source Roblox avatar importing and exporting tool designed to make it easier to take Roblox characters, accessories, and assets into other programs and workflows.

Whether you're importing an avatar into **Prisma3D, Blender, Blockbench, Roblox Studio**, or another supported application, Riglify aims to make the process as simple and reliable as possible.

This wiki contains documentation, troubleshooting information, technical notes, and solutions to problems discovered during Riglify's development.

---

## 📖 Navigating the Wiki

### 🏁 Getting Started

Learn how to use Riglify, import Roblox avatars, download assets, and export characters into different formats.

### 👤 Avatar Importing

Information about Roblox avatar loading, currently-worn items, body parts, accessories, thumbnails, and avatar data.

### 📦 Asset Downloads

Documentation for downloading individual Roblox assets, including accessories, clothing, body parts, and other supported items.

### 🗂️ Export Formats

Learn about Riglify's supported avatar export formats and how each format works.

Current formats include:

* **RBXM** — Roblox Model
* **OBJ** — Wavefront OBJ
* **GLB** — Binary glTF
* **FBX** — Autodesk FBX
* **PLY** — Polygon File Format
* **STL** — Stereolithography
* **DAE** — COLLADA
* **MESH** — (WIP) - Experimental / future support

Each format may have different requirements for geometry, materials, textures, coordinates, and compatibility with other programs.

### 🎨 Textures & Materials

Documentation for avatar textures, `.mtl` files, material references, accessory textures, texture paths, and other texture-related problems.

### 🧩 Roblox Assets

Learn how Riglify handles different Roblox asset types, including body parts, accessories, layered clothing, heads, and other wearable assets.

### 🛠️ Troubleshooting & FAQ

Solutions to common Riglify problems, errors, broken downloads, missing textures, incorrect positioning, unsupported assets, and compatibility issues.

If something breaks, **check this section first.**

### 💻 Developer Documentation

Technical information for contributors and developers working on Riglify, including the frontend, backend, Roblox Open Cloud integration, export systems, APIs, and project architecture.

---

# 🐛 Troubleshooting

Riglify is constantly being improved, and some Roblox assets or third-party programs may behave differently than expected.

When documenting a problem, try to include:

* What you were trying to download or export
* Which format you were using
* Which program you imported it into
* The error message, if there was one
* Relevant screenshots
* Server/browser console logs when available
* The Roblox avatar or asset involved

This makes problems much easier to reproduce and fix.

### 💡 Known Issues

Known issues should be documented here as they're discovered.

Example:

> **OBJ textures missing in [program]**
>
> Check that the `.obj`, `.mtl`, and `textures/` folder were all extracted together and that the MTL references the correct texture paths.

---

# 🤝 Contributing

The Riglify Wiki is a living collection of everything we learn while building and using Riglify.

If you discover a bug, find a solution to an existing problem, notice outdated information, or want to document something new, feel free to contribute.

Useful contributions include:

* 🐛 Bug fixes and troubleshooting solutions
* 📖 New documentation
* 🔧 Technical explanations
* 🎨 Texture/material compatibility notes
* 📦 Export-format information
* 🧪 Testing results
* 💡 Feature documentation

When possible, include the **problem → cause → solution** so future Riglify users don't have to fight the same problem twice.

---

## 🌐 About Riglify

Riglify was created to help Roblox creators easily import avatars, bundles, models, and accessories into Prisma3D and other animation software.

Many existing tools out there stopped working, became outdated, or felt unsafe to use. Riglify aims to provide a cleaner, modern, and community-focused alternative.

I was inspired by *faizda.my.id* until the site shut down permanently. This project does something similar, but mostly focuses on accessibility, creator freedom, and mobile-friendly tools.

**Riglify — Roblox avatars, wherever you create.**
