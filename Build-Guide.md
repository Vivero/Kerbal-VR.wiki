# Windows Build

* Download and install Microsoft Visual Studio 2017
* Clone the KerbalVR repository
* Open KerbalVR.sln

## Project Info

This project targets the **.NET 3.5** Framework.

## Kerbal Space Program Assemblies

By default, Kerbal Space Program assemblies will be searched for in the solution directory under `KerbalVR\ksp_lib`.

Either update your project references to point to wherever your 64-bit KSP Managed assemblies are located, or create a hardlink named `ksp_lib` pointing to `<KSP root directory>\KSP_x64_Data\Managed`.

To create a hardlink, open an admin command prompt:
```
> cd <KerbalVR solution root>\KerbalVR
> mklink /J ksp_lib <KSP root>\KSP_x64_Data\Managed
```

This project uses the following KSP assemblies:

* Assembly-CSharp.dll
* UnityEngine.dll
* UnityEngine.UI.dll

# Plugin Architecture

Documentation about the architecture of this plugin can be found here:

[Design Notes](https://drive.google.com/file/d/10wz_V0RVl4cjfwzyeAo6Gmn5W7ICwy8y/view?usp=sharing)
