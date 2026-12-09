# UnityMicroSplatArrayPacker

Unity package for creating texture arrays for OcbMicroSplat.

https://github.com/OCB7D2D/UnityMicroSplatArrayPacker.git#upm@master

### Use a specific version

Use a release branch to install a specific version, for example:

https://github.com/OCB7D2D/UnityMicroSplatArrayPacker.git#upm@2.1.0

See the [available branches](https://github.com/OCB7D2D/UnityMicroSplatArrayPacker/branches).

### Add as a dependency to your Unity project

Add the Git URL using the Unity Package Manager, or add it to
`Packages/manifest.json`:

```json
{
  "dependencies": {
    "ch.ocbnet.microsplatarray": "https://github.com/OCB7D2D/UnityMicroSplatArrayPacker.git#upm@master"
  }
}
```

## Usage

1. Create an asset via **Assets > Create > MicroSplat Texture Array**.
2. Select the asset, add texture entries, and assign an albedo to each entry.
   Other maps and their source channels can be configured in the Inspector.
3. Set the array size and texture settings. Source textures should be readable,
   uncompressed, and match the selected dimensions. The Inspector offers
   import-setting fixes where applicable.
4. Click **Generate Texture2D Array**.

The generator creates three DXT5 texture-array assets: albedo and height
(`_ta_rgbh`), normals and emission (`_ta_enen`), and emission, smoothness,
metallic and occlusion (`_ta_esmo`). Their names and paths can be changed
under **Texture Array Names**. Existing arrays at those paths are updated.

### Generate multiple assets

Search the Project window for `t:OcbMicroSplatArray`, select the desired
assets, and click **Generate All Texture2D Arrays** in the Inspector. Each
selected asset must have at least one entry and a saved albedo for every entry.

Generation can be cancelled between assets; arrays already generated are
retained. A failure stops the batch.

## Changelog

### Version 2.1.0

- Generate arrays for multiple selected assets with progress and cancellation.
- Release temporary textures after generating arrays.
- Accept ARGB32 and RGB24 source textures in the Inspector's format check.

### Version 2.0.0

- Configure source channels for maps and names and paths for generated arrays.
- Disable height normalization by default and refresh the asset database after
  generation.

### Version 1.0.2

- Select texture array dimensions.
- Apply emission texture alpha to its output channels.

### Version 1.0.1

- Update the development package version for Unity's version requirements.

### Version 1.0.0

- Add metallic and emission maps.
- Include texture array settings, texture detection, and generated texture
  saving.

See the [releases](https://github.com/OCB7D2D/UnityMicroSplatArrayPacker/releases)
for published versions.
