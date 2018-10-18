a push of 4.19-rc8 android and base versions of intel non-embargoed enabling for selected SOC and platforms.

find the config files used to test the base and android branches in the last patch in the quilt series stored here: https://github.com/intel/linux-intel-quilt/tree/mainline-tracking ( tag: mainline-tracking-v4.19-rc8-181017T004044Z)

# Added between rc7 and rc8 branches in mainline tracking
 Config Update only
 feab425e890272f6d832ec9cb2580ff90f872a76 
     x86:config: ACRN related optins for service os
     Enable
       CBC_LDISC
       HYPER_DMABUF_EVENT_GEN
       USB_ROLES_INTEL_XHCI
       GVT_ACRN_GVT
     For service os.

