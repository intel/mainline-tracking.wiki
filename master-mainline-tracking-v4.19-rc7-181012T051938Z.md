a push of 4.19-rc7 android and base versions of intel non-embargoed enabling for selected SOC and platforms.

find the config files used to test the base and android branches in the last patch in the quilt series stored here: https://github.com/intel/linux-intel-quilt/tree/mainline-tracking ( tag: mainline-tracking-v4.19-rc7-181012T051938Z)

# Added between rc6 and rc7 branches in mainline tracking
* 7c88ab46ca17 drm/i915: diable huge page ppgtt when using PVMMIO ppgtt update
* 78ae6a867191 INTERNAL [IOTG] drm/i915: Decouple pipe and crtc index dependencies
* 7bd8b2491b4a INTERNAL [IOTG] drm: Don't assume that the primary plane always exists
* 6d93ca851edd INTERNAL [IOTG] drm/i915: Introduce the Plane Restriction feature
* 57e09f4a67f6 drm/i915/gvt: make KBL also support plane restriction feature
* 9b003336ec7d kernel/drm/i915: Check the plane_state->fb to avoid Null pointer
* 9cba3f632844 drm/i915: fix a kernel panic issue of plane restriction
* 656255942c3e drm/i915/gvt: ensure each pipe has a plane in Host OS
* 8c4c2f025229 drm/i915: to limit the supported modifiers for plane restriction
* 44710b5206a0 drm/i915: Optimize watermark calculation for plane restrictions
* ac19fbd106ad MUST_REBASE [IOTG]: drm/i915: Allow late GuC/HuC loading
* cf14b1e5123d drm: Add CP downstream_info property
* 8fe455b308bc drm: Add CP System Renewability Msg Property
* 08b17493fd4d drm/i915: Add HDCP SRM Blob parsing
* 1380cd7bf128 drm/i915: Add revocation check on Ksvs
* 1c1ae6c93368 drm/i915: Add cp_downstream property
* e63236503d53 REVERTME [IOTG]: drm/i915/: Add GuC v9.29 and HuC v1.07 firmware size
* 6e285b5eb17c drm/i915/gvt: clean up the cfg space and MMIO spaces
* e0e6e4be6f73 drm/i915/gvt: use plane size for fb decoder

# Modified between rc6 and rc7 branches in mainline tracking
* d9831ab9e7c3 drm/i915/gvt: local display support in GVT-g guest
* 323bc935e02a drm/i915/gvt: handle ppgtt update from g2v
* 52df8299481c drm/i915: Passing the intel_connector to HDCP auth
