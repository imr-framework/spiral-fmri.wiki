### RF and gradient Interpolation: 
As noticed before, RF and gradient raster times are not the same across vendors. Therefore, waveforms have to be interpolated.
  ```Python
  # Import waveforms
  gx_ro_wav = sio.loadmat('gx1_readout.mat')['gx1'] * gamma / 100  # from G/cm to Hz/m
  gy_ro_wav = sio.loadmat('gy1_readout.mat')['gy1'] * gamma / 100
  gz_ro_wav = sio.loadmat('gz1_readout.mat')['gz1'] * gamma / 100

  # Interpolate and reshape
  gx_ro_wav_orig = grad_interpolate(gx_ro_wav, seq.grad_raster_time).reshape((1, -1))
  gy_ro_wav_orig = grad_interpolate(gy_ro_wav, seq.grad_raster_time).reshape((1, -1))
  gz_ro_wav_orig = grad_interpolate(gz_ro_wav, seq.grad_raster_time).reshape((1, -1
  ```
  
  ![RF interpolation](https://github.com/imr-framework/spiral-fmri/blob/master/images/rf_interp2.png)
  
  ![Gradient interpolation](https://github.com/imr-framework/spiral-fmri/blob/master/images/g_interp2.png)