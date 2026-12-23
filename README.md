# Skyrim DXVK 1.10.3 Android Build

GitHub Actions workflow to build DXVK 1.10.3 for Android aarch64 (arm64-v8a).

## Purpose

Build `libdxvk_d3d9.so` for Android with patches:
- `dxvk_set_window_override` — set real SDL window for DXVK presentation
- `dxvk_set_vulkan_handle` — set Vulkan loader handle (for custom Turnip driver via libadrenotools)
- `dxvk_native_surface` — native surface info for DXVK WSI

## Usage

1. Go to **Actions** tab in this repo
2. Select **Build DXVK 1.10.3 Android**
3. Click **Run workflow**
4. Download artifact `libdxvk_d3d9-android-aarch64` when done

## Output

- `libdxvk_d3d9.so` — Android aarch64 shared library
- Exported symbols: `Direct3DCreate9`, `Direct3DCreate9Ex`, `dxvk_native_surface`, `dxvk_set_window_override`, `dxvk_set_vulkan_handle`

## Integration

Replace `libdxvk_d3d9.so` in your APK's `lib/arm64-v8a/` with this build, then rebuild APK.
