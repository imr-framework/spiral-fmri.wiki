Getting the k-space trajectory is important to get a quick sense of what you are running on the scanner and for later reconstruction.
  
```Python
# get the k-space trajectory
kx, ky, ks_z = g2k(gx_ro.waveform, gy_ro.waveform, gz_ro.waveform)

ktraj_frame.append(np.array([kx, ky, ks_z]))
```
   
[[https://github.com/imr-framework/spiral-fmri/blob/master/images/3D_ksp.png|alt=k-space trajectory]]