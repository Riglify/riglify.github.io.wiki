<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🗂️ Supported Export Formats</h1><p>Riglify supports multiple export formats for bringing Roblox avatars into other programs.</p><p>Support is actively being developed, so the status of individual formats may change.</p><hr><h2>🟥 RBXM</h2><p><strong>Status:</strong> 🟢 Working</p><p>Roblox Model format.</p><p>Best suited for:</p><ul><li><p>Roblox Studio</p></li><li><p>Roblox workflows</p></li><li><p>Preserving Roblox model structure</p></li></ul><p>Riglify's full-avatar RBXM export has been successfully tested by importing the resulting model into Roblox Studio.</p><hr><h2>🟧 OBJ</h2><p><strong>Status:</strong> 🟡 Nearly Complete</p><p>Wavefront OBJ format.</p><p>Best suited for:</p><ul><li><p>Prisma3D</p></li><li><p>Blender</p></li><li><p>Blockbench</p></li><li><p>Other OBJ-compatible software</p></li></ul><p>Current support includes:</p><ul><li><p>✅ Avatar geometry</p></li><li><p>✅ <code inline="">.obj</code></p></li><li><p>✅ <code inline="">.mtl</code></p></li><li><p>✅ Texture downloading</p></li><li><p>✅ Multiple texture files</p></li><li><p>🔨 Accessory texture testing</p></li><li><p>🔨 Texture-to-MTL mapping improvements</p></li><li><p>🔨 Blockbench coordinate testing</p></li></ul><p>OBJ exports may contain:</p><pre><code class="language-text">textures/
├── texture_1.png
├── texture_2.png
├── texture_3.png
└── ...

Username.mtl
Username.obj
Riglify_Export_Info.txt
</code></pre><hr><h2>🟦 GLB</h2><p><strong>Status:</strong> 🟡 In Development</p><p>Binary glTF format.</p><p>Designed for convenient single-file 3D model distribution.</p><p>Current testing:</p><ul><li><p>✅ Avatar geometry</p></li><li><p>⚠️ Textures still being worked on</p></li></ul><hr><h2>🟨 FBX</h2><p><strong>Status:</strong> 🟡 Planned / In Development</p><p>Commonly used with:</p><ul><li><p>Blender</p></li><li><p>Unity</p></li><li><p>Unreal Engine</p></li><li><p>Other 3D software</p></li></ul><p>Full Riglify FBX support is planned after the main OBJ and GLB export systems are completed.</p><hr><h2>🟪 PLY</h2><p><strong>Status:</strong> 🟡 Planned</p><p>Polygon File Format.</p><p>Primarily useful for transferring raw 3D geometry.</p><p>Texture/material support may be limited depending on the format and target application.</p><hr><h2>⬜ STL</h2><p><strong>Status:</strong> 🟡 Planned</p><p>Stereolithography format.</p><p>Primarily intended for geometry and applications such as 3D printing.</p><p>STL does not provide the same material/texture capabilities as formats such as OBJ or GLB.</p><hr><h2>🟫 DAE</h2><p><strong>Status:</strong> 🟡 Planned</p><p>COLLADA format.</p><p>Designed for exchanging 3D scenes and assets between different applications.</p><hr><h2>🟩 MESH</h2><p><strong>Status:</strong> ⚪ Undecided</p><p>Riglify may eventually support a MESH export option.</p><p>The project may instead provide a converter tool if direct MESH generation is not practical.</p><hr><h1>📊 Quick Comparison</h1>
Format | Status | Geometry | Textures | Main Use
-- | -- | -- | -- | --
.RBXM | 🟢 Working | ✅ | ✅ | Roblox Studio
.OBJ | 🟡 ~90% | ✅ | 🔨 | 3D software
.GLB | 🟡 Development | ✅ | ⚠️ | Modern 3D workflows
.FBX | 🟡 Planned | 🔨 | 🔨 | Games / 3D software
.PLY | 🟡 Planned | 🔨 | ⚠️ | 3D geometry
.STL | 🟡 Planned | 🔨 | ❌ | 3D printing
.DAE | 🟡 Planned | 🔨 | 🔨 | 3D interchange
.MESH | ⚪ Undecided | — | — | Experimental

<hr><h2>⚠️ Format Compatibility</h2><p>An export being supported by Riglify does not necessarily mean every program will import it identically.</p><p>Differences can occur with:</p><ul><li><p>Coordinate systems</p></li><li><p>Scale</p></li><li><p>Materials</p></li><li><p>Textures</p></li><li><p>Rigging</p></li><li><p>Bone orientation</p></li><li><p>Layered clothing</p></li><li><p>Accessories</p></li></ul><p>Always test the exported model in the program you intend to use.</p><hr><h2>🛠️ Format Development</h2><p>Riglify's current priority is:</p><ol><li><p><strong>OBJ</strong></p></li><li><p><strong>GLB</strong></p></li><li><p><strong>Avatar body/geometry improvements</strong></p></li><li><p><strong>FBX</strong></p></li><li><p><strong>PLY</strong></p></li><li><p><strong>STL</strong></p></li><li><p><strong>DAE</strong></p></li><li><p><strong>MESH / converter investigation</strong></p></li></ol><p>As each format becomes reliable, its status will be updated here.</p></body></html><!--EndFragment-->
</body>
</html>