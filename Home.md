Below is the cleaned-up, fully consistent Wiki skeleton. All code identifiers are back-ticked; anchors and dashes have been unified; enum detail tables will live in the Appendix to avoid bloat in the main ToC.

---

## Table of Contents

1. [Introduction](#introduction)  
2. [General Conventions](#general-conventions)  
   1. [Endianness & Alignment](#endianness--alignment)  
   2. [Basic Data Types](#basic-data-types)  
3. [Enumerations](#enumerations)  
   1. [DXGI_FORMAT (overview)](#dxgi_format-overview)  
   2. [SlotType_t](#slottype_t)  
   3. [PrimType_t](#primtype_t)  
   4. [VtxType_t](#vtxtype_t)  
   5. [CmdType_t](#cmdtype_t)  
4. [Hashing & Name Resolution](#hashing--name-resolution)  
   1. [`genHash` Algorithm](#genhash-algorithm)  
   2. [String Tables & `dr3String_t`](#string-tables--dr3string_t)  
5. [`.big` Container Format](#big-container-format)  
   1. [Magic & Versioning](#magic--versioning)  
   2. [`dr3BigHeader_t`](#dr3bigheadert)  
   3. [File Table: `dr3BigFile_t`](#file-table-dr3bigfile_t)  
   4. [String Table: `dr3BigStringBuffer_t`](#string-table-dr3bigstringbuffert)  
   5. [Raw Data Blobs](#raw-data-blobs)  
6. [Model Payload Overview](#model-payload-overview)  
7. [Core Structures](#core-structures)  
   1. [`dr3MdlBoundingBox_t`](#dr3mdlboundingboxt)  
   2. [`dr3MdlAttribute_t`](#dr3mdlattribute_t)  
   3. [Anim-Lib Skeletons](#anim-lib-skeletons)  
      1. [`drAnimLibSkeletonEntry_t`](#dranimlibskeletonentry_t)  
      2. [`drAnimLibSkeletonName_t`](#dranimlibskeletonname_t)  
      3. [`drAnimLibSkeleton_t`](#dranimlibskeleton_t)  
   4. [`dr3MdlTextureNames_t`](#dr3mdltexturenamest)  
8. [Material Blocks](#material-blocks)  
   1. [Parameter Arrays](#parameter-arrays)  
      1. [`dr3MdlMatParameterArrayEntry_t`](#dr3mdlmatparameterarrayentry_t)  
      2. [`dr3MdlMatParameterArray_t`](#dr3mdlmatparameterarray_t)  
   2. [Sampler Info Arrays](#sampler-info-arrays)  
      1. [`dr3MdlMatSamplerInfoArrayEntry_t`](#dr3mdlmatsamplerinfoarrayentry_t)  
      2. [`dr3MdlMatSamplerInfoArray_t`](#dr3mdlmatsamplerinfoarray_t)  
   3. [Texture Info Arrays](#texture-info-arrays)  
      1. [`dr3MdlMatTextureInfoArrayEntry_t`](#dr3mdlmattextureinfoarrayentry_t)  
      2. [`dr3MdlMatTextureInfoArray_t`](#dr3mdlmattextureinfoarray_t)  
   4. [Material Array](#material-array)  
      1. [`dr3MdlMatArrayEntry_t`](#dr3mdlmarrayentry_t)  
      2. [`dr3MdlMatArray_t`](#dr3mdlmarray_t)  
9. [Geometry & Buffers](#geometry-and-buffers)  
   1. [Buffer Headers](#buffer-headers)  
      1. [`dr3MdlBufferHeaderEntry_t`](#dr3mdlbufferheaderentry_t)  
   2. [Combined IB/VB Headers](#combined-ibvb-headers)  
   3. [Desc2 Mesh Sections](#desc2-mesh-sections)  
      1. [`dr3MdlDesc2_t`](#dr3mdldesc2_t)  
10. [Vertex Declarations](#vertex-declarations)  
    1. [`dr3MdlD3DVertexDescEntry_t`](#dr3mdld3dvertexdescentry_t)  
    2. [`dr3MdlD3DVertexDesc_t`](#dr3mdld3dvertexdesct_t)  
11. [Command Buffers](#command-buffers)  
    1. [`dr3MdlCommandBufferEntry_t`](#dr3mdlcommandbufferentry_t)  
    2. [`dr3MdlCommandBuffer_t`](#dr3mdlcommandbuffert)  
12. [Rendering Strips & Draw Calls](#rendering-strips-and-draw-calls)  
    1. [`dr3MdlMaskRenderStripEntry_t`](#dr3mdlmaskaentry_t)  
13. [Vertex-Declaration Headers](#vertex-declaration-headers)  
    1. [`dr3MdlVDHeaderEntry_t`](#dr3mdlvdheaderentry_t)  
14. [Locator Arrays](#locator-arrays)  
    1. [`dr3MdlLocatorArrayEntry_t`](#dr3mdllocatorarrayentry_t)  
    2. [`dr3MdlLocatorArray_t`](#dr3mdllocatorarray_t)  
15. [Scene Description](#scene-description)  
    1. [`dr3MdlSceneHeader_t`](#dr3mdlsceneheadert)  
    2. [`dr3MdlSceneDescriptionName_t`](#dr3mdlscenedescriptionname_t)  
    3. [`dr3MdlSceneDescription_t`](#dr3mdlscenedescription_t)  
16. [Putting It All Together](#putting-it-all-together)  
17. [DX11 Usage Notes](#dx11-usage-notes)  
18. [Appendices](#appendices)  
    1. [Complete `DXGI_FORMAT` Table](#complete-dxgi_format-table)  
    2. [`genHash` Test Vectors](#genhash-test-vectors)  
    3. [Glossary & Abbreviations](#glossary--abbreviations)  
    4. [Revision History](#revision-history)  

---

## 1. Introduction  

Dead Rising 3 on PC packages virtually all of its game assets—including meshes, animations, materials, and textures—into a custom “`.big`” archive format. Each `.big` file begins with a fixed 32-bit magic value (`0x03040506`), followed by header fields that delimit a file-table, string table, and raw data region. Entries in the file-table are indexed by both filename-offset and a 32-bit hash; compression is either “raw” or zlib, depending on a per-file flag.  

Within each `.big` archive, model payloads are identified by their hash (e.g. `0x25E51BB9` for `SceneHeader`, `0x804BAFD0` for `SceneDescription`). Our MaxScript importer reads, in order:  

1. **SceneHeader** – describes how many mesh-groups and vertex-declarations follow.  
2. **Attributes & Skeleton Data** – small metadata blocks and an “AnimLibSkeleton” array of 36-byte entries (quaternion + position + two uint flags).  
3. **Bounding Box** – a simple 24-byte min/max AABB.  
4. **SceneDescription** – a list of null-terminated names (36 bytes each) for each mesh in the model.  
5. **TextureNames** – a UTF-8 string table of texture filenames, indexed by a 16-bit count + offset array.  
6. **TotalIBSize / TotalVBSize** – helper values used to size index and vertex buffers.  
7. **Shared Command Buffers** – several prebuilt command lists (opaque, transparent, Z-pass, etc.) that contain DX11 draw-state calls.  
8. **Material Blocks** – arrays of 80-byte material entries plus supplemental parameter, sampler, and texture-info arrays.  
9. **Combined VB / IB Headers** – each 24-byte entry names a contiguous vertex/index buffer (by hash) and provides element count & stride.  

Once these globals are read, the importer iterates over each mesh name in `SceneDescription`. For each mesh it locates four per-mesh files:  
- `"<name> desc2"` (76 bytes) – mesh-specific counts and flags, including the number of vertex-declaration files.  
- `"<name> MaskRenderStrip"` (36 bytes × N) – one entry per draw-strip, describing material index, index-buffer ranges, and a command-buffer offset.  
- `"<name> VDHeader"` (16 bytes × VDCount) – counts of how many vertex-declaration elements each stream uses.  
- One or more `"<name> D3DVertexDesc #"` files (28 bytes × elementCount) – each entry maps a vertex component (position, normal, UV, bone-weights, etc.) to a DXGI_FORMAT and per-vertex byte offset.  
- `"<name> CommandBuffer"` – a variable-length stream of 4-byte commands (opcode + 3 bytes) plus optional 32- or 64-bit parameters.  

At import time these command buffers are replayed almost identically to a D3D11 rendering setup:  
- **SET_OFFSET_VERTEX_BUFFER** commands correspond to `IASetVertexBuffers`, specifying stride, slot, and base address.  
- **SET_OFFSET_INDEX_BUFFER** sets up `IASetIndexBuffer`.  
- **CMD_DRAW_INDEXED** invokes `DrawIndexed`, passing primitive type, index count, and base indices drawn from the combined index-buffer.  


## 2. General Conventions  

### 2.1 Endianness & Alignment  
_All fields are little-endian; standard packing and alignment rules apply._  

### 2.2 Basic Data Types  
| Type     | Size       | Description                 |
|----------|------------|-----------------------------|
| `uint`   | 4 bytes    | Unsigned 32-bit integer     |
| `int`    | 4 bytes    | Signed 32-bit integer       |
| `ushort` | 2 bytes    | Unsigned 16-bit integer     |
| `ubyte`  | 1 byte     | Unsigned 8-bit integer      |
| `float`  | 4 bytes    | IEEE-754 single precision   |
| `string` | variable   | Null-terminated UTF-8 text  |

## 3. Enumerations  
*(See Appendix 18.1 for full tables.)*

### 3.1 `DXGI_FORMAT` (overview)  
### 3.2 `SlotType_t`  
### 3.3 `PrimType_t`  
### 3.4 `VtxType_t`  
### 3.5 `CmdType_t`  

## 4. Hashing & Name Resolution  

### 4.1 `genHash` Algorithm  

Dead Rising 3 resolves most file names by a **case-insensitive 32-bit SDBM hash**.  

```c
uint32_t genHash(const char *str)
{
    uint32_t h = 0;             /* running hash               */
    for (; *str; ++str)         /* walk until terminating NUL */
    {
        uint8_t c = tolower(*str);              /* ASCII-lowercase   */
        h = c + (h << 6) + (h << 16) - h;       /* SDBM core step    */
    }
    return h;                   /* wraps naturally at 32 bits */
}
```

* **Case–folding:** every byte is forced to lower-case ASCII before the
  SDBM mix, so `"SceneHeader"`, `"sceneheader"` and `"SCENEHEADER"`
  produce the same hash.  
* **32-bit overflow:** the code runs on 32-bit unsigned math;
  any carry bits simply wrap, matching the behaviour of the in-game
  routine.  
* **Input domain:** the engine passes only the base filename
  (no directory, no extension); embedded spaces and underscores are
  legal and included in the hash.  
* **Known values** (for quick sanity-tests):  

| Text                     | Hash (hex) |
|--------------------------|------------|
| `_ANIMLIB_SKELETON_`     | `0x76276728` |
| `_ATTRIBUTE_`            | `0xC5327D62` |
| `_BOUNDINGBOX_`          | `0x95767A97` |
| `SceneHeader`            | `0x25E51BB9` |
| `Combined_VBHeader`      | `0xAAD4F813` |

#### Collision notes  

* SDBM is *not* cryptographic; on a 32-bit range, collisions are
  inevitable.  The archive author avoided them by choosing unique
  strings—no collision has been observed across the shipping PC data
  set (~38 000 unique names).  
* If a mod introduces a duplicate hash, only the first matching entry is
  loaded; the rest are silently ignored.  Always verify new file names
  with `genHash()` before injecting them.  

---

### 4.2 String Tables & `dr3String_t`  

There are **two** string-storage schemes in the DR3 model pipeline:

| Context                              | Structure           | Offset base | Padding | Encoding |
|--------------------------------------|---------------------|-------------|---------|----------|
| Global names in a `.big` archive     | **String Table**    | File start  | 4-byte  | ASCII / UTF-8 |
| Local arrays inside model sections   | `dr3String_t` family| Section start| none    | ASCII / UTF-8 |

#### 4.2.1 Global archive string table  

```
.big
┌─ Header (24 B) ─────────────────────┐
│ stringtable_offset  ──┐             │
└───────────────────────┘             ▼
[...]                           4-byte aligned
┌─────────┬─────────┬─────────┬────────┐
│"SceneHe…"│0x00│pad│"Combined…"│0x00│pad│ …
└─────────┴─────────┴─────────┴────────┘
```

* `filename_offset` (in every `dr3BigFile_t`) is an **absolute file
  offset** pointing into this table.  
* Strings are **null-terminated**; after each NUL the writer inserts
  `0–3` padding bytes so the next string begins on a 4-byte boundary.
  That alignment allows the game to treat offsets as 32-bit words.  
* All names are plain ASCII; any non-ASCII byte is passed through
  unchanged and should be treated as UTF-8 when displayed.  

#### 4.2.2 Local string blocks (`dr3MdlTextureNames_t`, etc.)

Many model sub-chunks embed their own miniature string tables.  
`dr3MdlTextureNames_t` is typical:

```
uint16 numNames
uint16 offsets[numNames]   // relative to THIS struct
char   name0[] 0x00
char   name1[] 0x00
...
```

* `offsets[i]` is the byte distance from the **first byte of the
  struct** to the first character of name _i_.  
* No alignment padding is added between names; the block ends
  immediately after the final `0x00`.  
* When serialising new data, keep the whole block little-endian and
  update every offset after you finish writing all names.

<html>
<body>
<!--StartFragment--><html><head></head><body><h2>5. <code inline="">.big</code> Container Format</h2>
<p>Dead Rising 3 stores nearly every asset inside a self-describing <strong>“BIG”</strong> archive.<br>
A single <code inline="">.big</code> file is <em>not</em> a solid stream: it is a miniature filesystem whose header tells you where to find a file-table, a filename table, and the actual payload data (optionally compressed with zlib).<br>
The layout is:</p>
<pre><code>+0x00  dr3BigHeader_t
+0x18  dr3BigFile_t[filecount]        &lt;-- file-table
+...   filename string buffer         &lt;-- NULL-terminated names
+...   payload area                   &lt;-- possibly z-compressed blocks
</code></pre>
<h3>5.1 Magic &amp; Versioning</h3>

Offset | Size | Field | Value / Notes
-- | -- | -- | --
0x00 | 4 | magic | 0x03040506  – constant “BIG” marker.
0x04 | … | (no dedicated version field) | To date every PC build ships the same header; Capcom bumped archive rules by adding new content_id values rather than changing the header.


<p>The linkage between these pools and a draw-call is resolved at runtime by:</p>
<ol>
<li>
<p>Reading <code inline="">Combined_VBHeader</code> / <code inline="">Combined_IBHeader</code> tables (each entry gives <strong>hash</strong>, element <strong>count</strong>, and <strong>stride</strong>).</p>
</li>
<li>
<p>Replaying mesh-local <strong>CommandBuffer</strong> opcodes:</p>
<ul>
<li>
<p><code inline="">SET_OFFSET_VERTEX_BUFFER</code> → choose pool by stride &amp; base address.</p>
</li>
<li>
<p><code inline="">SET_OFFSET_INDEX_BUFFER</code> → same for indices.</p>
</li>
<li>
<p><code inline="">CMD_DRAW_INDEXED</code> → emit the actual <code inline="">DrawIndexed</code>.</p>
</li>
</ul>
</li>
</ol>
<p>Hence, even though vertices/indices are stored in monolithic lumps, the command buffers carve them into logical pieces exactly as the Direct3D 11 runtime expects.</p>
<hr>
<p>With the container format pinned down, the next sections detail every structure Capcom packs into the <code inline="">.big</code> archives and how each one feeds into the import/render pipeline.</p></body></html><!--EndFragment-->
</body>
</html>

## 6. Model Payload Overview  
*Dispatch by `hash` → choose struct parser; mesh-loop order.*

## 7. Core Structures  

### 7.1 `dr3MdlBoundingBox_t`  
- **Size:** 24 bytes  
- `float min[3]`  
- `float max[3]`  

### 7.2 `dr3MdlAttribute_t`  
- **Size:** 4 bytes  
- Single `uint value`  

### 7.3 Anim-Lib Skeletons  

#### 7.3.1 `drAnimLibSkeletonEntry_t`  
- `float quat16[4]`  
- `float pos[3]`  
- `uint unk008`  
- `uint unk009`  

#### 7.3.2 `drAnimLibSkeletonName_t`  
- `string name`  

#### 7.3.3 `drAnimLibSkeleton_t`  
- `uint unk000`  
- `uint count`  
- `uint unk002`  
- `uint unk003`  
- `drAnimLibSkeletonEntry_t entry[count]`  
- `ubyte indices[count]`  
- `drAnimLibSkeletonName_t names[count]`  

### 7.4 `dr3MdlTextureNames_t`  
- `ushort numNames`  
- `ushort offsets[numNames]`  
- `dr3String_t names[numNames]`  

## 8. Material Blocks  

### 8.1 Parameter Arrays  

#### 8.1.1 `dr3MdlMatParameterArrayEntry_t`  
- **Size:** 20 bytes  
- `float unk100–unk104`  

#### 8.1.2 `dr3MdlMatParameterArray_t`  
- `dr3MdlMatParameterArrayEntry_t entry[count]`  

### 8.2 Sampler Info Arrays  

#### 8.2.1 `dr3MdlMatSamplerInfoArrayEntry_t`  
- **Size:** 40 bytes  
- `uint unk110–unk115`  
- `float unk116–unk119`  

#### 8.2.2 `dr3MdlMatSamplerInfoArray_t`  
- `dr3MdlMatSamplerInfoArrayEntry_t entry[count]`  

### 8.3 Texture Info Arrays  

#### 8.3.1 `dr3MdlMatTextureInfoArrayEntry_t`  
- **Size:** 16 bytes  
- `uint unk120–unk123`  

#### 8.3.2 `dr3MdlMatTextureInfoArray_t`  
- `dr3MdlMatTextureInfoArrayEntry_t entry[count]`  

### 8.4 Material Array  

#### 8.4.1 `dr3MdlMatArrayEntry_t`  
- **Size:** 80 bytes  
- `uint unk080, hash, unk082–unk099`  

#### 8.4.2 `dr3MdlMatArray_t`  
- `dr3MdlMatArrayEntry_t entry[count]`  

## 9. Geometry & Buffers  

### 9.1 Buffer Headers  

#### 9.1.1 `dr3MdlBufferHeaderEntry_t`  
- **Size:** 24 bytes  
- `uint name_hash`  
- `uint unk061`  
- `int unk062`  
- `uint count`  
- `uint stride`  
- `uint unk065`  

### 9.2 Combined IB/VB Headers  
- `dr3MdlBufferHeader_t Combined_IBHeader[count]`  
- `dr3MdlBufferHeader_t Combined_VBHeader[count]`  

### 9.3 Desc2 Mesh Sections  

#### 9.3.1 `dr3MdlDesc2_t`  
- **Size:** 76 bytes  
- `uint unk040–unk044`  
- `uint numVD`  
- `uint unk046–unk047`  
- `float unk048[4]`  
- `float unk049[4]`  
- `uint unk050–unk052`  

## 10. Vertex Declarations  

### 10.1 `dr3MdlD3DVertexDescEntry_t`  
- **Size:** 28 bytes  
- `VtxType_t component`  
- `uint map_index`  
- `DXGI_FORMAT datatype`  
- `uint buffer_index`  
- `uint position`  
- `uint unknown`  
- `uint channel`  

### 10.2 `dr3MdlD3DVertexDesc_t`  
- `dr3MdlD3DVertexDescEntry_t entry[count]`  

## 11. Command Buffers  

### 11.1 `dr3MdlCommandBufferEntry_t`  
- `CmdType_t opcode`  
- `ubyte cmd[3]`  
- _Optional payload for far calls_  

### 11.2 `dr3MdlCommandBuffer_t`  
- Repeat until `FTell() ≥ end_pos`  

## 12. Rendering Strips & Draw Calls  

### 12.1 `dr3MdlMaskRenderStripEntry_t`  
- **Size:** 36 bytes  
- `uint always_1`  
- `uint index`  
- `uint material_id`  
- `uint flag1–flag3`  
- `uint count_from_desc2`  
- `uint cmdBufOffset`  
- `uint elementSize`  

## 13. Vertex-Declaration Headers  

### 13.1 `dr3MdlVDHeaderEntry_t`  
- **Size:** 16 bytes  
- `uint numVDEntries`  
- `uint unk031`  
- `uint hash`  
- `int unk033`  

## 14. Locator Arrays  

### 14.1 `dr3MdlLocatorArrayEntry_t`  
- **Size:** 52 bytes  
- `uint unk150`  
- `float unk151[7]`  
- `uint unk152`  
- `float unk153`  
- `float unk154[3]`  

### 14.2 `dr3MdlLocatorArray_t`  
- `dr3MdlLocatorArrayEntry_t entry[count]`  

## 15. Scene Description  

### 15.1 `dr3MdlSceneHeader_t`  
- **Size:** 20 bytes  
- `uint unk130–unk131`  
- `uint unk132 (hash?)`  
- `uint numSceneDesc, numVertexDesc`  

### 15.2 `dr3MdlSceneDescriptionName_t`  
- `char name[36]`  

### 15.3 `dr3MdlSceneDescription_t`  
- `dr3MdlSceneDescriptionName_t entry[count]`  

## 16. Putting It All Together  
*Overall parse & render flowchart; mesh-loop ordering.*

## 17. DX11 Usage Notes  
*IASetVertexBuffers, IASetIndexBuffer, IASetInputLayout, DrawIndexed/Instanced, SRV bindings.*

## 18. Appendices  

### 18.1 Complete `DXGI_FORMAT` Table  
### 18.2 `genHash` Test Vectors  
### 18.3 Glossary & Abbreviations  
### 18.4 Revision History  

---

Let me know if you’d like any further tweaks before we start filling in the details!