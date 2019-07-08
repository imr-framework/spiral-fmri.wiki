### 3. k-space trajectory
  Getting the k-space trajectory is important to get a quick sense of what you are running on the scanner and for later reconstruction.
  
```Python
# get the k-space trajectory
kx, ky, ks_z = g2k(gx_ro.waveform, gy_ro.waveform, gz_ro.waveform)

ktraj_frame.append(np.array([kx, ky, ks_z]))
```
   
   ![k-space trajectory](../code/images/1_9_19_29_39_49.png)