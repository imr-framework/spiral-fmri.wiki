Spiral waveforms have to be rotated in order to obtain a uniform k-space coverage. 
  
```Python
# Read out block
slice = iz
if iframe < (nref + 1):
    ileaf = (((iframe % n_shots) + iz) % n_shots) + 1  # rotate leaf every frame and every kz platter
else:
    ileaf = (iz % n_shots) + 1  # rotate every kz platter

phi = 2 * pi * (ileaf - 1) / n_shots # leaf rotation angle in radians

# Rotate the spiral arm if necessary
if phi != 0:
    g = []
    for i in range(len(gx_ro_wav_orig[0])):
        g.append(complex(gx_ro_wav_orig[0, i], gy_ro_wav_orig[0, i]))
        g[i] = g[i] * exp(phi * 1j)
    gx_ro_wav = np.real(g)
    gy_ro_wav = np.imag(g)

else:
    gx_ro_wav = gx_ro_wav_orig
    gy_ro_wav = gy_ro_wav_orig
```
[[https://github.com/imr-framework/spiral-fmri/tree/master/images/spiral_rot.png|alt=octocat]]
  ![3 Superimposed spiral arms](/images/spiral_rot.png)