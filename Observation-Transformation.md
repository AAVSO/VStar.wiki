### Magnitude Baseline Shifter

[Documentation](https://github.com/AAVSO/VStar/blob/master/plugin/doc/Magnitude%20Baseline%20Shifter%20Plug-In.pdf)

Description: Allows the magnitude baseline of a set of observations to be shifted up or down by a specified amount. This action can be undone and re-applied via the `Edit` menu.

Author: David Benn

### VeLa Observation Transformer
<!--
[Documentation](https://github.com/AAVSO/VStar/blob/master/plugin/doc/Magnitude%20Baseline%20Shifter%20Plug-In.pdf)
-->
Description: Allows the magnitude and error of a set of observations to be modified via a VeLa function with this signature: `do(mag:ℝ err:ℝ):list`, where the list contains the modified magnitude and error. This action can be undone and re-applied via the `Edit` menu. Here is an example of a `do` function (slightly contrived: multiplying the magnitude by 10):
~~~
do(mag:ℝ err:ℝ):list {
  [ mag*10 err]
}
~~~

Author: David Benn
<!--
### Magnitude and Time Shifter

[Documentation](https://github.com/AAVSO/VStar/blob/master/plugin/doc/Magnitude%20and%20Time%20Shifter%20Plug-In.pdf)

Description: Allows the time and/or magnitude of a set of observations to be shifted by a specified amount. This action can be undone and re-applied via the `Edit` menu.

Author: David Benn
-->