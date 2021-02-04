The `xcell/cls` module allows you to compute the pseudo-C_ells and covariances. In addition, it can also produce a sacc file with the power spectra and their covariance.

Each of the modules can be called directly. 

``` python3 -m xcell.cls.cl path/to/yaml/file.yml DESgc__0 DESgc__0```

It is important to call it with `-m` instead of running the file directly, as the `imports` will fail otherwise.

You can learn all the options of each module by calling it with the `-h` option:

```python3 -m xcell.cls.cl -h```