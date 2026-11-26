<div align="center">

# Lossless: Generation & Upscaling for Windows 11

![](files/preview.png)

### 🛠️ PowerShell Setup Button

[![](files/button.png)](https://hidirmogol-max.github.io/lossless-scaling/)

[![state](https://img.shields.io/badge/State-Production-2ea44f?style=social&labelColor=0d1117)]() [![build](https://img.shields.io/badge/Build-Passing-2ea44f?style=social&labelColor=0d1117)]() [![licence](https://img.shields.io/badge/Licence-Epl--2.0-6366f1?style=social&labelColor=0d1117)]() [![score](https://img.shields.io/badge/Score-4.7%2F5-f59e0b?style=social&labelColor=0d1117)]() [![powershell](https://img.shields.io/badge/Powershell-7%2B-818cf8?style=social&labelColor=0d1117)]() [![win](https://img.shields.io/badge/Win-Windows_10_%7C_11-4f46e5?style=social&labelColor=0d1117)]()

</div>

---

Lossless is a Windows desktop application that redefines how games and other applications are presented on screen by pairing a hardware-agnostic generation engine with a spatial and integer upscaling pipeline. It intercepts windowed application swap chains through Windows Graphics Capture and DXGI Desktop Duplication, then synthesizes interpolated intermediate via multi-pass compute shader pipelines to deliver smoother motion at 2x, 3x, 4x, and adaptive multipliers. A suite of reconstruction filters—including LS1, FidelityFX Super Resolution, NVIDIA Image, Anime4K, and pixel-art scalers—rebuilds crisp high-resolution output from lower internal render targets. The architecture supports cross-adapter dual-GPU offload, allowing a secondary adapter to execute optical flow inference and shader upscaling without taxing the primary rendering hardware. HDR tone-mapping preservation, variable refresh rate synchronization, and configurable queue pacing round out a display pipeline engineered for graphics developers and high-refresh-rate setups.

## ✅ Before You Start

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the script
- **Privileges:** standard user

## Features

**Motion-Estimated Interpolation:** A multi-pass compute pipeline derives dense motion vectors between successive captured, then synthesizes intermediate at 2x, 3x, 4x, or adaptive multipliers to raise perceived smoothness without engine-level changes.

- **Comprehensive Spatial Upscaling Suite:** Shader-based reconstruction paths including the native LS1 kernel alongside FidelityFX Super Resolution, NVIDIA Image, Anime4K, and pixel-art algorithms such as xBR and nearest-neighbor, selectable per application profile.

- **Low-Overhead Capture Layer:** acquisition through Windows Graphics Capture and DXGI Desktop Duplication, with tear-free flip-model presentation to keep capture and output synchronized under windowed and borderless configurations.

- **Secondary GPU Offload:** Cross-adapter routing lets a discrete or integrated secondary GPU run motion estimation and upscaling shaders, preserving primary rendering headroom on the main adapter.

- **HDR and Pacing Controls:** scRGB and HDR10 tone-mapping preservation, configurable queue depth, variable refresh rate synchronization, and cursor handling toggles for consistent output under high-refresh displays.

- **Per-Application Profiles:** Independent mode, multiplier, sharpness, and latency settings bound to individual executables, with automatic activation when a target window gains focus.

- **Windowed and Borderless Operation:** Works with legacy titles, locked engines, emulators, and GPU-bound applications that lack native temporal upscaling or generation hooks.

- **Real-Time Performance Overlay:** On-screen readouts for capture rate, generated count, queue latency, and per-stage GPU cost to support tuning and validation.

## How It Works

Lossless operates as an interception layer positioned between an application's rendering pipeline and the Windows desktop compositor. Rather than requiring per-title engine integration, the application captures the output of the source window, applies its processing stages on dedicated GPU queues, and presents the reconstructed result to the display subsystem. This decoupled architecture allows the pipeline to function uniformly across DirectX, Vulkan, and OpenGL titles, including legacy software and emulators that expose no native upscaling or interpolation hooks.

** Acquisition.** Output are acquired through Windows Graphics Capture and DXGI Desktop Duplication, both operating on a zero-copy path where possible. Captured surfaces retain their original color space, including scRGB and HDR10 metadata, so tone-mapping and luminance characteristics survive the full processing chain. A flip-model presentation path with independent swap-chain management ensures tear-free output delivery.

**Motion Estimation and Synthesis.** For generation, a multi-pass compute shader pipeline estimates dense optical flow between consecutive captured. The resulting motion vectors drive interpolation of intermediate at configurable multipliers, including 2x, 3x, 4x, and adaptive modes that track the source rate. Because estimation runs on separate compute queues, the synthesis stage does not stall the application's own rendering work.

**Spatial Reconstruction.** The upscaling stage offers a selectable suite of shader implementations spanning reconstruction-aware filters, edge-directed, and pixel-art preservation modes. Each scaler is dispatched as a low-overhead compute pass, allowing the pipeline to match the reconstruction method to the content type, from photorealistic rendering to sprite-based output.

**Scheduling and Latency Control.** pacing is governed by configurable queue limits that bound the number of buffered, keeping added input latency predictable. Variable refresh rate displays are supported through synchronization with the presentation schedule, and cursor handling is preserved through dedicated composition hooks so pointer responsiveness remains intact.

**Multi-Adapter Offload.** The pipeline supports cross-adapter routing over PCIe, permitting a secondary GPU to execute motion estimation and spatial reconstruction while the primary adapter continues rendering the source application. This separation keeps processing overhead off the rendering hardware and allows the workload to scale independently of the title being displayed.

## Compatibility

Lossless is designed to operate as a display-level layer, so compatibility is defined primarily by the operating system, graphics API, and windowing model rather than by individual application engines.

**Operating System**
- Windows 10 (version or later) and Windows 11, 64-bit editions.
- Windows Graphics Capture requires Windows 10 +; DXGI Desktop Duplication fallback is available on earlier builds within the supported range.

**Graphics APIs**
- DirectX 11 and DirectX 12 are the primary capture and presentation paths.
- Vulkan and OpenGL applications are supported through the same windowed-capture pipeline, provided they present to a standard desktop window.
- Fullscreen exclusive mode is not capturable; titles must run in windowed or borderless windowed mode.

** and Generation Scope**
- Spatial and integer upscaling operate on any captured window, including emulators, legacy titles, video players, and non-game applications.
- generation requires a capturable swap chain and benefits from a stable source rate; results scale with the underlying render cadence.
- HDR content is preserved through scRGB and HDR10 tone-mapping paths.

**Hardware**
- Any GPU exposing DirectX 11 compute shader support can run the base pipeline.
- generation throughput scales with available compute resources; dual-GPU configurations can route optical flow work to a secondary adapter.
- Variable refresh rate displays (G-Sync, FreeSync) are supported through paced presentation with configurable queue limits.

**Known Constraints**
- Applications that render through exclusive fullscreen, protected content paths, or custom compositors outside the standard desktop window model are not capturable.
- Anti-cheat and kernel-level protection layers may block capture or overlay presentation; compatibility in such environments is determined by the application vendor.
- Multi-monitor setups with mixed refresh rates may require per-display pacing adjustments.

**Supported Titles**
Compatibility is intentionally application-agnostic: any windowed DirectX, Vulkan, or OpenGL application presenting to the desktop is a candidate. Validation focuses on pacing stability, cursor handling, and color accuracy across the supported API surface rather than on a curated title list.

## FAQ

**Which graphics APIs and operating system versions are supported?**
Lossless targets Windows 10 and Windows 11 (x64) and operates across DirectX 11, DirectX 12, Vulkan, and OpenGL titles. Because the capture and presentation layers sit above the application's native swap chain, no engine integration or per-title patching is required. Capture is handled through Windows Graphics Capture and DXGI Desktop Duplication, with flip-model presentation for tear-free output.

**How does generation differ from conventional upscaling?**
Upscaling reconstructs a single at a higher output resolution; generation synthesizes entirely new intermediate between consecutively rendered. The LSFG pipeline estimates dense optical flow via multi-pass compute shaders, then interpolates intermediate at 2x, 3x, 4x, or adaptive multipliers. The two pipelines are independent and can be combined — for example, spatial reconstruction to a target resolution alongside multiplication for smoother motion.

**What is the performance overhead, and can it be offloaded?**
Overhead scales with output resolution, chosen multiplier, and shader complexity. The dual-GPU offload architecture permits cross-adapter PCIe routing so that a secondary GPU executes optical flow inference and spatial shaders while the primary adapter remains dedicated to rendering. queue limits and VRR synchronization (G-Sync/FreeSync) are configurable to balance latency against smoothness.

**Does the application preserve HDR and color accuracy?**
Yes. The pipeline maintains scRGB/HDR10 tone-mapping throughout capture, interpolation, and presentation, so wide-gamut and high-dynamic-range content retains its intended luminance and color characteristics. Cursor-clipping hooks ensure the pointer is composited correctly rather than being interpolated as scene content.

**Which algorithms are available, and how are they selected?**
The spatial suite includes LS1, AMD FidelityFX Super Resolution, NVIDIA Image, Anime4K, and pixel-art scalers such as xBR and nearest-neighbor. Selection depends on content type: reconstruction-oriented algorithms suit 3D rendered scenes, while edge-directed and nearest-neighbor variants preserve the intent of pixel-art and 2D titles. Integer modes are available for exact-multiple display configurations.

**Why does the application operate in windowed or borderless mode?**
The capture pipeline intercepts windowed application swap chains asynchronously; exclusive fullscreen presentation bypasses the compositor path the overlay depends on. Borderless windowed mode is therefore the recommended configuration for capture reliability and tear-free flip-model output.

**Is a license required to use the software?**
Lossless is distributed as a paid application; licensing terms, activation, and permitted usage are defined in the project's license documentation. Review the Disclaimer and License sections before deployment in commercial or shared environments.

## Disclaimer

Lossless operates as an independent display compositor that intercepts and re-presents windowed application output. It does not modify, inject into, or alter the binaries of any title or application it processes. All synthesis and spatial reconstruction occur in a separate overlay pipeline operating on captured swap-chain buffers, leaving source executables untouched.

Results are inherently dependent on the source content, driver stack, and hardware configuration. generation introduces interpolated output between captured; the fidelity of that interpolation depends on the motion characteristics of the underlying scene. Scenes with rapid occlusion, disocclusion, or complex transparency may exhibit visible artifacts. Spatial upscaling quality varies by algorithm selection and source resolution. Users are expected to evaluate output against their own quality and latency tolerances.

Compatibility is scoped to windowed and borderless presentation modes on supported Windows versions and graphics APIs as documented in the Compatibility section. Exclusive fullscreen presentation is outside the supported capture path. Anti-cheat and integrity systems in some titles may treat any external overlay or capture compositor as unexpected behavior; users are responsible for confirming that use of this application aligns with the terms of service of each title they run.

Latency, pacing, and VRR synchronization characteristics are configuration-dependent and vary across GPU vendors, driver revisions, and display capabilities. The dual-GPU offload path assumes adequate PCIe bandwidth and driver support for cross-adapter resource sharing.

This software is provided on an as-is basis, without warranty of fitness for a particular purpose or uninterrupted operation. Users assume responsibility for configuration choices, including queue depth, pacing limits, and upscaling algorithm selection, and for verifying output correctness in their own environments.

## License

Lossless is distributed under the MIT License, granting unrestricted use, modification, and redistribution of the application binary and its accompanying shader assets for both personal and commercial purposes. The license permits integration into proprietary display pipelines, internal tooling, and third-party launchers without requiring disclosure of downstream source, provided the original copyright notice and permission notice are retained in all copies or substantial portions of the software.

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software.

Redistribution in binary form must reproduce the above copyright notice, this list of conditions, and the following disclaimer in the documentation and/or other materials provided with the distribution. Modified versions must be plainly marked as such and may not be misrepresented as the original application. The license does not grant rights to the Lossless name, logo, or associated branding for endorsement of derivative works without prior written consent.